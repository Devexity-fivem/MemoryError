# devexitylib

Unified RuneScape 3 helper library for MemoryError bot scripts — everything lives under the `DX` namespace. Version 1.5.2.

Requires the bot-provided `api` module (`require("api")`) and client globals (`FFPOINT`, `Interact`, `Inventory`, `Equipment`, `Perks`, ...). No API calls are made at load time, so it is safe to `require` at the top of any script.

## Install

Copy the repo's `Lua_Scripts/` contents into your scripts directory. The important layout is:

```text
Lua_Scripts/
  devexitylib.lua                  -- root shim; makes require("devexitylib") work
  bank.lua                         -- optional compatibility shim for require("bank")
  devexitylib/
    devexitylib.lua                -- the actual library
    bank.lua                       -- optional namespace shim
```

Copying only the `devexitylib/` folder is not enough for `require("devexitylib")`: the bot's Lua loader does not automatically treat that folder as a package. If you intentionally copy only the folder, use `require("devexitylib.devexitylib")` and access the bank through `DX.Bank`; the compatibility shims will not be available.

With the normal layout:

```lua
local DX   = require("devexitylib")  -- root shim loads devexitylib/devexitylib.lua
local BANK = DX.Bank                 -- preferred; require("bank") also works when shims are installed
```

## Quick start — a complete script skeleton

```lua
local API = require("api")
local DX  = require("devexitylib")

local ROCK = { 113028, 113029 }   -- object ids
local LOOT = { 453 }                -- ground item ids

local session = DX.Session.new({ "MINING" })

-- Script Manager detects the literal Read_LoopyLoop loop. DX.run owns the
-- real loop; this outer wrapper executes DX.run once and then exits.
while (API.Read_LoopyLoop()) do
    DX.run(function()
        -- 1. interact with the nearest matching object
        if not DX.State.objectsPresent(ROCK, 8, { 0 }) then
            DX.Walk.navigate(FFPOINT.new(3289, 3304, 0))     -- long-range walk
            return
        end
        if DX.Objects.interact(ROCK, { op = DX.Act.OBJ_OP1, maxdist = 8 }) then
            session:bump("rock clicks")
        end
        DX.Wait.ticks(1)

        -- 2. survival + looting
        DX.Consumables.eat(DX.Data.Food, 50)
        DX.Ground.loot({ ids = LOOT, maxdist = 10, radius = 10 })

        -- 3. report
        print(string.format("XP/hr: %.0f | rock clicks: %d", session:xpHr("MINING"), session:count("rock clicks")))
    end, { consoleFile = "miner_console.txt" })
    break
end
```

`DX.run` owns the main loop: it checks login/lobby state every iteration, periodically checks the known random-event NPC set, `pcall`-guards your step (an error logs and continues instead of killing the script), and periodically saves the console. Your function is one **loop step** — keep it short and non-blocking; use `DX.Wait` for deliberate pauses.

MemoryError's Script Manager classifies files by the literal text `while (API.Read_LoopyLoop()) do`; a file containing only `DX.run(...)` is treated as a helper module and hidden. Keep that outer one-shot loop in standalone scripts even though `DX.run` performs the actual looping.

## Conventions worth knowing once

- **Core DX helpers are dot-call**: `DX.Objects.find(...)`, not `DX.Objects:find(...)`. Instance/legacy APIs (`DX.Bank`, `DX.Quest`, `DX.Slib`, `DX.PlayerManager`, sessions and state trackers) keep `:`-method style; `DX.Spectre` is dot-call.
- **Entity types** (used by `find`/`present` scans): `0` = scenery object, `1` = NPC, `3` = ground item, `12` = decorative object. `DX.Objects`, `DX.NPC`, `DX.Ground` already pick the right defaults.
- **Actions** are `{ action, route }` pairs in `DX.Act` — verified menu slots (`DX.Act.OBJ_OP1`, `DX.Act.NPC_ATTACK`, `DX.Act.TAKE`, ...). Pass as `op`: `DX.Objects.interact(id, { op = DX.Act.OBJ_OP2 })`. If you need a custom pair, pass `action`/`route` explicitly or sniff the right one with the client's DoAction debug.
- **Distances are tiles.** `find`/`present` scans default to 25 tiles, while interact wrappers default to 50. Always pass a smaller sane value; scanning is the expensive part of a loop.
- **`sol::vector` returns** (e.g. `GetAllObjArray1`) break `pairs()` and may be 0-indexed — wrap them with `DX.Util.userdataToTable` before iterating, or use `ipairs` where the function documents it.
- **Maintained `DX.*` wrappers return neutral values on transient native-call failures** (`false`, `nil`, `0`, or `{}` as documented). Direct `API.*` calls outside DX still need their own guards.
- **`Player.Animation` / `API.CheckAnim` go stale** during channeling, and movement flags such as `ReadPlayerMovin2` can stay latched — never gate progress or movement on those reads alone. Use `DX.State` or position deltas (below).

