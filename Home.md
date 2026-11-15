# Welcome to the FAuction wiki!

FAuction is a fully GUI-driven auction house plugin for Minecraft Paper servers (Java 21, Paper 1.16.5+), officially supporting [Folia](https://papermc.io/software/folia) since 2.2.0. Every interaction happens through configurable chest menus behind a single `/ah` (or `/hdv`) command. Commands run on [Cloud](https://cloud.incendo.org) 2.x.

## What's new in 2.4.0

- **Import from other auction house plugins**: `/ah admin import` brings the sales, the items waiting to be collected, the history and the money owed of another plugin into FAuction — validated, in transactional batches, and safe to run again without duplicating anything. Modules for [Auction-House (ElaineQheart)](Importing-Data#auction-house-elaineqheart--auctionhouse-elaine) and [NexusAuctionHouse](Importing-Data#nexusauctionhouse--nexusauctionhouse) are included. Requires MySQL, MariaDB or PostgreSQL. See [Importing Data](Importing-Data).
- **Importer API**: other plugins can provide their own import modules through a small, versioned API. See [Importer API](Importer-API).

## What's new in 2.3.0

- **Configurable command names**: the root command (`/ah`, `/hdv`) and every player subcommand can be renamed or given aliases from the new `commands:` section of `config.yml`. Permissions are unchanged. See [Configuration → commands](Configuration#commands).
- **Update notifications**: at startup and on `/ah admin reload`, FAuction checks GitHub for a newer release and warns the console. Nothing is downloaded. Turn it off with `update-checker.enabled: false`. See [Configuration → update-checker](Configuration#update-checkerenabled).

To update, replace the jar and restart. `config.yml` and the language files are migrated automatically: new keys are added and your values are kept.

## Folia support

As of 2.2.0, FAuction declares `folia-supported: true` and runs on Folia in addition to Paper and its other forks:

- Commands already ran on a Folia-aware coordinator ([Cloud](https://cloud.incendo.org)).
- Every scheduled operation — one-off async/sync chains as well as the recurring tasks (auction expiration, cache refresh, pending currency delivery, anti-spam cleanup) — goes through [FoliaLib](https://github.com/TechnicallyCoded/FoliaLib) instead of the plain Bukkit scheduler, which Folia does not support.
- The previous, unmaintained `TaskChain` dependency has been fully removed.

No configuration change is needed; behavior on regular Paper servers is unchanged.

## Pages

- **[Commands and Permissions](Commands-and-Permissions)** — every subcommand, its permission node, and the permission tree.
- **[Configuration](Configuration)** — `config.yml`, `database.yml`, `categories.yml` and `sort.yml`.
- **[GUI Configuration](Gui-Configuration)** — how to edit the chest-menu layout files (`gui/*.yml`).
- **[Placeholder](Placeholder)** — PlaceholderAPI expansion (`%fauction_...%`).
- **[API](API)** — developer API: static instance, managers and custom Bukkit events.
- **[Importing Data](Importing-Data)** — import the data of another auction house plugin (administrators).
- **[Importer API](Importer-API)** — write an import module for another plugin (developers).

## Quick links

- [Releases](https://github.com/Florianpal1/FAuction/releases/latest)
- [Issues](https://github.com/Florianpal1/FAuction/issues)
- [Discussions](https://github.com/Florianpal1/FAuction/discussions)
- [Main README](https://github.com/Florianpal1/FAuction#readme)
