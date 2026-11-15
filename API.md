Repository: https://github.com/Florianpal1/FAuction

Maven dependency (GitHub Packages):

```xml
<repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/florianpal1/fauction</url>
</repository>
```

```xml
<dependency>
    <groupId>fr.florianpal</groupId>
    <artifactId>fauction</artifactId>
    <version>2.4.0</version>
    <scope>provided</scope>
</dependency>
```

# Instance

```java
FAuction fauction = FAuction.getApi();
```

Add `depend: [FAuction]` (or `softdepend`) to your `plugin.yml` so it loads before your plugin.

> Direct queries against the database (methods without `getCache()`) are **not** asynchronous by themselves — call them from an async task if you're not already on one, to avoid blocking the main thread.

# Reading data

## Auctions

```java
FAuction fauction = FAuction.getApi();

// From the database
List<Auction> auctions = fauction.getAuctionCommandManager().getAuctions(playerUUID);

// From the in-memory cache (recommended, refreshed every `cacheUpdate` ticks)
List<Auction> cached = fauction.getAuctionCommandManager().getCache().get(playerUUID);
```

## Expired items

```java
FAuction fauction = FAuction.getApi();

List<Auction> expires = fauction.getExpireCommandManager().getExpires(playerUUID);

List<Auction> cached = fauction.getExpireCommandManager().getCache().get(playerUUID);
```

## History

```java
FAuction fauction = FAuction.getApi();

List<Historic> historics = fauction.getHistoricCommandManager().getHistorics(playerUUID);

List<Historic> cached = fauction.getHistoricCommandManager().getCache().get(playerUUID);
```

`Auction` exposes `getId()`, `getPlayerUUID()`, `getPlayerName()`, `getPrice()`, `getItemStack()`, `getDate()`. `Historic` extends `Auction` and adds `getPlayerBuyerUUID()`, `getPlayerBuyerName()`, `getBuyDate()`.

# Import modules

To let FAuction import the data of another auction house plugin, implement `DataImporter` and register it in the `ImporterRegistry` (Bukkit `ServicesManager`, or `FAuction.getApi().getImporterRegistry()`). The package `fr.florianpal.fauction.api.importer` is the stable, versioned part of the API. Full guide with a complete example: [Importer API](Importer-API).

# Opening a GUI

```java
FAuction fauction = FAuction.getApi();
List<Auction> auctions = fauction.getAuctionCommandManager().getAuctions();

AuctionsGui gui = new AuctionsGui(
    fauction,   // FAuction instance
    player,     // Player the gui opens for
    auctions,   // Auction list to display
    1,          // Page number
    category,   // fr.florianpal.fauction.objects.Category filter, or null
    sort        // fr.florianpal.fauction.objects.Sort, or null for the config default
);
gui.initialize();
```

`ExpireGui`, `HistoricGui` and `PlayerViewGui` follow the same constructor shape.

# Events

Listen with the standard Bukkit event system (`@EventHandler`). All events live in `fr.florianpal.fauction.events`.

## AuctionAddEvent
Fired when a player lists an item with `/ah sell`.
- `getPlayer()` — the seller.
- `getItemStack()` — the item listed.
- `getPrice()` — the listing price.

## AuctionBuyEvent
Fired when a player purchases a listing from the GUI.
- `getPlayer()` — the buyer.
- `getAuction()` — the purchased `Auction`.

## AuctionCancelEvent
Fired when an auction is removed from the GUI before selling.
- `getPlayer()` — the player who triggered the cancellation.
- `getAuction()` — the cancelled `Auction`.
- `getCancelReason()` — `CancelReason.PLAYER` (owner cancelled their own listing) or `CancelReason.MODERATOR` (cancelled via `fauction.mod.cancel`).

## ExpireAddEvent
Fired when an active auction expires and moves to the expired-items inbox.
- `getPlayerUUID()` — owner of the auction.
- `getAuction()` — the expired `Auction`.

## ExpireRemoveEvent
Fired when a player collects an expired item from the GUI.
- `getPlayer()` — the player collecting it.
- `getAuction()` — the removed `Auction`.

## CacheReloadEvent
Fired whenever the auction cache is refreshed (on the `cacheUpdate` schedule, or after a mutation).
- `getCache()` — `Map<UUID, List<Auction>>`, the refreshed cache.
- `getCacheType()` — `CacheType.AUCTION` or `CacheType.EXPIRE` depending on which cache was refreshed.

## CacheHistoricReloadEvent
Fired whenever the history cache is refreshed.
- `getCache()` — `Map<UUID, List<Historic>>`, the refreshed cache.

## ImportStartEvent
Package `fr.florianpal.fauction.api.importer.event`. Fired when an import (`/ah admin import run`) is about to start. Cancellable: nothing is read then.
- `getImporterId()` — the module.
- `getTypes()` — the data types to import.
- `isDryRun()` — whether nothing will be written.

## ImportFinishEvent
Package `fr.florianpal.fauction.api.importer.event`. Fired when an import finished, whatever its outcome, usually asynchronously (from the import thread). No `AuctionAddEvent`/`ExpireAddEvent` is fired for the imported rows.
- `getReport()` — the `ImportReport`: status, counters per type, refused rows with their reason, path of the detailed report.

### Example listener

```java
@EventHandler
public void onAuctionBuy(AuctionBuyEvent event) {
    Player buyer = event.getPlayer();
    getLogger().info(buyer.getName() + " purchased an item from the auction house!");
}
```
