# Courier Crisis (PS1) — RecompOne port

A static recompilation of **Courier Crisis (USA, SLUS-00442)** into C# using
[RecompOne](https://github.com/BlackLabelHQ/RecompOne), plus the runtime fixes
needed to make the game actually reach and run gameplay. A small cross-platform
launcher asks for your disc and starts the game with the selected options.

The European port (SLES-00326), PAL 60 Hz mode and attract-demo fixes are
archived in the `eu-support-archive` branch. This branch supports the USA disc
only; the USA disc's European frontend music playlist is still available with
`--EU`.

## Requirements

To build:

- .NET 10 SDK (the port targets `net10.0`)
- `RecompOne` initialized as a submodule next to this folder (`../RecompOne`),
  tracking the `courier-crisis` branch of `salmon85/RecompOne`:
  `git submodule update --init --recursive` from the repository root

To play a release: your own copy of `Courier Crisis (USA)` as `.bin`, `.cue` or
`.chd`. No BIOS is required.

## Layout

```
CourierCrisisPort/
  config/
    Courier_Crisis.json       USA recompiler configuration
    funcmaps/                 USA function maps (main + GAME.EXE overlay)
  generated/                  recompiled C# (committed so CI can build releases)
  BootEntry.cs                USA boot loader
  Patches.cs                  draw-buffer wait and music-selection glue
  Program.cs                  entry point
  CourierCrisis.csproj        references RecompOne.Runtime
../CourierCrisis.Shared/      disc path/validation + per-user data dir
../CourierCrisisLauncher/     desktop launcher (disc picker, EU music, Launch)
```

The boot executable is recompiled as the main image and `GAME.EXE` (loaded with
`LoadExec`) as the overlay.

## Recompiling

The committed `generated/` output was produced from the USA disc. Regenerate it
if you change the recompiler config or the runtime.

```bash
export DOTNET_ROOT=/path/to/dotnet10
export PATH="$DOTNET_ROOT:$PATH"

dotnet build RecompOne/RecompOne.Recompiler/RecompOne.Recompiler.csproj -c Release

dotnet RecompOne/RecompOne.Recompiler/bin/Release/net10.0/recompone.dll \
    CourierCrisisPort/config/Courier_Crisis.json
```

The project checks for `generated/main.cs` and enables the USA build at compile
time.

## Building and running

```bash
cd CourierCrisisPort
dotnet build CourierCrisis.csproj -c Release
dotnet bin/Release/net10.0/CourierCrisis.dll "/path/to/Courier Crisis (USA).cue"
```

The game plays the boot logo and intro movie(s), then loads `GAME.EXE` and runs
the frontend/demo. European cues are rejected with a clear error.

For the release layout, build the launcher next to the game:

```bash
dotnet publish CourierCrisisPort/CourierCrisis.csproj -c Release -r linux-x64 --self-contained true -o publish/linux-x64
dotnet publish CourierCrisisLauncher/CourierCrisisLauncher.csproj -c Release -r linux-x64 --self-contained true -o publish/linux-x64
```

`--direct` boots `GAME.EXE` immediately (skipping the intro) for faster
iteration. The launcher forwards it to the game:

```bash
dotnet bin/Release/net10.0/CourierCrisis.dll "/path/to/game.cue" --direct
```

### Music selection

The USA disc includes the European frontend playlist as playlist 6. By default
the port uses the USA playlist; tick **Use European music selection** in the
launcher (or pass `--EU`) to use the EU frontend music selection with the USA
disc:

```bash
dotnet bin/Release/net10.0/CourierCrisis.dll "/path/to/Courier Crisis (USA).cue" --EU
```

This is a music selection only; European discs are still rejected.

### Europe

European disc support is not part of this branch. The EU port, PAL 60 Hz mode
and attract-demo fixes are preserved in the `eu-support-archive` branch.

## Runtime fixes

The following changes were required in RecompOne (`../RecompOne`). They are
generic fixes, not game-specific hacks beyond the pad-buffer layout:

1. **Digital pad buffer size** (`RecompOne.Runtime/Bios/BiosB.cs`)
   `PadRead` always wrote four analog-stick bytes after the 4-byte button word.
   Courier Crisis stores its IntRP chain node immediately after its 4-byte PAD
   buffer, so the extra bytes corrupted the interrupt chain. The analog bytes
   are now only written when the configured pad is actually analog.

2. **DrawSync completion callback** (`RecompOne.Recompiler/CodeGen/SdkPatches.cs`,
   `RecompOne.Runtime/sdk/LibGpu.cs`)
   `DrawSyncCallback` is now HLE'd, and the registered callback is invoked when
   GPU work completes (`DrawOTag`/`DrawPrim`) and on `DrawSync(0)`. Courier
   Crisis uses this callback to release its double-buffered draw buffers; without
   it the game spins forever waiting for a free buffer.

3. **BIOS C0 table / memory card cleanup** (`RecompOne.Runtime/Bios/BiosB.cs`)
   `B0(0x56)` (`GetC0Table`) was returning zero. PsyQ libcard's `_ExitCard`
   dereferences `C0Table[6]` (the exception handler) and patches its card hook,
   so saving crashed while writing through a null-derived pointer. The runtime
   now provides the real low-RAM C0 layout at `0x674` and a writable stand-in
   exception handler at `0xC80`.

4. Both PAD ports are configured as `PadKind.Digital` in `Program.cs`, matching
   the era of the game.

5. **SPU IRQ / SpuSt streaming** (`RecompOne.Runtime/Hardware/Spu.cs`)
   The SPU now models the IRQ address register (`0x1F801DA4`), the SPUSTAT
   IRQ-pending bit, and IRQ9 generation when a voice reads ADPCM data at the
   IRQ address. Courier Crisis's CD music uses the libspu `SpuSt` streaming
   engine, which parks in SpuSt state `0x32` after the first priming transfer
   without this interrupt; `SpuStTransfer` never re-points the voices at the
   two 24-block RAM rings. With the IRQ in place the engine refills the SPU
   buffers from the rings and music plays.

   The IRQ must be asserted once per crossing, when the voice is reading the
   block at the IRQ address. An earlier version checked both the previous and
   next addresses, which raised IRQ9 twice per crossing. That made the SpuSt
   engine refill twice as fast, so music played fast and streamed voice
   samples were cut off. The check now happens once, before the block is
   decoded.

6. **CD streaming state across `LoadExec`** (`RecompOne.Runtime/sdk/LibCd.cs`)
   The boot executable uses libcd's stream ring (`StSetRing`/`StSetStream`) for
   the intro movie and never tears it down before loading `GAME.EXE`. Because
   the runtime's `LibCdStream` state is global, the music module's later `ReadS`
   was being intercepted by the still-active movie stream, so the CD-ready
   callback (`func_80081B54`) never ran and the music ring stayed empty.
   `LibCd.Detach` now resets the stream state when a new executable is loaded.

7. **CD per-sector data callbacks / stream pacing** (`RecompOne.Runtime/sdk/LibCd.cs`)
   When a ready callback registers a data callback and consumes the sector with
   `CdGetSector` (as Courier Crisis's music module does), the data callback is
   now delivered for that same sector before the position advances. Without
   this, the ring producer pointer (`stream+8`) fell behind the DMA consumer
   pointer (`stream+0xC`) and the SpuSt engine replayed stale blocks. The
   ready-only pump also delivers several sectors per frame instead of one, so
   the 24-block music rings stay full at 30–60 fps.

`config/Courier_Crisis_debug.json` is a diagnostic variant of the USA config
that emits a per-function trace; expect it to run much slower and produce a
large log.

## Known issues

### USA
- None known.

### EU (`eu-support-archive`)
- The EU build can crash or hang after a collision that makes a car stop and
  restart its engine (brake screech + engine-start sound). Muting the entire
  in-race sound driver avoids it, but also removes the bike/car effects. The EU
  car/sound data overlaps the race arena and sound buffers; the playback fix is
  still open.

## Notes

- `generated/` contains code derived from the game disc. It is committed so
  GitHub Actions can build release binaries; the release still requires your
  own disc and does not include one. Do not redistribute the disc image.
- The port uses RecompOne's OpenGL backend. On headless machines use
  `SDL_VIDEODRIVER=dummy` only for smoke tests; screenshots require a real or
  virtual X display.
- Settings, memory cards, mods and the cue cache are stored in
  `%LOCALAPPDATA%\CourierCrisis` (Windows) or `~/.local/share/CourierCrisis`
  (Linux). Override with `COURIER_CRISIS_DATA_DIR`.
