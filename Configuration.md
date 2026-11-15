All files below are generated in `plugins/FAuction/` on first startup, and reloaded with `/ah admin reload`.

# config.yml

```yaml
lang: "en"

currencyUse: VAULT # VAULT, EXPERIENCE, LEVEL

defaultGui: AUCTION # The default gui open with /ah command

commands: # Names and aliases of the commands. First value = main name. A change needs a full restart
  root: ["ah", "hdv"]
  list: ["list"]
  search: ["search"]
  sell: ["sell"]
  expire: ["expire"]
  help: ["help"]
  admin: ["admin"]

feature-flipping:
  item-expiration: true
  cache-update: true
  money-format: false
  duplication-hashcode-control: false

decimalFormat: "0.00"

update-checker:
  enabled: true # Check GitHub at startup and on reload for a new release and warn the console

orderBy: "ASC" # ASC or DESC / ASC : More recent to older / DESC : Older to more recent || Deprecated for auctions, use sort.yml
dateFormat: "dd/MM/yyyy ':' HH:mm"
remainingDateFormat: "MMM ddd HHh mmm sss"

securityForSpammingPacket: true # Anti packet spamming protection. Players with fauction.bypass.spam are ignored
anti-spam: # Each action type has its own budget: "burst" actions allowed in a row, then "perSecond" actions per second
  messageCooldown: 3000 # Minimum delay in ms between two warning messages sent to the same player
  logThreshold: 25 # Number of actions blocked in a row before warning the console. 0 to disable the logs
  interact: # Click on an item in a gui
    burst: 8
    perSecond: 4
  command: # /ah, /ah search
    burst: 6
    perSecond: 2
  transaction: # Purchase confirmation, /ah sell
    burst: 4
    perSecond: 2

onBuy:
  sendCommand: # Command sent when an item is bought
    use: false
    command: ""

expiration:
  time: 3600 # In seconds, 3600 == 1 hour
  checkEvery: 72000 # In ticks, 72000 == 1 hour

currencyCheck: # Retries delivering payment owed to sellers who were offline at sale time
  time: 3600 # In seconds
  checkEvery: 72000 # In ticks

cacheUpdate: 72000 # In ticks, 72000 == 1 hour

limitations-use-meta-luckperms: false
limitations: # Number of active auctions per rank/group
  default: 5

min-price-default:
  enable: false
  value: 0
max-price-default:
  enable: false
  value: 100000000

min-price: # Min price per item. Ex: 1 Cobblestone at 0.5. Set {} to disable
  COBBLESTONE: 0.5
max-price: # Max price per item. Ex: 1 Cobblestone at 5. Set {} to disable
  COBBLESTONE: 5

item-blacklist: []

import: # /ah admin import, see the Importing Data page
  batch-size: 500 # Rows written per transaction
  progress-interval-seconds: 10 # Delay between two progress lines in the console, 0 to disable
  currency-map: # Currency of the source plugin -> VAULT, EXPERIENCE or LEVEL
    Vault: VAULT
    Experience: EXPERIENCE
    Level: LEVEL
```

## lang
Values: `en`, `fr`, `ru`, `zhcn` (or any custom `lang_<code>.yml` you add) <br/>
Default: `en` <br/>
Description: language file to use. <br/>

Language files are versioned and updated automatically, like the other configuration files — no action required. On the first start after an update, keys that are still used are moved to their new location and any text you edited is kept, missing keys are added, and a `lang_<code>.yml.bak` copy is left next to the file before it is rewritten for the first time. A custom, unshipped language (e.g. `lang_de.yml`) is never touched this way; keys you have not translated simply fall back to the English text. <br/>

## currencyUse
Values: `VAULT`, `EXPERIENCE`, `LEVEL` <br/>
Default: `VAULT` <br/>
Description: how players pay for and receive money from auctions — through a Vault-compatible economy plugin, player experience points, or experience levels. <br/>

