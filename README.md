# devexitylib for MemoryError

`devexitylib` is a unified Lua helper library for RuneScape 3 MemoryError scripts. It wraps the bot-provided client API in a single `DX` namespace with safer entity scans, wall-clock waits, state tracking, banking, inventory/equipment/perk/familiar helpers, walking, interfaces, sessions, GUI utilities, and compatibility shims for older scripts.

Current release: **v1.5.2**

Full module reference and examples: [Lua_Scripts/devexitylib/README.md](Lua_Scripts/devexitylib/README.md)

## Requirements

- MemoryError RS3 client Lua environment
- The bot-provided `api` module / `api.lua` supplied by the client. This repository does not include or replace the client API.

## Install

Copy the contents of this repository's `Lua_Scripts` directory into your MemoryError `Lua_Scripts` directory, preserving the folder structure. The root-level `devexitylib.lua`, `bank.lua`, `utils.lua`, `lodestones.lua`, `slib.lua`, `potionrecipes.lua`, `quest.lua`, and `spectre.lua` files are intentional compatibility shims; do not move them into subfolders.

Then load the library from a script:

```lua
local API = require("api")
local DX = require("devexitylib")

-- MemoryError's Script Manager only lists scripts containing this literal
-- loop pattern. DX.run still owns the real loop; this wrapper runs it once.
while (API.Read_LoopyLoop()) do
    DX.run(function()
        if DX.Inventory.isFull() then
            print("Inventory is full")
        end

        if DX.Perks.isEquipped("Honed") then
            print("Honed is active")
        end

        DX.Wait.ticks(1)
    end, { consoleFile = "my_script_console.txt" })
    break
end
```

## Repository layout

- `Lua_Scripts/devexitylib/devexitylib.lua` — canonical library implementation.
- `Lua_Scripts/devexitylib/bank.lua` — Bank Toolbox compatibility module.
- `Lua_Scripts/devexitylib/README.md` — full API/module documentation.
- `Lua_Scripts/devexitylib/tools/` — optional developer utilities.
- `Lua_Scripts/*.lua` — small forwarding shims that keep older `require("utils")` / `require("bank")` style scripts working.

Private/local scripts are intentionally not part of this public repository.

## Highlights

- Guarded wrappers around the maintained client `Inventory`, `Equipment`, `Perks`, and `Familiars` classes, plus transient-failure neutral returns across the maintained hot paths.
- Memoized object/NPC/ground-item scans and shared per-tick inventory reads with direct verified action dispatch.
- Position-delta and XP/inventory progress tracking that avoids stale animation/movement reads.
- Bank, lodestone, walking, interface, dialog, consumable, prayer, necromancy, and summoning helpers.
- Session statistics, events, ImGui helpers, and per-character JSON configuration.
- Compatibility access to vendored Spectre011 libraries and Sonson's Player Manager, plus guarded shims for legacy `api.lua` names.

## Credits and license

Original Devexity code is released under the [MIT License](LICENSE). Vendored components remain credited to their upstream authors in the source and in the full README. Spectre011's Public ME Scripts are MIT-licensed. Sonson's Player Manager upstream repository does not currently declare a license; that vendored component remains subject to its author's terms.
