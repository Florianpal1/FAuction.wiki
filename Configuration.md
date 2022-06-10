# Config.yml

## orderBy
Values : ASC (From the oldest to the newest) or DESC (From the most recent to the oldest) <br/>
Default: ASC <br/>
Description : Use to set the order in which auctions appear. <br/>

## onBuy.sendCommand.use
Values : true or false <br/>
Default: false <br/>
Description : To enable sending an order when an item is purchased <br/>

## onBuy.sendCommand.command
Values : string <br/>
Default: "" <br/>
Description : The order to send to each purchase <br/>
Placeholder : {OwnerName} {Amount} {ItemName} {BuyerName} {ItemPrice} <br/>
Exemple : "pxe mail {OwnerName} &aVous avez vendu &3 {Amount} &ex&3{ItemName} &aà &d{BuyerName} &apour &e{ItemPrice} &6Suns &aà l'hôtel des ventes" <br/>

## expiration.time
Values: seconds <br/>
Default: 3600 <br/>
Description : Sets the expiration time of an auction <br/>

## expiration.checkEvery
Values: tick <br/>
Default: 72000 <br/>
Description : Sets the time between each check of expired auctions <br/>

## limitations
Values: map(string : integer) <br/>
Default: <br/>
   default: 5 <br/>
Description : Sets the auction number per grade <br/>

## price
Values: map(string : double) <br/>
Default:  <br/>
   COBBLESTONE: 0.5 <br/>
Description : Set a minimum price per item  <br/>