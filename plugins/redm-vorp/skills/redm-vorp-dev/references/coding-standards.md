# Coding standards

## Resource layout
```
resource_name/
├── fxmanifest.lua      -- fx_version 'cerulean', game 'rdr3', rdr3_warning line, lua54 'yes'
├── config.lua          -- all tunables; no magic numbers in logic
├── shared/             -- optional, loaded both sides
├── client/main.lua
├── server/main.lua
└── locale/en.lua       -- if the project uses locales
```
Mirror the manifest of an existing resource in the repo (same rdr3_warning line, same deps style).

## Lua
- `local` everything. No globals except `Config` (and whatever the repo already uses).
- Names: `camelCase` locals/functions, `PascalCase` for tables/modules, `UPPER_SNAKE` for constants.
- Event names: `resourceName:server:action` / `resourceName:client:action`.
- No `while true do Wait(0)` without a sleep strategy — use distance-based dynamic waits.
- Clean up on `onResourceStop` (delete spawned entities, blips, prompts).
- DB: use the same library the repo uses (usually `oxmysql` via `MySQL.query`/`exports.oxmysql`). Parameterised queries only.

## Security
- Server validates everything (see vorp-patterns checklist).
- Never `TriggerClientEvent(-1, ...)` with private data.
- Log economic actions (money/items) with identifier + charid.
