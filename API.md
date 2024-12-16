Repository : https://github.com/Florianpal1/FAuction/packages/2339230

# Instance

Warning: all requests made outside the cache are not asynchronous and cause a high lag.

## Get instance :

```
FAuction.getApi();
```

# Function:

## Get Auction of a player :

In BDD :
```
FAuction fauction = FAuction.getApi();
Lisd<Auction> = fauction.getAuctionCommandManager().getAuctions(playerUUID);
```

In Cache (Recommended):
```
FAuction fauction = FAuction.getApi();
Lisd<Auction> = fauction.getAuctionCommandManager().getCache().get(playerUUID);
```

## Get Expire of a player :

In BDD :
```
FAuction fauction = FAuction.getApi();
Lisd<Auction> = fauction.getExpireCommandManager().getExpires(playerUUID);
```

In Cache (Recommended):
```
FAuction fauction = FAuction.getApi();
Lisd<Auction> = fauction.getExpireCommandManager().getCache().get(playerUUID);
```

# Gui:

## Create Gui :

```
FAuction fauction = FAuction.getApi();
Lisd<Auction> = fauction.getAuctionCommandManager().getAuctions();

AuctionsGui gui = new AuctionsGui(
    fauction, // FAuction instance
    player, // Player will open gui
    auctions, // Auction list
    1, // Page number
    category // Category Filter
);
gui.initializeItems();
```

# Event :

## AuctionAddEvent :
Description : Call if player add auction with command /ah sell
Object :
- Player : owner of the new auction
- ItemStack : item add 
- Price : item price

## AuctionBuyEvent:
Description : Call if player buy auction in gui
Object :
- Player : player buy this auction
- Auction : auction purchased

## AuctionCancelEvent:
Description : Call if player remove auction in gui
Object :
- Player : player remove the auction
- Auction : auction removed
- CancelReason : if removed by PLAYER or MODERATOR

## ExpireAddEvent:
Description : Call if auction expires
Object :
- PlayerUUID : the player uuid owner of the auction
- Auction : auction expired

## ExpireRemoveEvent:
Description : Call if player remove auction expired in gui
Object :
- Player : player remove the auction
- Auction : auction removed

