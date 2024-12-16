Repository : https://github.com/Florianpal1/FAuction/packages/2339230

# Instance

use function :

```
FAuction.getApi();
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