## Module index

| Namespace | Contents |
|---|---|
| Top level | `DX.VERSION`, `DX.API` (the loaded bot API), `DX.run(stepFn, opts)` |
| `DX.Data` | Static id tables: `Ores`, `Runes`, `Food`, `Potions`, `Locations`, `Objects`, `AbilityIds`, `BuffIds`, `DebuffIds`, `Abilities`, `Buffs`, `Debuffs` |
| `DX.Util` | `isEmpty`, `tableIncludes`, `concat`, `distinct`, `distinctBy`, `labelOf`, `userdataToTable`, `userdataToString`, `tableToString`, `fmtTime`, `fmtNum`, `perHour`, `now` |
| `DX.Game` | `isLoggedIn`, `isRunning`, `stateChecks`, `antiIdle`, `handleRandomEvents`, `canUseLodestone` |
| `DX.Wait` | `sleep`, `randomSleep`, `forCondition`, `ticks`, `forAnimation`, `forCoords` |
| `DX.State` | `itemCount`, `objectsPresent`, `newTracker` — progress/channel detection; tracker methods `sample`, `idleSec`, `isActive`, `isChanneling`, `waitForProgress` |
| `DX.Interface` | `isWorldSelectionOpen`, `isCraftingOpen`, `isChooseOptionOpen`, `isCookingOpen`, `isSmeltingOpen`, `isTeleportSeedOpen`, `isNoneOpen`, `openInventory`, `openLootWindow`, `lootAll`, `loadActionBar` |
| `DX.Inventory` | Maintained inventory-class wrappers: `isOpen`, `isFull`, `isEmpty`, `freeSpaces`, `contains`, `containsAll`, `containsAny`, `items`, `get`, `first`, `count`, named `action`, `rawAction`, `eat`, `use`, `rub`, `equip`, `drop`, `note`, `useOn`, `hasFood`; read calls share the per-tick `DX.Scan` inventory window |
| `DX.Equipment` | Maintained equipment-class wrappers: `isOpen`, `open`, `contains`, `containsAny`, `items`, `get(slot)`, `id(slot)`, `xp(slot)`, named `action`, `rawAction`, `unequip` |
| `DX.Perks` | Augmented-item/perk reads: `allItems`, `equipmentItems`, `inventoryItems`, `isEquipped`, `isInInventory`, `mainhand`, `offhand`, `chest`, `legs`, `itemInSlot`, `itemXp`, `itemLevel`, `findItems`, `id` |
| `DX.Player` | `coordInArea`, `inArea`, `inRect`, `hasTarget`, `targetId`, `isTargeting`, `isTargetingId`, `waitForTarget`, `waitForTargetId`, `moveAndAttack`, `isAuraActive` |
| `DX.Ability` | `get`, `isReady`, `use`, `useSpecial`, `canUse`, `anyQueued`, `isQueued`, `canQueue`, `surge`, `dive` |
| `DX.Prayer` | `isTabOpen`, `toggleTab`, `usingNormal`, `usingCurses`, `isActive`, `isSoulSplit`, `isDeflectMelee`, `isDeflectMagic`, `isDeflectRanged`, `isDeflectNecro`, `activate`, `deactivate`, `flick`, `restore`, `hasChronicleAttraction`, `isChronicleAttractionActive` |
| `DX.Magic` | `isNormal`/`isAncient`/`isLunar`, `highAlch`, `disassemble` |
| `DX.Consumables` | `eat`, `isOverloaded`, `drinkOverload`, `drink`, `hasItems` |
| `DX.Necro` | `necrosisStacks`, `soulStacks`, `conjuresAlive`, `inLivingDeath`, `canUseSpec`, `livingDeathRotation`, `bestAbility`, `bestAbilityNoUltimates`, `revoSupport`, `aoe` |
| `DX.Summoning` | Familiar state/storage wrappers: `hasFamiliar`, `hasBOB`, `familiarName`, `familiarSecondsLeft`, `canRenew`, `spellPoints`, `points`, `level`, `health`, `healthMax`, `storageFree`, `storageItems`, `storageContains`, `isTabOpen`, `isStorageOpen`, `castSpecial`, `openStorage`, `giveAll`, `takeAll`, `take`; legacy helpers `familiarMinutesLeft`, `renewAtWarRetreat` |
| `DX.WarRetreat` | `isAt`, `teleport`, `prepare` |
| `DX.Skilling` | `oreBoxCount`, `runeCount`, `noteItem` |
| `DX.Lodestone` | `teleport(lode)`, `isAt(lode)` + prebuilt lodestones (`FALADOR`, `LUMBRIDGE`, `WENDLEWICK`, `UM`, ...) |
| `DX.Act` | Verified menu-option `{action, route}` pairs: `OBJ_OP1`, `OBJ_OP2`, `OBJ_OP4`, `OBJ_ALTAR`, `OBJ_USE`, `OBJ_EX`, `NPC_TALK`, `NPC_OP2`, `NPC_OP3`, `NPC_A7`, `NPC_ATTACK`, `TAKE`, `TAKE_IDX`, `BOX_TRAP` |
| `DX.Vars` | `get`, `state`, `stateInOrder`, `isSet`, `isSetInOrder` + `DX.Vars.ID` named varbits |
| `DX.Objects` | `find`, `findStr`, `first`, `firstByName`, `present`, `firstNear`, `interact`, `interactNear`, `direct` |
| `DX.NPC` | `find`, `findStr`, `first`, `present`, `count`, `firstByName`, `interact`, `interactName`, `talk`, `attack`, `interactInArea`, `direct` |
| `DX.Ground` | `find`, `first`, `present`, `take`, `takeDirect`, `loot` |
| `DX.Walk` | `to`, `click`, `navigate`, `canReach`, `toLocation`, `distTo`, `isMoving`, `waitArrived`, `waitSettled`, `toAndWait` |
| `DX.Dialog` | `isOpen`, `continue`, `space`, `key`, `option`, `optionIndex`, `waitOpen`, `waitAndContinue`, `waitAndKey`, `said`, `readNpc`, `readPlayer` |
| `DX.Session` | `DX.Session.new(skills)` → `elapsed`, `fmtElapsed`, `xpGained`, `xpTotal`, `xpHr`, `etaLevel`, `counter`, `bump`, `count`, `rate` |
| `DX.GUI` | House purple theme + widgets: `colors`, `buttons` (presets), `sectionHeader`, `bigButton`, `statRow`, `progressBar`, `checkbox`, `sliderInt`, `tooltip` |
| `DX.Config` | Per-character JSON settings: `path`, `save`, `load`, `loadInto` |
| `DX.Scan` | Short-TTL memoized entity scan cache: `flush`, `get(key,fn)`, `key(tag,ids,dist,types)`, `TTL`, `MAX_ENTRIES`. All `DX.*.find` calls memoize automatically; flushed each `DX.run` iteration and invalidated when `DX.*` interact wrappers dispatch an action. |
| `DX.Events` | Push-style events over reliable deltas: `on(name,fn)`, `off(id)`, `pump()`, `watchSkill(skill)`, `watchVar(id,...)`. Events: `xp` {skill,delta,total}, `item` {id,name,delta,amount}, `pos` {x,y,z,moved}, `var` {id,prev,state}, `chat` {text,raw}. Pumped by `DX.run`. Chat uses the client's destructive shared chat drain — subscribe only when no other consumer needs that buffer. |
| `DX.Maze` | Room-grid router with learned edges (extracted from FlashPowderFactory): `new{cols,rows,tileW,tileH,origin}`, `roomAt`, `centre`, `markSeen`, `edgeSeen`, `blockEdge`/`edgeBlocked`, `blockRoom`/`roomBlocked`/`clearRooms`/`clearBlocked`, `setSeen`, `dists`, `path`, `rankCmp` |
| `DX.PlayerManager` | One-instance survival/buff manager (see section below) |
| `DX.Bank` | Bank Toolbox (see section below) |
| `DX.Herblore` | Potion recipe DB + `GetCraftingPlan(targetId)` |
| `DX.Quest` / `DX.Spectre` / `DX.Slib` | Vendored Spectre011 libraries (see Credits) |

