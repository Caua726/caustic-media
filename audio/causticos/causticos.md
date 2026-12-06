# CausticOS audio

Our own kernel, and the one backend where both sides of the interface are
ours. The kernel hands its converter to one program at a time; **soundd**, the
system's mixer, holds it and sums everybody else. This backend is a client of
soundd.

```
causticos/
  backend.cst       audio/device.cst over soundd's protocol
  backend_test.cst  two devices playing at once, inside CausticOS
```

---

## Reaching soundd

There is no service namespace on CausticOS: a program reaches soundd through
the key `KEY_SOUND` its spawner handed it — the gate. `open` parks one end of
a new channel there and writes a byte; soundd greets the other end with
`HELLO`, whose first word is its magic (`"SNDD"` — netd greets with the same
message number) and whose others are the rate and channels it mixes in. No
gate, or something else at it, and `open` fails.

**Each device is a client of its own**, with one stream on its channel. soundd
reads a write's header first, and when its stream has no room it holds it and
reads nothing more of that channel until there is: streams sharing a channel
would wait behind each other, so a device has one of its own and waits for
nobody.

## The wire

As the causticos repository's `userspace/lib/sndproto` defines it: a 32-byte
header of four i64 `{type, stream, a, b}`, the PCM after a `WRITE`, at most
4096 bytes of it a message so that a whole one is in flight at once.

There is no flow control message, on purpose: when a stream's staging in
soundd is full it stops reading that channel, the channel fills, and `write`
blocks — the hardware clock's backpressure, as ALSA's blocking `writei` gives
the other backend.

## What it does not do

soundd neither resamples nor remixes. A device opens at **soundd's rate**,
which `Device.sample_rate` reports and the caller generates at (as ALSA's
fallback rate is reported); and at **its channel count**, which must be the
one asked for — another is refused. Samples are signed 16-bit, interleaved.

`close` drains as ALSA's does: soundd answers `DRAINED` once the stream's
staging is in the mix (the ring's own latency still follows, which is soundd's
to play), then the stream and its channel are closed.

## Volume

`device.volume` is the stream's gain in soundd's mix (`GAIN`): a multiplier
in 256ths, 256 unchanged, which soundd keeps within 0..1024. It is a message
and nothing comes back; a device not open says 0.

## Testing

`tools/causticos/run.sh` starts soundd as the test image's `/init` does
(`tools/causticos/runall.cst`) and hands every test its gate. With
`QEMU_WAV=file` QEMU records what reached the converter: `backend_test`'s two
tones, 440 and 660 Hz, come out mixed, the 660 at half the 440's strength.
