# Approved sources (the ONLY external sources allowed)

| Tag | Source | Use it for | How to query |
|---|---|---|---|
| `[vorp-docs]` | https://docs.vorp-core.com/api-reference/ | VORP Core, Character, Inventory, Callbacks, Notify, Menu, utils | WebFetch the page; or Context7 `resolve-library-id "vorp"` |
| `[rdr3natives]` | https://rdr3natives.com/ | Native names, params, return types, hashes | WebFetch / search by native name or hash |
| `[femga]` | https://github.com/femga/rdr3_discoveries | Discovered hashes: weapons, peds, horses, clothes, animations, AI, ptfx, audio, interiors, imaps | Browse repo folders; raw files via raw.githubusercontent.com |
| `[Halen84]` | https://github.com/Halen84/RDR3-Native-Flags-And-Enums | Flag/enum values for natives (e.g. task flags, ped config flags) | Find the enum file matching the native's param |
| `[spooni-props]` | https://spooni.pages.dev/props | Prop/object model names | Search by keyword, copy exact model name |
| `[spooni-map]` | https://spooni.pages.dev/map | World coordinates (vector3/vector4) | Pick point, copy coords exactly |
| `[rdr2mods-scen]` | https://www.rdr2mods.com/wiki/pages/list-of-rdr2-scenarios/ | Scenario names for `TaskStartScenarioInPlace` etc. | Exact string from the list |
| `[rdr2mods-anim]` | https://www.rdr2mods.com/wiki/pages/list-of-animations-dictionaries-and-animations-r21/ | Anim dict + anim name pairs | Dict AND clip must both come from the list |
| `[context7]` | Context7 MCP | Latest docs for VORP, CFX/FiveM-style Lua runtime, oxmysql, etc. | `resolve-library-id` → `get-library-docs` with a topic |

## Rules
- Prefer **repo code** over any source: if the server already calls something, copy that pattern.
- Natives: RedM uses `Citizen.InvokeNative(0xHASH, ...)` for many natives that have no named wrapper. Copy the hash **exactly** from rdr3natives; never type it from memory.
- Hashes for models: use backtick hashing `` `model_name` `` or `joaat("model_name")` with the exact name from the source.
- If a source page cannot be fetched, say so and mark `-- TODO(verify)`. Do not substitute memory.
- Never pull code from random forums/pastebins. Other sources only if the user explicitly approves.