## Cookbook

### Movement — `DX.Walk` + `DX.Lodestone`

```lua
DX.Walk.to(tile)                          -- short hop, local mover
DX.Walk.click(tile)                       -- minimap click
DX.Walk.navigate(tile)                    -- long-range StarPath pathing
DX.Walk.canReach(tile, true, 2)           -- StarPath reachability, tolerance 2
DX.Walk.waitArrived(tile, 1, 10)          -- block until within 1 tile (10s cap)
DX.Walk.waitSettled()                     -- wait for position stability
-- DX.Walk.waitSettled(10, 3, true) also waits for animations
DX.Walk.toAndWait(tile, 1)                -- walk + waitArrived in one call

DX.Lodestone.teleport(DX.Lodestone.FALADOR)   -- all lodestones prebuilt:
DX.Lodestone.isAt(DX.Lodestone.FALADOR)       -- FALADOR, LUMBRIDGE, WENDLEWICK, UM, ...
```

`navigate` delegates to StarPath: local goals use the live A* planner and far goals use the precomputed navpath web. `waitArrived`/`waitSettled` are the fix for "click sent while still walking gets eaten" — always wait for arrival before the next interaction. `DX.Walk.isMoving()` is only the client's raw movement flag and can stay latched; prefer `waitSettled` or position deltas for decisions.

