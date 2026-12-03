# bose-multipoint-guard

A macOS fix for crackling, static and dropouts on Bose QuietComfort Headphones
when they're connected to **a Mac and an Android phone at the same time**
(multipoint) and you're listening on the Mac.

## Symptom

You listen to music or a video on the Mac while the headphones are also connected
to an Android phone. Every minute or so the audio crackles, cuts out for 0.5–2 s
or stutters. Moving closer to the Mac doesn't help, and nothing is playing on the
phone.

## Cause

The headphones send an Apple-style accessory battery report over HFP every
**55 seconds**, whether or not the battery level has changed:

```
AT+IPHONEACCEV=2,1,<battery 0-9>,2,0
```

The headphones send it because each source said it wants battery reports.
When they connect, the headphones send Apple's `AT+XAPL` handshake, and both
macOS and Android answer that they support battery reporting.

These reports go to the **most recently connected** source. For a while after
a source connects (for example at power-on, or when the phone reconnects),
both sources can get them.

- **On the Mac:** harmless. macOS uses the report to show the battery level.
- **On Android:** the low-level Bluetooth stack doesn't match the command
  (`bta_ag_process_at: Unmatched command index`) and passes it up to the
  headset service, which reads it as an Apple battery report. But every AT
  command also makes the phone take its link to the headphones out of sniff
  (low-power) mode and hold it in active mode for about 25 s.

The headphones have one radio. While the phone's link is active, they miss
many of the Mac's A2DP transmit slots. The Mac's retransmission rate goes from
about 12% to about 70%, its jitter buffer runs dry, and you hear static. This
repeats every 55 s for as long as you listen.

Measured with one phone:

| Who receives the heartbeat | Mac A2DP median ReTx | Seconds with ReTx >40% |
|---|---|---|
| phone (link forced active) | 69.9% | 96% |
| Mac only | 11.8% | 10% |

Reconnecting the headphones **from the Mac** makes the Mac the most recent
source, and the heartbeat moves to the Mac. That fix lasts until the phone
reconnects, for example when the headphones are power-cycled or come back into
range. In practice this rarely sticks: see Status below.

## Status: reconnecting doesn't fix it, so boseguard only logs

In two weeks of use (22 Nov to 4 Dec 2026), all 67 reconnects came from
rule B (below), and the ReTx bursts usually came back within minutes. In a
phone log captured right after a reconnect, the phone still received the
heartbeat even though the Mac received it too. Rule B then fired again 3 to
5 minutes later, in loops of 5 or 6. Each reconnect costs a gap of about
4 s and pauses whatever is playing on the Mac, which is worse than the
static it was meant to remove.

So `boseguard` now **only logs by default**: heartbeats, ReTx bursts, and the
reconnects it would have made. It never disconnects the headphones unless you
install it with `--reconnect`. The short burst of static every 55 s is the
lesser evil.

The real fix has to come from Android (stop forcing the link active for an
AT command it doesn't understand) or Bose (stop sending the report to Android).
Reported as [b/589220070](https://issuetracker.google.com/issues/589220070).

## What `--reconnect` does

With `--reconnect`, boseguard reads `bluetoothd`'s log and reconnects the
headphones from the Mac when either of these happens:

- **A:** The headphones have been connected to the Mac for 2 minutes, but the
  Mac hasn't received a heartbeat in 2 minutes (two missed beats). That means
  the heartbeat has moved to the phone.
- **B:** While audio is streaming, ReTx bursts start within about 2 s of the
  Mac's heartbeat for 3 cycles in a row. That means the phone is getting it
  too.

Safety limits:

- It reconnects at most once every 3 minutes and at most 6 times an hour.
- If the connect step fails, it retries, so the headphones aren't left
  disconnected from the Mac.
- After a reconnect, the Mac must get a heartbeat within 150 s. If it doesn't,
  rule A pauses for 30 minutes.

## Install

Requires macOS with the Xcode Command Line Tools (`swiftc`).

```sh
system_profiler SPBluetoothDataType      # find your headphones' address
./install.sh AA-BB-CC-DD-EE-FF               # log only (default)
./install.sh AA-BB-CC-DD-EE-FF --reconnect   # old behaviour
```

The first time it connects or disconnects the headphones, macOS may ask you to
allow Bluetooth access.

- Log: `~/Library/Logs/boseguard.log`
- Remove: `./uninstall.sh`

## Diagnose

```sh
./check.sh 5      # last 5 minutes
```

This shows:

- the heartbeats the Mac received
- how many seconds had bad A2DP retransmission
- the Android side, if a phone is on ADB
- what boseguard has done

If the static lines up with `forced:active` on the phone every ~55 s and the Mac
shows no heartbeats, the phone has the heartbeat.

## Notes

- Tested on QuietComfort Headphones (Bluetooth product ID `0x4075`, firmware 1.0.6) with a
  Pixel running Android 17 and a recent macOS. Other Bose models that
  send `+IPHONEACCEV` probably behave the same way. Change the thresholds in
  `boseguard.swift` if needed.
- A full reconnect is the only lever on the Mac. macOS doesn't let apps
  control its own HFP connection, so you can't reconnect just the call channel.
  The headphones' BMAP control interface has no setting for the heartbeat and
  doesn't report which source gets it.
- On a rooted Android phone you could stop the reports at the source by
  answering the headphones' `AT+XAPL` with `+XAPL=iPhone,0` (no battery
  reporting). An Xposed hook does this for AirPods in
  [librepods#782](https://github.com/librepods-org/librepods/issues/782). That
  hasn't been tested with these headphones, and Android then won't show their
  battery level.
- Things that didn't help: changing range or RF environment, Wi-Fi band, and
  lowering the AAC bitrate (`AACBitrate` in the Bluetooth preferences).
- Turning off "Phone calls" for the headphones on Android probably stops the
  wakeups too, because the report travels over HFP. But then you can't take
  calls on them.