## defaultGui
Values: `AUCTION`, `EXPIRE`, `HISTORIC`, `PLAYER`, `MENU:<id>` <br/>
Default: `AUCTION` <br/>
Description: the GUI opened by `/ah`. `MENU:<id>` opens the custom menu whose `id` field (in `gui/menus/*.yml`) matches `<id>` — e.g. `MENU:main` opens `gui/menus/main.yml`. <br/>

## commands
Values: map(command : list of names) <br/>
Default: see block above <br/>
Description: *(since 2.3.0)* the names players type for each command. Keys: `root` (the top-level command, `/ah`), `list`, `search`, `sell`, `expire`, `help` and `admin`. Keys left out keep their default names. <br/>

Example: French names, with the English ones kept as aliases:
```yaml
commands:
  root: ["hdv", "ah"]
  sell: ["vendre", "sell"]
  expire: ["expires", "expire"]
```

Rules:
- The **first** name of each list is the main one: it is shown in `/ah help` and in the error messages. The others are aliases.
- **Permissions don't change**: renaming `sell` keeps `fauction.sell`, so your LuckPerms setup keeps working.
- A name must be a single word, without any of `| < > [ ] { } : / \ $ " '`. Names are trimmed and lowercased; a name repeated in the same list counts once.
- An invalid name is ignored, with a console warning. If a list has no usable name left, that command falls back to its default names.
- If two subcommands share a name (e.g. `sell: ["list"]`), the **whole** `commands` section falls back to the defaults and the console says which ones collided.
- A mistake never stops the plugin from starting.
- **A change needs a full server restart**: Bukkit only accepts commands registered at startup. `/ah admin reload` detects the change and warns you (in the console and in game, message `commands_restart_required`) instead of applying it.
- The subcommands under `admin` (`reload`, `purge …`, `migrate`, …) cannot be renamed; only the `admin` word in front of them can.

## update-checker.enabled
Values: `true` or `false` <br/>
Default: `true` <br/>
Description: *(since 2.3.0)* at startup (after 30 seconds) and on every `/ah admin reload`, check GitHub for a newer FAuction release and log a warning in the console, with a link to the release page. <br/>
- Nothing is downloaded or installed. The check runs asynchronously (on Paper and Folia) and never slows the server down.
- A server without internet access shows no warning.
- Only official releases are announced. Development builds never check.

## feature-flipping
Values: booleans <br/>
Default: `true` for `item-expiration` and `cache-update`, `false` for the other two <br/>
Description:
- `item-expiration`: enable automatic expiration of unsold auctions.
- `cache-update`: enable the periodic background cache refresh.
- `money-format`: round the entered sell price to `decimalFormat` before validating/storing it.
- `duplication-hashcode-control`: extra hashcode-based guard against selling the same physical item twice (on top of the packet-spam protection). <br/>

## decimalFormat
Values: `DecimalFormat` pattern string <br/>
Default: `0.00` <br/>
Description: format used for displayed/normalized prices when `feature-flipping.money-format` is enabled. <br/>