### Objects, NPCs, ground items

```lua
local rock = DX.Objects.first({ 113028 }, 15)          -- nearest AllObject or nil
DX.Objects.interact({ 113028 }, { op = DX.Act.OBJ_OP1 })
DX.Objects.interactNear({ 101910 }, tile, 3)           -- object near a tile, not near you
DX.Objects.direct(rock, DX.Act.OBJ_EX)                 -- act on an object you already have

DX.NPC.firstByName({ "Banker" }, 20)
DX.NPC.talk({ 2724 }, { maxdist = 15 })
DX.NPC.attack({ 29355 }, { op = DX.Act.NPC_ATTACK })

DX.Ground.loot({                                       -- area loot (opens loot window itself
    ids = LOOT, maxdist = 15, radius = 15,             --  if useKeybindToOpen is set)
    options = { useKeybindToOpen = true, keybindVK = 0xDC,
                lootAllWhenFull = true, allowStackablesAlreadyHeld = true }
})
DX.Ground.takeDirect(item, DX.Act.TAKE)                -- direct Take on a found item
```

Ground items report an empty `Action` string — `DX.Ground.*` uses the non-action-filtered scan for this reason; don't swap in `GetAllObjArrayInteract`-style scans for ground items.

### Inventory, equipment, perks, and familiars

```lua
-- Named inventory options are resolved from the client item cache.
DX.Inventory.action(54913, "Fill")          -- Elder wood box -> Fill
DX.Inventory.action("Shark", "Eat")
DX.Inventory.useOn(vialId, herbId)          -- Use one inventory item on another
local free = DX.Inventory.freeSpaces()
local logs = DX.Inventory.count("Elder logs")

-- Worn options use the same named-action idea for equipped items.
DX.Equipment.action(54891, "Activate")      -- augmented imcando hatchet, for example
DX.Equipment.unequip("Luck of the Dwarves")
local mainhandId = DX.Equipment.id("mainhand")
local pocket = DX.Equipment.get("pocket")

-- Read invention perks without hand-scanning containers/interfaces.
if DX.Perks.isEquipped("Honed") then
    -- perk is on any equipped augmented item
end
for _, item in ipairs(DX.Perks.findItems("Mobile")) do
    print(item.itemName, item.itemLevel)
end

-- Familiar state and beast-of-burden storage.
if DX.Summoning.hasBOB() and DX.Summoning.storageFree() > 0 then
    DX.Summoning.openStorage()
    DX.Summoning.giveAll()
end
print(DX.Summoning.familiarName(), DX.Summoning.familiarSecondsLeft())
```

`DX.Inventory.action` and `DX.Equipment.action` return `false` when the item or named option is unavailable. Inventory actions accept the option text (`"Fill"`, `"Eat"`, `"Drop"`, ...) and, where the client supports it, a numeric option id as a string fallback. These wrappers are dot-call (`DX.Inventory.action(...)`), even though the underlying client classes use colon methods.

### Combat — `DX.Ability`, `DX.Prayer`, `DX.Consumables`, `DX.Necro`

```lua
DX.Ability.use("Soul Sap")          -- by action-bar name, or id via DX.Data.AbilityIds
DX.Ability.isReady("Death Skulls")  -- action-bar enabled + cooldown_timer == 0
DX.Ability.surge()                  -- fires ready Surge in current facing; not aimed at a tile
DX.Ability.dive(tile)

DX.Prayer.activate(26033, 26033)    -- (abilityId, buffId): toggles only if buff missing
DX.Prayer.flick(26033, 26033)       -- toggle-on-if-inactive (abilityId, buffId)
DX.Prayer.restore(30)               -- elven shard / super restore below 30% points

DX.Consumables.eat(DX.Data.Food, 50)
DX.Consumables.drinkOverload()      -- tracks its own timer
DX.Consumables.drink(DX.Data.Potions.SuperAntiFire, DX.Data.BuffIds.Antifire)

DX.Necro.necrosisStacks()           -- buff-bar stack read
DX.Necro.inLivingDeath()
DX.Necro.bestAbility()              -- executes the first ready ability in priority order
```

