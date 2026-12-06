## jsSID

First, pop a tab with the [demo player](http://jhohertz.github.io/jsSID) and get some music going.

jsSID is a javascript port of *several* emulations of the [SID](http://en.wikipedia.org/wiki/MOS_Technology_SID) sound generator chip as used in the [Commodore 64](http://en.wikipedia.org/wiki/Commodore_64). These are native rewrites in javascript vs. using an [asm.js](http://asmjs.org/) compiler. They were written in September 2013, and recently cleaned up and released June 29, 2014.

The emulations converted include:

- TinySID ([from rockbox](http://git.rockbox.org/?p=rockbox.git;a=blob_plain;f=lib/rbcodec/codecs/sid.c;hb=refs/heads/master))
  - the [MOS6510 CPU](http://en.wikipedia.org/wiki/MOS_Technology_6510) emulation and player code is inspired by this.
- [ReSID](http://en.wikipedia.org/wiki/ReSID) (from libsidplay)
- FastSID (from [vice](http://vice-emu.sourceforge.net/))
- ReSID-NG (from vice, not yet working, behind on integration, bit rotted, waiting on other cleanups before bringing it back. it sounds amazing until it doesn't).

Read on to learn more about jsSID, or just enjoy the music. :)

<!--fold-->

It has been integrated enough to allow players to swap between implementations of the SID. Both a sid-file player, and a player that plays back register dumps are provided. The demo will let you explore all the working engines and configurations.

If you want to hear the differences between the engines the Mr. Marvelous register dump exposes the most obvious differences. It is known for using many of the undefined and undocumented effects of the SID chip, and makes a good test for accuracy of the synthesizers. In some cases the lo-fi makes for some rather awesome side effects. Those who like low bass, try the Autumn register dump on low quality setting. (It's great on all settings, but the low gives it some brain-rattling effects).

For all but TinySID (which has no settings really), you can set the SID frequency (IE: NTSC/PAL), and set the model (6581 or 8550) to emulate. A SID implementation can register multiple configurations of itself. ReSID uses this to expose its various sampling configurations.

### Using jsSID from your own code

All audio output runs through the bundled `js/pico.dev.js` (this pico.js layer replaced the old sink.js path — issue #1). Loading it gives you a global `pico` that auto-selects the best audio backend it can find: Web Audio, moz Audio, a Flash fallback, or a silent `nop` — `pico.env` reports which one you got.

```js
// engine + chip selection; the quality names map to engine driver names
var player = new jsSID.SIDPlayer({
    quality: jsSID.quality.best,      // resid_resample_interpolate
    clock: jsSID.chip.clock.NTSC,     // PAL = 985248, NTSC = 1022730
    model: jsSID.chip.model.MOS8580   // MOS6581 or MOS8580
});
player.play();   // player.stop() to halt; both use the pico layer internally
```

Available quality names (the frozen `jsSID.quality` map):

| name | engine driver |
|---|---|
| `low` | `tinysid` |
| `medium` | `fastsid` |
| `good` | `resid_fast` (used by the demo default) |
| `better` | `resid_interpolate` |
| `best` | `resid_resample_interpolate` |
| `broken` | `resid_resample_fast` |

`jsSID.synthFactory({ quality, clock, model, sampleRate })` is the lower-level entry point; everything is optional and defaults to PAL / MOS6581 / 44100.

Audio knobs live on `pico`:

```js
pico.setup({ samplerate: 22050, cellsize: 256 });
```

- `samplerate` must be one of 8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000, and is silently clamped to what the active backend supports (`pico.samplerate` reads back the effective value).
- `cellsize` must be one of 32, 64, 128, 256 and controls how finely the generator is asked to render. As noted in #7, it is the knob that changes the character of the resid emulation's clicking artifact, so it is worth experimenting with if you hear it.
- String presets also work: `pico.setup("mobile")` (22050 with cellsize 128), `"high-res"` (cellsize 32), `"low-res"` (cellsize 256).

If you plug your own generator in directly, `pico.play(generator)` expects an object exposing `process(cellL, cellR)` that fills the stereo Float32 cell buffers (values outside -1..1 are clamped), and `pico.pause()` to stop. `jsSID.SIDPlayer` and `jsSID.DMPPlayer` are both wrappers around this contract.

The 6510 was adapted from tinysid. And aside from the SID, the CPU, and RAM, there is no hardware emulated aside from a simulated timer interval, either retrace based, or CIA, driven by the sample acquisition loop.

There is not (yet) any support for 'digi' samples in sid files. This can be seen in the SID file Electronic Transfer which works fine but for the samples. TinySID has some dormant code, but the method VICE uses would be better, and is how FastSID and ReSID are usually paired to an implementation of digi support external to themselves.

Also, the format of SID file supported it is probably ancient relative to the latest standards. The SIDs I used were extracted from a 10-15 year old copy of the [High Voltage SID Collection](http://www.hvsc.c64.org/).

Sub-songs in a SID file are supported, although there are some bugs (transport control state on mobile disables wrong buttons sometimes, some SIDs report songs that do not seem to work, Monty on the Run track 2 will freeze the browser if it completes)

This code is hand ported from the C sources. Some parts have been adapted to be more javascript friendly, re: data structures mostly, but at the higher levels is fairly true to C code. A consequence of some of this, is needing to manage C-like expectations on some of the mechanics of rollover or signedness on various types, like 32 or 16 bit. In some cases there may be overly paranoid checking that could be toned down. There are also places there are simulations of concepts alien to C, but available in Javascript (IE: Infinity) that could probably simplify some code quite if factored out.

Lastly, there is no nice build/packaging yet. I'd like to wrap this as an NPM/Bower package with all the fixings soon.

Anyhow, I hope you've enjoyed the music if nothing else!

@jhohertz

