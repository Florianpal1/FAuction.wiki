# Config.yml

## orderBy
Values : ASC (From the oldest to the newest) or DESC (From the most recent to the oldest) <br/>
Default: ASC
Description : Use to set the order in which auctions appear. 

## onBuy.sendCommand.use
Values : true or false
Default: false
Description : To enable sending an order when an item is purchased

## onBuy.sendCommand.command
Values : string
Default: ""
Description : The order to send to each purchase
Placeholder : {OwnerName} {Amount} {ItemName} {BuyerName} {ItemPrice}
Exemple : "pxe mail {OwnerName} &aVous avez vendu &3 {Amount} &ex&3{ItemName} &aà &d{BuyerName} &apour &e{ItemPrice} &6Suns &aà l'hôtel des ventes"

## expiration.time
Values: seconds
Default: 3600
Description : Sets the expiration time of an auction

## expiration.checkEvery
Values: tick
Default: 72000
Description : Sets the time between each check of expired auctions

## limitations
Values: map(string : integer)
Default: 
   default: 5
Description : Sets the auction number per grade

## price
Values: map(string : double)
Default: 
   COBBLESTONE: 0.5
Description : Set a minimum price per item 