For "keep player alive" boilerplate, use `DX.PlayerManager` (config: health/prayer thresholds, food/potion auto-detection, excalibur + elven shard, buff management, panic Wars teleport) — see the section further down.

### Banking — `DX.Bank` (Bank Toolbox)

```lua
if not BANK:IsOpen() then BANK:Open() end        -- nearest banker/booth/chest
BANK:DepositInventory()
BANK:DepositEquipment()
BANK:Withdraw(4151)          -- qty from SetQuantity / Withdraw1/5/10/X/All
BANK:WithdrawAll(995)
BANK:Deposit(2347)
BANK:Equip(4151)
BANK:LoadLastPreset()        -- fastest resupply: deposit bag + withdraw preset
BANK:Close()
```

Also: contents (`Contains`, `GetItemAmount`, `GetFreeSpaces`), tabs/quantities, presets (`SavePreset`, `LoadPreset`, `PresetSettings*`), deposit box, collection box, PIN entry, and skilling boxes (`WoodBoxDepositLogs`, `OreBoxDepositOres`, `SoilBoxDepositSoil`). In the current client the collection-box methods are available both with correct `CollectionBox*` spelling and the upstream-compatible `ColletionBox*` typo aliases.

### Dialogs — `DX.Dialog`

```lua
if DX.Dialog.isOpen() then
    DX.Dialog.continue()              -- or .space(), .key(n), .option("Yes")
end
DX.Dialog.waitAndContinue(5)          -- open + continue, 5s cap
DX.Dialog.optionIndex("Craft")
```

### Session stats — `DX.Session`

```lua
local s = DX.Session.new({ "THIEVING", "AGILITY" })
s:bump("picks")                        -- your own counters
print(s:xpHr("THIEVING"), s:etaLevel("THIEVING", 99), s:rate("picks"), s:fmtElapsed())
```

### Reliable progress detection — `DX.State`

`Player.Animation`/`CheckAnim` return idle while you're actively channeling some actions. Track XP deltas / inventory deltas / object presence instead:

```lua
local t = DX.State.newTracker({ xpSkills = { "DIVINATION" } })
-- per loop:
local _, changed = t:sample()
if t:isChanneling() then
    -- recent XP or inventory progress while the player is not moving
end
if t:idleSec() > 10 then
    -- nothing observable changed in 10s -> stalled
end
DX.State.itemCount({ 29313 })
DX.State.objectsPresent({ 122504 }, 20, { 0 })
```

### Waits — `DX.Wait`

```lua
DX.Wait.sleep(1200, 200, 400)          -- 1.2s + 200-400ms jitter
DX.Wait.ticks(2)                       -- game ticks
DX.Wait.forCondition(function()        -- poll until true / timeout
    return DX.Objects.present({ 101909 }, 10, { 12 })
end, 10, "threshold appeared")
DX.Wait.forCoords(tile, 1, 8)
```

Condition, tick, animation, and coordinate waits bail early when the script is stopped or the player logs out. Plain `DX.Wait.sleep`/`randomSleep` delegate one wait to the client's `RandomSleep2`; use `forCondition` when you need a responsive abort condition.

### GUI + saved settings — `DX.GUI`, `DX.Config`

```lua
-- inside your ImGui render callback (never do game actions here — set flags
-- and consume them in the main loop)
if DX.GUI.bigButton("Pause", "pause") then paused = true end   -- presets: pause/resume/stop
DX.GUI.sectionHeader("Stats")
DX.GUI.statRow("XP/hr", session:xpHr("MINING"))
DX.GUI.progressBar(frac, "Level " .. lvl)
DX.GUI.checkbox(S, "enabled", "Enabled")          -- writes S.enabled
DX.GUI.sliderInt(S, "radius", "Radius", 1, 20)
DX.GUI.tooltip("explains a control")

-- per-character JSON settings: <tag>-<player>.config.json next to the script
DX.Config.save("myscript", S)
DX.Config.loadInto("myscript", S)                 -- merges saved keys into S
```

`DX.GUI.colors` holds the shared purple palette so UIs look consistent.

## `DX.run` options

```lua
DX.run(stepFn, {
    stateChecks        = true,     -- break on logout/lobby   (default true)
    randomEvents       = true,     -- auto-dismiss events     (default true)
    consoleFile        = "x.txt",  -- periodic console dump
    consoleIntervalSec = 60,
    onErrorSleepMs     = 1000,     -- backoff after a step() error
    loopSleepMs        = 50,       -- success-path loop throttle (default 50)
    onExit             = function() end,
})
```

## Compatibility shims

Old library names still work when the root-level shim files are installed — each returns the matching DX table:

