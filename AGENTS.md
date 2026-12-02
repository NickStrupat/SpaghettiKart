# Notes for coding agents

This fork of SpaghettiKart (the MK64 PC port) adds online multiplayer with rollback netcode, on the `netplay` branch.
Read `docs/NETPLAY.md` first: it records the design, the owner's decisions, the state of each part and the pitfalls
found so far. Each header in `src/port/netplay/` describes its own part.

## Build

```sh
cmake --build build-cmake                    # the game: build-cmake/SpaghettiKart.app on macOS
cmake --build build-relay                    # the relay server: build-relay/netplay-relay
cmake build-cmake                            # after adding a source file (sources are globbed)
cmake --build build-web                      # the browser build: build-web/web/, see docs/WEB.md
```

The game needs the extracted `mk64.o2r` (on macOS in `~/Library/Application Support/SpaghettiKart/`).

The `libultraship` submodule is the owner's fork, branch `eight-ports` (upstream plus 8 controller ports and two
small fixes, see decision 12 in `docs/NETPLAY.md`).

The app targets macOS 15 (`CMAKE_OSX_DEPLOYMENT_TARGET` in `CMakeLists.txt`) and bundles its libraries, so it can be
copied to another Mac. Homebrew's SDL2 and libzip only run on the newest macOS; `build-cmake` is configured against
copies built by `tools/macos-build-deps.sh` instead (see `docs/BUILDING.md`). Check a build with
`vtool -show-build` on the executable and on `Contents/Frameworks/*.dylib`: no `minos` above 15.0.

## Before calling a change done

Any change to simulation code (anything under `src/` that runs during a race) or to `src/port/netplay/` can break
determinism, which only shows up between two running games.

1. `python3 tools/netplay-sim.py`: 39 scenarios, run side by side, about 10 minutes; every one must pass. Changes to the menus count
   too: a room's shared console runs them in lockstep.
2. For relay or protocol changes: `python3 tools/netplay-relay/test_relay.py build-relay/netplay-relay`, and again
   with an AddressSanitizer build of the relay (the command is in the Testing table of `docs/NETPLAY.md`).
3. For a new kind of race state, or memory handling: `tools/netplay-stress.sh`, the rollback stress run on every track
   (`SK_DETERMINISM_ROLLBACK=8`, see `src/port/netplay/DeterminismHarness.h`), ideally with the AddressSanitizer build
   described in `docs/NETPLAY.md`.

When a scenario desyncs, diff the peers' `*.kept.txt` reports in its log folder, or rerun with `SK_NETPLAY_DUMP=1` and
compare the start states with `tools/netplay-diff.py`.

The browser build shares the game's code: after a change to it, build `build-web` too and load the page
(`python3 tools/web-serve.py`) with `tools/web-check/check.mjs`, which uses a headless Chrome of its own, not the
owner's browser. For simulation changes, `tools/web-check/stress.mjs` runs the rollback stress races in the browser,
and with `NATIVE=` replays them on the desktop build. For netplay changes, `tools/web-check/netplay.mjs` races browsers
against each other (or against a desktop game) through a local relay. A "function signature mismatch" warning from its linker is a call that will stop the game;
`docs/WEB.md` lists the other pitfalls.

## Rules

- Check the pitfalls in `docs/NETPLAY.md` before touching simulation code. The usual ones: draw code writes simulation
  state; memory-pool buffers are not in snapshots; allocations inside a simulated frame go to the sim arena (use
  `SimHeapPause` for anything else: settings, the music player, logs that keep memory); nothing machine-local (time, audio randomness, frame-buffer indices) may feed
  back into the simulation.
- Mutable globals in simulation files are snapshotted automatically (`SimSection.h`). Wrap anything that is not
  simulation state in `NOT_SIM_STATE_BEGIN` / `NOT_SIM_STATE_END`.
- Test with throwaway settings folders (`SHIP_HOME`); the simulator makes its own. Never edit the owner's own config
  or saves.
- The owner may be playing the game while you work: stop or capture only processes you started, by their PID, never
  by name. Capture game windows only, never the whole screen. `SK_TEST_SCREENSHOTS` (see
  `src/port/netplay/TestScreenshots.h`) saves the game's own frames as PNGs without any screen capture.
- Match the surrounding code: its comment density, naming and idiom. New netplay code follows the style of the
  existing files in `src/port/netplay/` (doc comments on declarations, plain-language comments on why).
- Update the documentation after a change, in the same commit: `docs/NETPLAY.md` (the state of each part, decisions,
  pitfalls found), `docs/8P-STATUS.md` for 5 to 8 player work, `docs/WEB.md` for the browser build, the header of
  any file whose behaviour changed, and this file (build steps, tests, scenario counts). A change isn't done while
  the documents describe the code as it was.
- Commit messages start with `Netplay: ` for netplay work. Commit and push only when asked.
- Mac to Mac is the only target for now; don't spend effort on Windows or Linux unless asked.
