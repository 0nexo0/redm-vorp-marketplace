# VORP patterns — CHECK BEFORE USE

> These are starting points, not truth. VORP APIs change between versions.
> Before using any call below: (1) grep the repo for an existing usage, (2) confirm on
> https://docs.vorp-core.com/api-reference/ or Context7. If the repo's vorp_core version
> differs, the repo wins.

## Find the installed versions first
```bash
grep -n "version" resources/**/vorp_core/fxmanifest.lua resources/**/vorp_inventory/fxmanifest.lua 2>/dev/null
```

## Core object (newer VORP)
```lua
local Core = exports.vorp_core:GetCore()   -- verify name in docs for installed version
```
Older resources may use `TriggerEvent("getCore", function(core) ... end)`. Match what the repo uses.

## Server: get the player's character
```lua
local user = Core.getUser(source)              -- verify
if not user then return end
local character = user.getUsedCharacter        -- verify (property vs function differs by version)
-- character.identifier, character.charIdentifier, character.money, character.job ...
```

## Currency / items / notify / callbacks
Look these up every time in the docs sections:
- Character → currency add/remove
- Inventory → add/remove/can-carry items, register usable items
- Notify → tip/right-tip/objective notifications
- Callback → register (server) / trigger (client)

Write the verified signature into a comment the first time it is used in a file:
```lua
-- [vorp-docs] Inventory.addItem(source, item, amount, metadata, cb) checked 2026-xx-xx
```

## Server-authoritative checklist
- [ ] Validate `source` exists and has a character
- [ ] Re-check job/grade/permission on server
- [ ] Re-check distance (server-side coords) for interaction events
- [ ] Re-check price / amount from server `Config`, never from client args
- [ ] Rate-limit or cooldown spammable events
