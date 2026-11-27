# Cursed Waves

A wave-based tower defense game for Roblox, with one push-your-luck hook: between waves you either
**bank** your rewards or **curse** the next wave for a multiplied payout against tougher enemies.
Curses stack, so every run becomes a running bet ("four curses deep on wave 12").

Written in Luau with [Rojo](https://rojo.space), so the whole game lives as text in git and syncs
into Roblox Studio. Built on the pipeline from
[roblox-pipeline-starter](https://github.com/JonahXA/roblox-pipeline-starter).

## How a run works

1. Place towers on buildable ground with in-run cash.
2. Enemies walk a fixed path and towers auto-target them. Leaks cost base health.
3. Kills and wave clears pay cash, which you spend on more towers and upgrades.
4. **Between waves: bank or curse.** Each curse adds a modifier and raises the payout.
5. The run ends when the base falls or the final wave is cleared. XP and unlocks carry over.

| Content | |
|---|---|
| Towers | Pea (single target), Splash (area), Frost (slow), Sniper (armour-piercing), 3 upgrade tiers each |
| Enemies | Grunt, Runner, Tank, Swarm, and a Boss every 10th wave |
| Curses | Haste ×2, Armour ×2, Horde ×2.5, Fog ×2.5, Blight ×3, stacking multiplicatively on payout |

## Engineering

- **Server-authoritative.** The client sends intents only. Cash, placement validity, damage and
  wave state are all decided on the server.
- **Content as data.** Every tower, enemy, wave and curse is a table in
  [`src/shared/Config.luau`](src/shared/Config.luau), so balancing means editing numbers, not code.
- **Persistence.** DataStore profiles with retries, versioned migration, autosave and a shutdown
  flush. Run state is in memory on purpose: a run is meant to be lost.
- **Instrumented for tuning.** Each profile records curses taken and deaths while cursed, and the
  game reports them to Roblox analytics. That shows whether the curse is a real decision or a trap.
- **Quality gates.** StyLua formatting and Selene linting. Selene is the real check, since
  `rojo build` doesn't parse Luau.

## Layout

```
src/shared/   Config (every tunable), Types, Remotes, Audio
src/server/   Match, Map, Enemy, Tower, Economy, Data, Monetization, Telemetry services
src/client/   Camera, HUD, tower placement preview
docs/         GAME-SPEC.md (design and numbers), METRICS.md (kill criteria), SETUP.md
```

## Run it

```bash
rokit install
rojo serve
```

Then connect the Rojo plugin in Roblox Studio. Full setup is in [docs/SETUP.md](docs/SETUP.md).

## Status

The full game loop is implemented: waves, towers, curses, economy, persistence, onboarding, audio
and a presentation pass. Monetization IDs in `Config.luau` are still `0`, so purchases do nothing
until they're set. The launch bar (like ratio, session length, D1 retention) is set in advance
in [docs/METRICS.md](docs/METRICS.md).
