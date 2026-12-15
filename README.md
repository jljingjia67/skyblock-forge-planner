# ◆ Skyblock Forge Planner

A planner for Hypixel SkyBlock. Pick any item (Divan's armor, for example) and it works out the cheapest way to get it: buy it outright, forge or craft every part, or a mix of both. It uses live Bazaar and Auction House prices.

**▶ Use it:** https://jljingjia67.github.io/skyblock-forge-planner/

## Features
- **Cheapest-way optimizer.** Compares *Buy finished*, *Cheapest mix* and *Forge everything*, with recipes from the [NEU repo](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO).
- **Step-by-step plan.** Budget split, Bazaar buy orders, AH buys, craft/forge order with timers, and a checklist.
- **Full builds.** Gem slots (chambers and gems), enchants, reforge stones, Recombobulator, Hot/Fuming Potato Books and any extra items.
- **Your profile, no key needed.** Type your username, then enter your coins and how many of each plan material you have (with a SkyCrypt link to check). The plan only buys the rest, and if you're short on coins it suggests what to sell. Optional one-click import with a Hypixel API key.
- **Upgrades tab.** Gems, enchants, reforge, recomb and potato books for every item, edited right next to the plan.
- **📌 Pins.** Pin any item to track its price in a dock, with a hover tooltip and a price-history chart.
- Buy-order vs instant-buy pricing, forge slots, Quick Forge %, and per-part buy/craft overrides.

## Profile import
No key is needed: enter what you own by hand in My Profile. For automatic import, get a personal API key at [developer.hypixel.net](https://developer.hypixel.net/). Your key is stored only in your own browser and is sent only to `api.hypixel.net`. In SkyBlock, turn on the Inventory, Banking and Sacks API settings.

## Data sources
Hypixel API (Bazaar, Auctions, Items, Profiles) · NEU item repo (recipes) · Coflnet (item icons) · PlayerDB (username → UUID)

Everything is one static `index.html`, with no build step and no server.
