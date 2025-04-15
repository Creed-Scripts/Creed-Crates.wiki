## ⚙️ Configuration (`config.lua`)

```lua
Config.Framework = "auto" -- or "qb" / "esx"
Config.CrateDropInterval = 1800 -- automatic drop every 30 mins
Config.CrateModel = "prop_box_wood02a_pu"
Config.InteractionDistance = 2.0
Config.LootTime = 10000 -- how long to loot in ms
Config.CancelKey = 47 -- G key
Config.ZoneRadius = 100.0
Config.ClaimDelay = 30 -- seconds before crate can be looted

Config.WebhookURL = "your_discord_webhook_here"

Config.AdminGroups = { "admin", "god" }

Config.LootTiers = {
    { name = "common", chance = 70 },
    { name = "rare", chance = 25 },
    { name = "legendary", chance = 5 }
}

Config.LootPools = {
    common = {
        { item = "lockpick", type = "item", count = {1, 2} }
    },
    rare = {
        { item = "weapon_pistol", type = "weapon", count = 1 }
    },
    legendary = {
        { item = "weapon_assaultrifle", type = "weapon", count = 1 }
    }
}