| `require` | resolves to |
|---|---|
| `require("utils")` | DX-backed `UTILS` instance (full old API mapped) |
| `require("lodestones")` | `DX.Lodestone` (+ `Teleport`/`IsAtLocation` aliases) |
| `require("bank")` | `DX.Bank` |
| `require("devexitylib.bank")` | `DX.Bank` (namespace form) |
| `require("slib")` | `DX.Slib` |
| `require("potionrecipes")` | `DX.Herblore` |
| `require("quest")` | `DX.Quest` |
| `require("spectre")` | `DX.Spectre` |

## PlayerManager quick start

```lua
local pm = DX.PlayerManager.new({
    health  = { normal = { type = "percent", value = 50 }, critical = { type = "percent", value = 20 } },
    prayer  = { normal = { type = "percent", value = 30 } },
    locations = {
        { name = "Arena", coords = { x = 3000, y = 3500, range = 20, z = 0 } },
        -- detector form: { name = "Custom", detector = function() return false end }
    },
    panicTeleport = true,
    debug = false,
})
-- per loop:
pm:update()
pm:manageHealth()
pm:managePrayer()
pm:manageBuffs({
    {
        buffName = "Antifire",
        buffId = DX.Data.BuffIds.Antifire,
        refreshAt = 30,
        canApply = function() return needsAntifire end, -- gate only; does not drink
        execute = function()
            return DX.Consumables.drink(DX.Data.Potions.SuperAntiFire, DX.Data.BuffIds.Antifire)
        end,
    },
})
```

Location entries need a `name` plus either `coords = { x, y, range, z? }` or a `detector` function. In buff defs, `execute` performs the action and `canApply` only gates whether it may run. See the `DX.PlayerManager` section in `devexitylib.lua` for the full config shape (statuses, locations, buff defs with `toggle`/`refreshAt`/`untoggleBelow`).

## Gotchas (learned the hard way)

- **Loot window**: `DoAction_Loot_w` takes items *only while the window is open* — nothing opens it for you. `DX.Ground.loot` uses the `_p` area-loot path; it can press `keybindVK` when `useKeybindToOpen` is set and handles listed items/reachable ground candidates. Use `DX.Ground.take`/`takeDirect` for explicit pickup.
- **Full bags**: `LootOptions.lootAllWhenFull = false` by default — set it true (and `allowStackablesAlreadyHeld`) if your script banks rarely.
- **Don't act inside ImGui render callbacks** — set flags, consume in `DX.run`. Check `api.lua` before using widgets beyond the proven `DX.GUI` set (`Begin`/`End`, `Text*`/`Button`, `Checkbox`, `SliderInt`, `SameLine`, `Separator`/`SeparatorText`, `ProgressBar`, style push/pop, hover/tooltip); keep every `Begin`/`Push*` paired with its matching `End`/`Pop*`.
- **`GetAllObjArrayInteract` filters to entities with a non-empty `Action`** — fine for objects/NPCs, silently empty for ground items (use `DX.Ground.*`).
- **`API.PlayerRegion().z` is a region id, not a plane** — use `API.PlayerCoord().z` for floor level.
- **Skill names are canonical uppercase strings** in this client (`"MINING"`, `"THIEVING"`, `"DIVINATION"`). Mixed-case names may not resolve in `GetSkillXP`-backed trackers.
- **`DX.Events` chat events drain a shared destructive buffer** (`GatherEvents_chat_check`). Do not enable a chat listener in a script that also depends on another chat consumer.

## Credits

Vendored components — original authors, repos and versions:

