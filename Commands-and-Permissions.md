All commands are registered under the `/ah` alias (`/hdv` also works).

## Player commands

| Command                 | Permission        | Description |
| ------------------------ | ----------------- | ----------- |
| `/ah` or `/ah list`      | `fauction.list`   | Opens the default GUI (`defaultGui` in `config.yml`). |
| `/ah sell <price>`       | `fauction.sell`   | Puts the item held in your main hand on sale for `<price>`. |
| `/ah search <material>`  | `fauction.search` | Opens the auction browser filtered to a single material (e.g. `DIAMOND_SWORD`). |
| `/ah expire`             | `fauction.expire` | Opens the list of your expired (unsold/unclaimed) items. |
| `/ah help`                | *(none)*          | Shows the command help menu. |

## Moderator commands

Cancelling another player's auction is done in-GUI (shift right-click on the listing), not through a subcommand.

| Permission             | Description |
| ----------------------- | ----------- |
| `fauction.mod.cancel`  | Allows cancelling another player's auction from the GUI. |
| `fauction.bypass.spam` | Ignores the anti-spam protection (see `securityForSpammingPacket` / `anti-spam` in [Configuration](Configuration)). |

## Admin commands

| Command                        | Permission                            | Description |
| -------------------------------- | -------------------------------------- | ----------- |
| `/ah admin reload`              | `fauction.admin.reload`               | Reloads every configuration file. |
| `/ah admin purge all`           | `fauction.admin.purge.all`            | Purges auctions, expired items **and** history. |
| `/ah admin purge auction`       | `fauction.admin.purge.auction`        | Purges active auctions only. |
| `/ah admin purge expire`        | `fauction.admin.purge.expire`         | Purges expired items only. |
| `/ah admin purge historic`      | `fauction.admin.purge.hictoric`       | Purges transaction history only. |
| `/ah admin transfertToPaper`    | `fauction.admin.transfertBddToPaper`  | Migrates stored items to Paper's item serialization format. |
| `/ah admin transfertToBukkit`   | `fauction.admin.transfertBddToPaper`  | Migrates stored items back to Bukkit's item serialization format. |
| `/ah admin migrate <version>`   | `fauction.admin.migrate`              | Runs the data migration routine for a given plugin version. |

> Both `transfertToPaper` and `transfertToBukkit` are gated by the same `fauction.admin.transfertBddToPaper` permission node — there is no separate `transfertBddToBukkit` node. These commands rewrite how items are stored in the database; only use them if you know why you need to (e.g. moving between a Paper-only and a Bukkit/Spigot-compatible fork).

## Permission tree

| Permission                          | Description                          | Default | Children |
| -------------------------------------| ------------------------------------- | ------- | -------- |
| `fauction.user`                      | Parent — grants every player permission | `op` | `fauction.list`, `fauction.sell`, `fauction.expire`, `fauction.search` |
| `fauction.list`                      | Open the auction GUI                 | `op`    | |
| `fauction.sell`                      | Sell items on the auction house      | `op`    | |
| `fauction.expire`                    | View/collect expired items           | `op`    | |
| `fauction.search`                    | Search auctions by material          | `op`    | |
| `fauction.bypass.spam`               | Ignore the anti-spam protection      | `op`    | |
| `fauction.mod.cancel`                | Cancel another player's auction      | `op`    | |
| `fauction.admin`                     | Parent — grants every admin permission | `op` | `fauction.admin.reload`, `fauction.admin.purge.all`, `fauction.admin.purge.auction`, `fauction.admin.purge.expire`, `fauction.admin.purge.hictoric`, `fauction.admin.transfertBddToPaper`, `fauction.admin.migrate` |
| `fauction.admin.reload`              | Reload the configuration             | `op`    | |
| `fauction.admin.purge.all`           | Purge every data                     | `op`    | |
| `fauction.admin.purge.auction`       | Purge active auctions                | `op`    | |
| `fauction.admin.purge.expire`        | Purge expired items                  | `op`    | |
| `fauction.admin.purge.hictoric`      | Purge transaction history            | `op`    | |
| `fauction.admin.transfertBddToPaper` | Migrate the DB serialization format  | `op`    | |
| `fauction.admin.migrate`             | Run a version migration              | `op`    | |

All permissions default to `op`; grant them explicitly through your permissions plugin (LuckPerms, etc.) for non-op players.
