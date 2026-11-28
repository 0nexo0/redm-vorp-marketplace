# redm-vorp — Claude Code plugin

Scoped, no-hallucination RedM/VORP development kit.

## What's inside
```
plugins/redm-vorp/
├── .claude-plugin/plugin.json      plugin manifest
├── .mcp.json                       Context7 MCP (latest docs)
├── skills/redm-vorp-dev/SKILL.md   the brain: workflow + verification rules
│   └── references/                 your 8 sources, VORP patterns, natives lookup, standards, debug/test, changelog format
├── commands/                       /redm-vorp:init, map-codebase, new-resource, debug, verify
├── agents/vorp-verifier.md         read-only subagent that checks every identifier against the sources
├── hooks/hooks.json                Stop: blocks finishing if Lua changed but CHANGELOG didn't
│                                   PostToolUse: lints every .lua Claude writes
├── scripts/                        map-codebase.sh, lint-lua.sh, changelog-guard.sh
└── templates/                      CLAUDE.md, AGENTS.md, CHANGELOG.md for your repo root
```

## Install (Claude Code CLI)
```bash
# 1. put this folder somewhere permanent, e.g. ~/claude-plugins/redm-vorp-marketplace
# 2. inside Claude Code:
/plugin marketplace add ~/claude-plugins/redm-vorp-marketplace
/plugin install redm-vorp@redm-vorp-marketplace
# 3. restart Claude Code, then in your server repo:
/redm-vorp:init ./resources
```
Share with your team: push this folder to a GitHub repo and use `/plugin marketplace add <owner>/<repo>`.

Requirements: `git`, `bash`, `node`/`npx` (for Context7). Optional: `lua5.4` or `luacheck` for real syntax checks.

## Day-to-day
- "make a fishing sell point at Saint Denis" → skill triggers automatically
- `/redm-vorp:new-resource vorp_fishing_sell sell fish to NPC buyer`
- `/redm-vorp:debug "SCRIPT ERROR: @vorp_stables/client/main.lua:88 attempt to index nil"`
- `/redm-vorp:verify resources/[custom]/my_script`

## Customise
- Add a source → `skills/redm-vorp-dev/references/sources.md` + `agents/vorp-verifier.md`
- Change rules → `SKILL.md` (all projects) or your repo's `CLAUDE.md` (one project)
- Disable changelog enforcement → remove the `Stop` block in `hooks/hooks.json`
