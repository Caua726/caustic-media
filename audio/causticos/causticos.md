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
reads a client's channel while any of that client's streams has room; two
streams on one channel would let a message arrive for one that has none, and
soundd would drop what did not fit (it counts those as `DROPPED` in its log).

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

## Testing

`tools/causticos/run.sh` starts soundd as the test image's `/init` does
(`tools/causticos/runall.cst`) and hands every test its gate. With
`QEMU_WAV=file` QEMU records what reached the converter: `backend_test`'s two
tones, 440 and 660 Hz, come out mixed at equal strength.
