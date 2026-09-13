# Welcome to the FAuction wiki!

FAuction is a fully GUI-driven auction house plugin for Minecraft Paper servers (Java 21, Paper 1.16.5+), officially supporting [Folia](https://papermc.io/software/folia) since 2.2.0. Every interaction happens through configurable chest menus behind a single `/ah` (or `/hdv`) command. Commands run on [Cloud](https://cloud.incendo.org) 2.x.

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

## Quick links

- [Releases](https://github.com/Florianpal1/FAuction/releases/latest)
- [Issues](https://github.com/Florianpal1/FAuction/issues)
- [Discussions](https://github.com/Florianpal1/FAuction/discussions)
- [Main README](https://github.com/Florianpal1/FAuction#readme)
