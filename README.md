# Dead Slow Ahead

A harbour berthing game. You have a 200-metre cargo ship, two tugboats, and one instruction: bring her alongside the quay — square, centred, and slow enough that nothing breaks.

![Bringing the ship alongside the berth](docs/screenshot.png)

Everything is generated at run time: the physics is a fixed-step hydrodynamics model, the art is canvas 2D, and the sound is synthesised with the Web Audio API. There are no image, audio or font downloads, and the game makes no network requests while it runs.

## Status

There is no hosted demo right now — the old `mooring-game.vercel.app` deployment is gone. The production build is a single self-contained `index.html`, so running it locally (below) or dropping that file on any static host is all it takes.

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Type-check, then build a **single self-contained `dist/index.html`** |
| `npm run preview` | Serve the production build |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run selfcheck` | Headless logic checks (collision, level generation, spawn safety) |

The production build is one file: open `dist/index.html` straight from disk, host it anywhere, or wrap it for a desktop/mobile shell. No runtime dependencies.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Engine ahead / astern (astern is ⅓ speed) | `W` `S` (or `↑` `↓`) | ▲ / ▼ |
| Bow tug port / starboard | `Q` `E` | Bow pad |
| Stern tug (or the ship's rudder when detached) | `A` `D` | Stern pad |
| Both tugs together | `←` `→` | Link mode, then Push / Pull |
| Attach / cast off tugs | `T` | Anchor button |
| Ship horn | `H` | Horn button |
| Pause | `P` / `Esc` | Pause button |
| Mute | `M` | Options → Sound |

## How a contract works

1. **Approach** — line the ship up with the berth and kill your speed early. She carries a lot of momentum and the water pushes back.
2. **Summon tugs** inside the pilot station, or handle her on the engine and rudder alone if you prefer — but the rudder is feeble, about 4 °/s. Two tugs on the hull swing her at around 20 °/s, and that is what makes a 200 m hull turn in a basin. The clock and the briefing wait for your first command.
3. **Berth** — park inside the dashed outline, parallel to the quay, nearly stopped, and hold station until the lines are secured.
4. **Departure contracts** reverse this: unmoor, clear the fairway, and cast the tugs off before crossing the pilot limit. Dragging them into open water fines you, then revokes the contract.

Scoring rewards precision and a clean hull; consecutive perfect berths multiply the fee. Best runs are kept in a local harbour log, one entry per callsign — the callsign is remembered on this device, so repeat runs refine your own record instead of stacking up duplicates.

## The water is not still

Every generated level carries a current vector: a sideways set, up to about 6 units/s on the later contracts, that keeps pushing the hull even with the engine stopped. From the later levels a slow gust factor modulates it, so the push comes and goes on a period of seven to twelve seconds. You correct for it rather than fight it, and the drawn current lines show you which way it is going.

The level generator also handles the rest of the variability: berth length, approach distance and offset, buoys, rocks, cranes, the pilot boundary, and the departure exit channel. `npm run selfcheck` exercises the invariants.

## Project layout

```
src/
  App.tsx                 phase state machine, screen wiring
  components/
    Hud.tsx               in-game instrument strip, status, tutorial card
    Screens.tsx           menu, pause, score breakdown, game over
    TouchControls.tsx     on-screen pad (portrait + landscape)
    icons.tsx             inline SVG icon set
  game/
    Game.ts               engine: loop, input, physics, scoring, camera
    render.ts             canvas world drawing
    levels.ts             deterministic level generator
    constants.ts          hull, propulsion, drag and rate limits
    math.ts               vectors, SAT collision, helpers
    particles.ts          particle system
    audio.ts              procedural Web Audio
    highscores.ts         harbour log in localStorage
    savedRun.ts           resumable run state
  utils/cn.ts
scripts/selfcheck.ts      headless invariant checks
docs/HUD_UI_AUDIT.md      UI audit that preceded this release pass
```

## Performance notes

- Physics runs on a fixed 120 Hz step with a clamped accumulator, so a slow frame cannot explode the simulation.
- Rendering caches the water tile, the star field and the vignette instead of rebuilding gradients per frame.
- The particle system has a hard cap and recycles its oldest slot.
- UI chrome is measured once every 0.4 s so the camera frames the ship in the space the HUD and the touch pad leave free, on any aspect ratio.

## Accessibility

- Full keyboard play, visible focus rings, `aria-pressed` on toggles, and the hull bar exposed as a progressbar.
- Pinch-zoom is disabled on purpose: a two-finger zoom mid-manoeuvre would fight the on-screen controls. Text is sized to stay legible without it.
- `prefers-reduced-motion` disables screen shake, flashes, hit-stop and UI animation loops.
- No emoji or platform-dependent glyphs in the interface.

## What I would do next

- **Put it back online.** The single-file build makes this a five-minute job on any static host, and a game nobody can open is hard to show anyone.
- **A tide.** The water level is fixed today. A tide curve over a contract — clearance under the keel, a fender line that moves, a berth that is easier at high water — is the mechanic the game is still missing, and it is the one the repo description promises.
- **Wind on the hull above the waterline.** The current is modelled; a crosswind on that much superstructure would make the last twenty metres feel different again.
- **More than one hull.** The physics constants are all in one place (`src/game/constants.ts`), so a laden tanker that answers nothing for eight seconds is a config away.
