Every screen the plugin shows is described by a YAML file in `plugins/FAuction/gui/`. All of them share the same structure: a `gui:` section (size, title, description...) and a `block:` section mapping inventory slot numbers to a widget (a "utility").

# Files

| File                     | Screen                                   | Content slot keyword |
| ------------------------- | ----------------------------------------- | -------------------- |
| `gui/auction.yml`         | Main auction browser (`/ah list`)        | `auction`             |
| `gui/auctionConfirm.yml`  | Purchase confirmation dialog             | `auction`             |
| `gui/expire.yml`          | Expired items collection (`/ah expire`)  | `expire`              |
| `gui/historic.yml`        | Transaction history viewer               | `historic`            |
| `gui/playerView.yml`      | Player's own active listings             | `auction`             |
| `gui/menus/<id>.yml`      | Custom menu (opened via `defaultGui: MENU:<id>` or a `menu` block) | *(none — static menu)* |

# gui: section

```yaml
gui:
  size: 54                 # Inventory size: 9 to 54, multiple of 9
  type: CHEST               # Inventory type
  name: "Auction House {Page}/{TotalPage}"  # Inventory title
  title: "&eItem : &6{ItemName}"            # Title applied to each content item
  replaceTitle: false       # If false, keep the item's own display name instead of overriding it
  hideFlag: false           # Hide item attribute tooltips (enchants, attribute modifiers, etc.)
  description:
    - "&5Sold by : &6{OwnerName}"
    - "&5Price : &6{Price}"
    - "&5Expires on : &6{ExpireTime}"
    - "&5Remaining time : &6{RemainingTime}"
    - "&5Lore :"
    - "{lore}"
```

`auctionConfirm.yml` additionally has `title-true` / `title-false` (top-level GUI title depending on hover state, not commonly used) and an `auction:` sub-section — the title/description applied to the previewed item in slot `auction` — instead of the top-level `title`/`description`.

# block: section

Each key is the slot index (`'0'` to `size - 1`). Every block has an `utility` and, depending on the utility, some of: `material`, `title`, `description`, `texture`, `customModelData`, `category`, `value`, `id`, `replacement`.

```yaml
'0':
  utility: barrier
  material: GRAY_STAINED_GLASS_PANE
  title: "-"
  description: {}
```

## Available utility values

| utility        | Purpose |
| ---------------- | ------- |
| `barrier`        | Decorative/static item, no click effect. |
| `auction` / `expire` / `historic` | Content slot — filled with a listing, expired item or history entry. The keyword must match the file's content slot keyword (see the table above). |
| `auctionGui`     | Navigate to the main auction browser. |
| `expireGui`      | Navigate to the expired-items GUI. |
| `historicGui`    | Navigate to the history GUI. |
| `player`         | Navigate to the player's own listings (`playerView.yml`). |
| `menu`           | Navigate to a custom menu; requires `id` (the custom menu's `id` field). |
| `previous`       | Go to the previous page. |
| `next`           | Go to the next page. |
| `category`       | Cycle through the categories defined in `categories.yml`. |
| `sorting`        | Cycle through the sort options defined in `sort.yml`. |
| `confirm`        | Only in `auctionConfirm.yml`. Requires `value: true` (confirm the purchase) or `value: false` (cancel). |
| `command`        | Runs the console command in `value` when clicked (no placeholder substitution). |
| `close`          | Closes the inventory. |

## Common fields

- **material**: any Bukkit `Material` name — the item's icon.
- **title**: item display name. Supports color codes (`&`) and placeholders.
- **description**: item lore, as a list of strings. Supports color codes and placeholders.
- **texture**: base64 Mojang skin texture, used to give a `PLAYER_HEAD` a custom skin (Paper only).
- **customModelData**: sets a custom model data value on the item, for resource-pack icons.
- **category**: (only on `auctionGui`, `expireGui`, `historicGui`, `player` blocks) id of a category from `categories.yml` — clicking the block opens the destination GUI pre-filtered to that category instead of the default view.
- **id**: (only on `menu` blocks) the target custom menu's `id`.
- **replacement**: (only on `previous` / `next` blocks) the item shown instead when there is no previous/next page — its own `material`, `title`, `description`, `texture`, `customModelData`.
- **value**: purchase confirmation flag on `confirm` blocks (`true`/`false`), or the console command string on `command` blocks.

# Placeholders available in title/description

| Placeholder              | Value |
| -------------------------- | ----- |
| `{ItemName}`               | Item display name |
| `{OwnerName}`              | Seller's player name |
| `{Price}`                  | Listing price |
| `{ExpireTime}`             | Expiration date (formatted with `dateFormat`) |
| `{RemainingTime}`          | Time remaining until expiry (formatted with `remainingDateFormat`) |
| `{BuyerName}`              | Buyer's player name (history only) |
| `{BuyDate}`                | Purchase date (history only) |
| `{Page}` / `{TotalPage}`   | Current and total page numbers |
| `{TotalSale}`              | Total number of active listings |
| `{previousCategories}` / `{nextCategories}` / `{currentCategory}` | Category cycling helpers, used on the `category` block |
| `{sortDisplayName}`        | Currently selected sort option's display name |
| `{lore}`                   | The item's own original lore |

# Menu specification (`gui/menus/*.yml`)

Custom menus are static (no `auction`/`expire`/`historic` content slots, no pagination) and are only reachable via `defaultGui: MENU:<id>` or a `menu` block elsewhere.

```yaml
id: "main"
gui:
  size: 27
  type: CHEST
  name: "Main menu"
block:
  # ... barrier / auctionGui / expireGui / historicGui / menu / close blocks
```

`id` is required — it's what `defaultGui: MENU:<id>` and `menu` blocks reference. You can add as many menu files under `gui/menus/` as you like, each with a unique `id`.