## orderBy
Values: `ASC` or `DESC` <br/>
Default: `ASC` <br/>
Description: database sort order applied to auctions, expired items and history queries. **Deprecated for the auction browser** — use [`sort.yml`](#sortyml) instead, which lets players switch sort order in the GUI. Still the only setting controlling the order of the expired-items and history lists. <br/>

## dateFormat
Values: `SimpleDateFormat` pattern string <br/>
Default: `dd/MM/yyyy ':' HH:mm` <br/>
Description: format used for `{ExpireTime}` / `{BuyDate}` placeholders in GUIs. <br/>

## remainingDateFormat
Values: `SimpleDateFormat`-like pattern string <br/>
Default: `MMM ddd HHh mmm sss` <br/>
Description: format used for the `{RemainingTime}` placeholder (time left before an auction expires). <br/>

## securityForSpammingPacket
Values: `true` or `false` <br/>
Default: `true` <br/>
Description: enables the anti-packet-spam protection. Players holding `fauction.bypass.spam` are never throttled. <br/>

## anti-spam
Values: see block above <br/>
Description: token-bucket limits applied per action family:
- `messageCooldown`: minimum delay (ms) between two warning messages sent to the same player.
- `logThreshold`: number of consecutive blocked actions before a warning is logged to console (`0` disables console logging).
- `interact`: clicking an item inside a GUI.
- `command`: running `/ah` or `/ah search`.
- `transaction`: confirming a purchase or running `/ah sell`.

Each family has a `burst` (actions allowed back-to-back) and a `perSecond` (sustained rate afterwards) value. <br/>

## onBuy.sendCommand.use
Values: `true` or `false` <br/>
Default: `false` <br/>
Description: enable running a console command whenever an item is purchased. <br/>

## onBuy.sendCommand.command
Values: string <br/>
Default: `""` <br/>
Description: the console command to run on every purchase. <br/>
Placeholders: `{OwnerName}` `{Amount}` `{ItemName}` `{BuyerName}` `{ItemPrice}` <br/>
Example: `"pxe mail {OwnerName} &aVous avez vendu &3 {Amount} &ex&3{ItemName} &aà &d{BuyerName} &apour &e{ItemPrice} &6Suns &aà l'hôtel des ventes"` <br/>

## expiration.time
Values: seconds <br/>
Default: `3600` <br/>
Description: how long an auction stays listed before expiring (moving to the "expired items" inbox). Only applies while `feature-flipping.item-expiration` is `true`. <br/>

## expiration.checkEvery
Values: ticks <br/>
Default: `72000` <br/>
Description: how often the expiration sweep runs. <br/>

## currencyCheck.time / currencyCheck.checkEvery
Values: seconds / ticks <br/>
Default: `3600` / `72000` <br/>
Description: retry window and check interval for delivering money owed to a seller who was offline when their item sold. <br/>

## cacheUpdate
Values: ticks <br/>
Default: `72000` <br/>
Description: interval of the periodic auction/expire/history cache refresh (`feature-flipping.cache-update`). <br/>

## limitations-use-meta-luckperms
Values: `true` or `false` <br/>
Default: `false` <br/>
Description: when `true`, the max-auctions-per-player limit is read from a LuckPerms meta value instead of the `limitations` map below. The meta key is `maxAuctions` and must be an integer. <br/>

## limitations
Values: map(string : integer) <br/>
Default: `default: 5` <br/>
Description: maximum number of active auctions per permission group/rank, used when `limitations-use-meta-luckperms` is `false`. <br/>

## min-price-default / max-price-default
Values: `enable` (boolean), `value` (double) <br/>
Default: `enable: false` <br/>
Description: global fallback minimum/maximum price applied to any material that has no entry in `min-price` / `max-price`. <br/>

## min-price / max-price
Values: map(material : double) <br/>
Default: `COBBLESTONE: 0.5` / `COBBLESTONE: 5` <br/>
Description: per-material minimum/maximum sell price. For shulker boxes, the price of the container's contents is summed and checked against the same maps (or the default min/max) in addition to the shulker box's own entry. <br/>

## item-blacklist
Values: list of materials <br/>
Default: `[]` <br/>
Description: materials that cannot be listed on the auction house. <br/>

## import
The settings of `/ah admin import`, which brings the data of another auction house plugin into FAuction. See [Importing Data](Importing-Data).

### import.batch-size
Values: integer, 1 or more <br/>
Default: `500` <br/>
Description: number of rows written per database transaction. Each batch is written with its journal entries in one transaction: after a crash, the next run resumes after the last complete batch. The import holds one connection of the pool while a batch is written. <br/>

### import.progress-interval-seconds
Values: integer, seconds <br/>
Default: `10` <br/>
Description: delay between two progress lines in the console during an import. `0` disables them. <br/>

### import.currency-map
Values: map(source currency : `VAULT` / `EXPERIENCE` / `LEVEL`) <br/>
Default: `Vault: VAULT`, `Experience: EXPERIENCE`, `Level: LEVEL` <br/>
Description: converts the currency names of the source plugin (case insensitive) into the currencies of FAuction, for the money owed to players and for the sales of plugins with several currencies. A currency that is not listed here, or listed with an unknown target, is **refused** and reported, never converted at random. <br/>

---

# database.yml

FAuction supports **SQLite**, **MySQL**, **MariaDB** and **PostgreSQL** through HikariCP connection pooling.

## SQLite (default)
```yaml
database:
  type: SQLite
  url: "jdbc:sqlite:plugins/FAuction/database.db"
  user: "root"
  password: ""
  maximumPoolSize: 50
```

## MySQL / MariaDB / PostgreSQL
```yaml
database:
  type: MySQL # or MariaDB, PostgreSQL
  url: "jdbc:mysql://localhost:3306/fauction"
  user: "minecraft"
  password: "s3cret"
  maximumPoolSize: 10
```

`maximumPoolSize` sets the HikariCP connection pool size.

> **Importing the data of another plugin** (`/ah admin import`) requires one of these shared SQL databases: it is refused in SQLite mode, where the auctions are rewritten from memory when the server stops. See [Importing Data](Importing-Data#requirements).

---

# categories.yml

Defines the material groups used by the category filter in the auction GUI.

```yaml
categories:
  'default':
    displayName: "All"
    materials:
      - ALL
  'wood':
    displayName: "Log"
    materials:
      - OAK_LOG
      - SPRUCE_LOG
      - JUNGLE_LOG
      - ACACIA_LOG
      - DARK_OAK_LOG
  'ore':
    displayName: "Raw Ore"
    materials:
      - RAW_IRON
      - RAW_COPPER
      - RAW_GOLD
  'shulker':
    displayName: "Shulker"
    materials:
      - SHULKER_BOX
      # ... one entry per shulker box color
  'weapons':
    displayName: "Weapons"
    materials:
      - WEAPONS
  'tools':
    displayName: "Tools"
    materials:
      - TOOLS
  'armor':
    displayName: "Armor"
    materials:
      - ARMOR
  'blocks':
    displayName: "Building Blocks"
    materials:
      - BLOCKS
  'food':
    displayName: "Food & Drinks"
    materials:
      - FOOD
  'potions':
    displayName: "Potions"
    materials:
      - POTIONS
  'misc':
    displayName: "Miscellaneous"
    materials:
      - MISC
  'custom':
    displayName: "Custom Items"
    materials:
      - CUSTOM
```

Each category's `materials` list accepts a mix of:
- **Group keywords**: `ALL`, `WEAPONS`, `TOOLS`, `ARMOR`, `BLOCKS`, `FOOD`, `POTIONS`, `MISC`, `CUSTOM`, `ENCHANTED`.
- **Individual materials**: any Bukkit `Material` name, e.g. `DIAMOND_SWORD`, `OAK_LOG`.

You can freely add, remove or rename categories (the YAML key is the internal id, `displayName` is what players see).

---

# sort.yml

Defines the sort options offered in the auction GUI (the `sorting` button).

```yaml
sort:
  'DEFAULT':
    displayName: "By date (Newer to Older)"
    type: DATE_NEWER_TO_OLDER
  'DATE_OLDER_TO_NEWER':
    displayName: "By date (Older to Newer)"
    type: DATE_OLDER_TO_NEWER
  'PRICE_LOWER_TO_HIGHER':
    displayName: "By price (Lower to Higher)"
    type: PRICE_LOWER_TO_HIGHER
  'PRICE_HIGHER_TO_LOWER':
    displayName: "By price (Higher to Lower)"
    type: PRICE_HIGHER_TO_LOWER
```

`type` must be one of: `DATE_NEWER_TO_OLDER`, `DATE_OLDER_TO_NEWER`, `PRICE_LOWER_TO_HIGHER`, `PRICE_HIGHER_TO_LOWER`. The YAML key (e.g. `DEFAULT`) is the internal id used to remember which sort a player picked; `displayName` is shown in the GUI and in the `{sortDisplayName}` placeholder. You can add extra entries reusing any of the four `type` values with a different `displayName`.
