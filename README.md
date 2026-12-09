# DonutSMP AutoMod (Fabric, Minecraft 26.3)

Client-side Fabric mod for DonutSMP: an **AutoSell** that actually confirms listings, and an **Auction Sniper** that buys the best matching BIN listing and confirms it.

Requires Minecraft **26.3**, Fabric Loader 0.19.2 or newer, and **Java 25**.

> Automation can be restricted by the server. Use it within DonutSMP's rules.

## AutoSell

DonutSMP selling is `/ah sell <price>` **plus a confirm GUI**. The old version sent the command and stopped, so nothing was ever listed. This one:

- Sends `/ah sell {price}` for the item in your main hand (default `$10,000`)
- Waits for the confirm window and clicks **Yes / Confirm** (lime glass, concrete, wool, emerald)
- Gives up cleanly if the confirm GUI never opens, instead of hanging
- Reads chat and skips a stack the server rejects (listing cap, invalid price, empty hand)
- **Inventory sweep**: swaps each matching stack into your hand, lists it, confirms, and restores your hotbar slot
- Whitelist / blacklist so it never lists a totem, elytra, or shulker by accident
- Caps per sweep and per session
- Still pauses while a GUI is open, and can require sneaking or a full inventory

`V` lists immediately even when the timer is off.

## Auction Sniper

Buying on DonutSMP is also two clicks: the listing, then confirm. The sniper now treats that as one purchase.

- **Rules**, one per line: `keyword | maxPrice | minPrice | enchant | material`
  - `skeleton spawner | 200k`
  - `elytra | 8m | 500k | unbreaking | elytra`
  - `netherite sword | 2m | 0 | sharpness 5`
  - Prices accept `k`, `m`, `b`, `t`
- A rule match always beats a generic keyword match
- Buys the **cheapest per item** by default (`unit`), or the cheapest listing total (`price`)
- Optional max unit price, so a 64-stack priced per item cannot sneak past a total-price cap
- Price parser prefers a labeled `Price:` line and ignores `per item` lines
- Does not count a buy until confirm is clicked, and rolls the count back when chat says the item was already sold or you cannot afford it
- Skips a listing it already clicked for 45 seconds, so a failed buy is not clicked in a loop
- Walks a few pages, then hits **Refresh** so it returns to page 1 where new BIN listings appear
- Can open `/ah <first rule keyword>` itself when "only snipe while the AH is open" is turned off
- Safe mode still notifies and never clicks

## HUD

Shows the live state of both features: queued listings, buys against the session cap, money spent (compact `$1.5m`), misses, and the last match.

## Keybinds

| Key | Action |
| --- | --- |
| `G` | Toggle AutoSell |
| `H` | Toggle Auction Sniper |
| `O` | Open config |
| `V` | Sell now |

Change them in Minecraft Controls.

## Recommended setup

1. Open the AH yourself, sort by lowest price or newest, and leave the GUI open.
2. Put real prices in **Snipe Rules**. The defaults (`skeleton spawner | 200k`, `mending | 50k`) are examples, not a price guide.
3. Set **Max spent per session** to money you can afford to lose while testing.
4. Turn **Safe mode** on for one scan and check chat before letting it click.
5. Keep **Click delay** at 2 ticks or higher. Dropping it to 1 is faster and easier for the server to notice.
6. For selling, blacklist anything you care about, then use `V` once and watch the confirm click before enabling the timer.

## Config

`config/donutsmp-automod.json`, or Mod Menu → DonutSMP AutoMod.

Existing configs keep working. New fields fill in with defaults the first time the file is saved.

## Build

Requires JDK 25.

```
.\gradlew build
```

The jar is written to `build/libs/`. Install it with Fabric Loader, Fabric API, and Cloth Config 26.3. Mod Menu is optional.

## Modrinth

The project page copy is in `MODRINTH.md`. Upload `build/libs/donutsmp-automod-<version>.jar` as a Fabric release for Minecraft 26.3, mark it client-side, require Fabric API and Cloth Config, and set the license to MIT. Do not upload the `-sources` jar.

## Limits

- Button detection is by item name and color, because DonutSMP can rename its GUI. If a button is not named Confirm / Yes / Buy / Next Page, the sniper says so in chat instead of clicking a random slot.
- Seller names in lore are used to avoid re-clicking the same listing. Two identical stacks from the same seller at the same price share one signature on purpose.
- The mod is client-side only.

## Disclaimer

Provided as-is. You are responsible for how you use it.

