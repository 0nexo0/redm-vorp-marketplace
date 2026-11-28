# AGENTS.md — Rules for any AI coding agent (Claude, Codex, Cursor, Copilot…)

## Context
RedM (Red Dead Redemption 2 roleplay) server on the **VORP** framework, Lua 5.4.
Full inventory of resources, events, exports, callbacks, commands and DB tables: **`CODEBASE_MAP.md`**.

## Rule 0 — No hallucination
Every function, native, hash, flag, event, export, prop, animation, scenario and coordinate must be traceable to:
1. existing code in this repo (preferred), or
2. one approved source:
   - VORP API — https://docs.vorp-core.com/api-reference/
   - Natives — https://rdr3natives.com/
   - Discoveries/hashes — https://github.com/femga/rdr3_discoveries
   - Flags & enums — https://github.com/Halen84/RDR3-Native-Flags-And-Enums
   - Props — https://spooni.pages.dev/props · Map coords — https://spooni.pages.dev/map
   - Scenarios — https://www.rdr2mods.com/wiki/pages/list-of-rdr2-scenarios/
   - Animations — https://www.rdr2mods.com/wiki/pages/list-of-animations-dictionaries-and-animations-r21/
   - Latest library docs — Context7 MCP
3. If not traceable → write `-- TODO(verify): ...` and report it. Never guess.

## Workflow
1. **Exists?** Read CODEBASE_MAP.md → grep → reuse.
2. **Needed?** State client/server split, events, config, DB, items. Ask if money/DB/permissions are ambiguous.
3. **Verify** each identifier (cite the source in your reply).
4. **Build** following the standards below.
5. **Debug/Test** — lint + in-game test plan with expected output and rollback.
6. **Record** — CHANGELOG.md `[Unreleased]`; re-generate CODEBASE_MAP.md if structure changed.

## Standards
- Layout: `fxmanifest.lua`, `config.lua`, `client/`, `server/`, `shared/`, `locale/`.
- `local` everything; `Config` is the only global you add.
- Events: `resource:server:action` / `resource:client:action`.
- Server validates: source, character, job/grade, distance, amounts (from Config), cooldowns.
- Parameterised SQL only. Clean up entities/blips/prompts on `onResourceStop`.
- No `Wait(0)` loops without distance-based sleep.
- `Config.Debug` gates all debug prints.

## Definition of done
- [ ] Lint passes on changed files
- [ ] All identifiers cited or marked TODO(verify)
- [ ] Test plan given
- [ ] CHANGELOG.md updated
- [ ] CODEBASE_MAP.md regenerated if resources/events/exports/DB changed
