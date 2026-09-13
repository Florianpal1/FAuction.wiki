# Welcome to the FAuction wiki!

FAuction is a fully GUI-driven auction house plugin for Minecraft Paper servers (Java 21, Paper 1.16.5+). Every interaction happens through configurable chest menus behind a single `/ah` (or `/hdv`) command. Commands run on [Cloud](https://cloud.incendo.org) 2.x.

## Folia support (in progress)

FAuction runs today on regular Paper (and Spigot forks). Folia support is being worked on incrementally:

- Commands already run on a Folia-aware coordinator ([Cloud](https://cloud.incendo.org)).
- All scheduling — one-off async/sync chains as well as the recurring tasks (auction expiration, cache refresh, pending currency delivery, anti-spam cleanup) — now goes through [FoliaLib](https://github.com/TechnicallyCoded/FoliaLib) instead of the plain Bukkit scheduler, which Folia does not support.

The plugin does **not** yet declare official Folia support (`folia-supported: true` in `plugin.yml`) and has not been validated on a live Folia server — treat it as Paper-only until a release notes otherwise.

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
