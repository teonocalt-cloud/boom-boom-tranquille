# Boom Boom Tranquille

Rhythm firmware for the M-VAVE FM-1, in progress: electronic beats in several styles, MIDI clock sync with other
machines, smooth tempo changes, and breaks, build-ups and drops that always land on the bar.

**Status: early work.** For now this is the [fm1-base](https://github.com/charlesvestal/fm1-base) template, built
and running; the rhythm engine comes next.

## Building

```
git clone --recursive https://github.com/teonocalt-cloud/boom-boom-tranquille
./build.sh              # app/build/*.fwsc (JieLi toolchain and AC79 SDK: see base/README.md)
./build.sh --host       # the host simulator
./build.sh --web        # the browser emulator (Emscripten)
```

## Credits and licence

Built on [fm1-base](https://github.com/charlesvestal/fm1-base) by Charles Vestal (MPL-2.0) and
[felucca-bsp](https://github.com/hugelton/felucca-bsp) by Leo Kuroshita, Hügelton Instruments (MPL-2.0). The rhythm
engine will come from [X0X](https://github.com/charlesvestal/fm1-x0x) by Charles Vestal (GPL-3.0-only), so the
firmware as a whole is GPL-3.0-only (`LICENSE`); fm1-base's files keep their MPL-2.0 licence.

By Polo, made with Claude (Anthropic) as a coding partner.