| Section | Source | Upstream version |
|---|---|---|
| `DX.Bank` | [Spectre011](https://github.com/spectre011-code) — Bank Toolbox ([Public-ME-Scripts](https://github.com/spectre011-code/Public-ME-Scripts), MIT license, Discord `not_spectre011`) | v1.2.0 + our fixes |
| `DX.Quest` | Spectre011 — quest.lua (same repo) | v1.1.0 |
| `DX.Spectre` | Spectre011 — spectre.lua (same repo) | v1.0 |
| `DX.Slib` | Spectre011 — slib.lua (same repo) | v1.0.17 |
| `DX.PlayerManager` | [Sonson](https://github.com/sonsonmagro) — [Sonsons-Player-Manager](https://github.com/sonsonmagro/Sonsons-Player-Manager) | v1.2.4 |
| `tools/` | Spectre011 — dev utilities (same repo); Interface Exporter based on [Ernie](https://github.com/Ernestohh/)'s work | Bank Evaluator v1.2.0, Interface Exporter v2.1.0 + scan-compat shim, VB Scanner v1.1.0 + wall-clock timing fix |

All other `DX.*` modules are original Devexity work. Vendored sections stay as close to upstream as practical; section headers record provenance and major local fixes, while release-level hardening is summarized in the changelog below.

Original Devexity code and the MIT-licensed Spectre011 components are distributed under the repository's [MIT License](../../LICENSE). Sonson's Player Manager upstream repository does not currently declare a license; that vendored component remains subject to its author's terms.

## Tools

Standalone developer utilities vendored under `tools/` — not part of the `DX` namespace, run them as scripts:

- **`tools/bank_evaluator.lua`** — scans the open bank and exports a CSV of every item (id, name, stack, unit value, total) to `Lua_Scripts\Exports\BankEvaluator\`. Prices come from the weirdgloop wiki API when the `Http` global is available, else the client's GE cache. Run with the bank open.
- **`tools/interface_exporter.lua`** — recursively scans game interfaces and dumps them to CSV under `Lua_Scripts\Exports\interfaces\`. Configure the `Config` table at the top of the file (start id, output path/name, scan delay) before running.
- **`tools/vb_scanner.lua`** — live ImGui varbit/varp/varc scanner with filtering and change detection. Run it, let the initial scan finish, then filter/diff in the window.

## Version

`DX.VERSION` — currently `1.5.2`.

### 1.5.2 — guarded hot paths and inventory memoization

- **Crash hardening across maintained wrappers**: entity interacts, ground-item/loot actions, walking/pathing, dialog keys/options, player target/area reads, abilities/prayer actions, consumables, interface actions, War's Retreat preparation, lodestone travel, and `DX.run` now return documented neutral values when a native client call fails transiently. `DX.run` also tolerates up to three consecutive `Read_LoopyLoop` read failures before exiting.
- **Reduced per-tick native-call pressure**: `DX.Inventory` presence/count/item reads share the per-tick `DX.Scan` window with the `DX.State` inventory snapshot and `freeSpaces`; inventory mutators flush the cache after dispatching. `DX.Game.handleRandomEvents` is throttled centrally instead of running on every wait poll.
- **`DX.Wait.forCondition` no longer double-evaluates hot conditions**, uses `DX.Game.handleRandomEvents` for guarded random-event scans, and keeps transient condition errors non-fatal.
- Vendored `DX.Bank`, `DX.Quest`, `DX.Spectre`, `DX.Slib`, and tool scripts were intentionally left unchanged.

### 1.5.1 — legacy API compatibility shims

- **Added legacy client-API compatibility shims** for names removed by newer `api.lua` builds: `API.InvItemcount_1`, `API.InvItemcount_2`, `API.CheckInvStuff3`, `API.Invfreecount_`, `API.InvStackSize`, `API.Math_DistanceW`, and `API.DoAction_Surge_Tile`. They are guarded fallbacks over the maintained `Inventory` class and `DoAction_Surge_Tile2`; new scripts should prefer `DX.Inventory`, `DX.Walk`, and `DX.Ability` directly.

### 1.5.0 — maintained inventory, equipment, perk, and familiar wrappers

- **Added `DX.Inventory`**: guarded wrappers around the maintained client `Inventory` class, including inventory state/counts, normalized item arrays, `useOn`, `hasFood`, raw actions, and named cache-resolved actions such as `DX.Inventory.action(54913, "Fill")`.
- **Added `DX.Equipment`**: guarded wrappers around the maintained client `Equipment` class, including normalized equipped-item arrays, common slot-name lookups (`"mainhand"`, `"pocket"`, ...), item ids/xp, unequip, raw actions, and named worn-item actions such as `DX.Equipment.action(item, "Activate")`.
- **Added `DX.Perks`**: read-only invention helper for augmented items and perks, including equipped/inventory perk checks, item perk lists, item xp/level reads, perk-id lookup, and finding items containing a perk.
- **Expanded `DX.Summoning`**: guarded wrappers for the maintained `Familiars` client class, covering familiar state, time/health/points, beast-of-burden storage reads, and explicit storage/special-attack actions.

### 1.4.2 — timing, scan-cache, and hardening pass

- **Wall-clock waits**: scan-cache TTLs, state trackers, `forCondition` deadlines, movement settling, and vendored `Sleep` helpers now use `API.SystemTime()`-backed wall-clock time (falling back to `os.clock`) instead of measuring CPU time; whole-second session/cooldown timestamps still use `os.time`. `QUEST:Sleep`, `SpectreUtils.Sleep`, and `Slib:Sleep` no longer busy-spin the Lua VM.
- **Compatibility reload safety**: the `VB_FindPSettinOrder` VP→VC fallback is idempotent, so clearing `package.loaded` and re-requiring devexitylib cannot recursively wrap itself.
- **`DX.Util.userdataToTable` infers vector indexing from endpoints first**, fixing loss of element 0 on zero-based `sol::vector` bindings.
- **`DX.Scan` is bounded (`MAX_ENTRIES=256`)** and `firstNear` cache keys include the z-plane; `DX.Events` now reads inventory once per pump instead of twice.
- **`DX.Wait.forCondition` evaluates hot conditions once per poll**, pcals them, and uses wall-clock deadlines; random-event scans in `DX.run` are throttled to 1 Hz. `DX.Walk.waitSettled` uses position deltas instead of the latched movement flag.
- **Crash hardening** across interface state and lagged interface scans, prayer/spellbook varbits, ability-bar structs, chronicle attraction, Necro debuffs, bank PIN/space scans, deposit/collection/preset slots, instance options, GWD kill-count memory reads, player coordinate/stat reads, and equipment/inventory reads.
- **Correctness fixes**: food fallback uses `GetAB_ids`; Elven shard uses the documented inventory-action arguments; chronicle scan passes the leaf quad to `ScanForInterfaceTest2Get2`; the legacy scan shim also accepts direct `InterfaceComp5` userdata; bank PIN digits are no longer printed.
- **`DX.Bank` native-overlapping methods prefer the maintained client `Bank` class**; inventory/equipment reads use the maintained classes too, with vendored container/interface implementations retained as fallbacks. State-tracker `:isChanneling()` now keys on real inventory/XP progress and position-delta movement rather than first-sample or latched animation state.
- `DX.Config` locates the first non-library caller by walking the Lua stack instead of relying on a fragile fixed stack level.
- `tools/vb_scanner.lua` uses the same wall-clock timing fix for scan timing and deferred GUI actions.

### 1.4.1 — client API compat + area-loot path

- **Compat shims for the regenerated api.lua (2026-12-02)**: `ScanForInterfaceTest2Get` → resolves the chain's leaf quad via `ScanForInterfaceTest2Get2`; `DoAction_WalkerW` → `DoAction_Walker` with WPOINT→FFPOINT conversion; `CheckInvStuff0` → `Inventory:Contains`; `ChatGetMessages` → safe `{}` stub (no destructive chat drain). Vendored sections untouched.
- **`DX.Interface.lootAll(opts)`** prefers the new unified `DoAction_Loot_p` (loot window + reachable ground items, `LootOptions` support) and falls back to the legacy `LootWindow_GetData` + `LootAll_Button` path.
- `DX.Ground.loot`/`lootAll` docstrings updated to the real `LootOptions` fields (incl. `allowStackablesAlreadyHeld`, `sleepOffset`).
- `interface_exporter.lua` carries the same interface-scan shim (standalone tool, requires only `api`).
- `DX.VERSION` now matches the header (was stuck at 1.3.1 through 1.4.0).

### 1.3.1 — forward-reference fix

- **`DX.Game.handleRandomEvents` no longer crashes** — `stateToTable` was declared as a `local function` in the DX.State section *after* the DX.Game section that uses it, so the call bound to a nil global. The local is now forward-declared above `DX.Game`.
- **`DX.Wait.forCondition` throttles `API.DoRandomEvents()`** to once per second (was firing on every 50ms poll iteration while waiting).

### 1.3.0 — reliability audit

- **`DX.Prayer.flick` signature is now `(abilityId, buffId)`** — the old single-arg `flick(abilityId)` was dead code shadowed by a duplicate definition. `activate`/`deactivate`/`flick` all return booleans now.
- **`DX.Ground.find`/`first`/`present` and `DX.State.objectsPresent` switched to `GetAllObjArray1`** — the interact-filtered scan drops ground items silently (empty `Action`).
- **`DX.Util.userdataToTable` handles 0- and 1-indexed `sol::vector`** and passes plain tables through; `DX.Game.handleRandomEvents`/`DX.Interface.lootAll` converted + nil-guarded on the same vector shapes.
- **`DX.Game.stateChecks` resets its not-logged-in counter on success** (was cumulative — six transient checks over a whole session used to kill the script).
- **`DX.Walk.waitArrived` and lodestone arrival checks compare the z-plane** (Prifddinas/Ashdale/Um no longer false-positive "arrived" on the wrong floor).
- **`DX.Wait.sleep` delegates to `RandomSleep2`** (was an `os.clock` re-sleep loop); **`DX.run` throttles the success path** (`opts.loopSleepMs`, default 50ms) so fast step functions don't busy-spin.
- **`DX.Herblore` OVERLOAD_3 recipe: torstol moved to `ingredients[1]`** — the mix is `UseItemOnItem(first, second)` and only torstol-on-extreme opens the overload make-x.
