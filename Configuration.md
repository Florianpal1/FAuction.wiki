# Config.yml
`
lang: "en" <br/>;
orderBy: "ASC" # ASC or DESC / ASC : More recent to older / DESC : Older to more recent <br/>;
onBuy: <br/>;
  sendCommand: # Command sends if item is buying <br/>;
    use: false <br/>;
    command: "" <br/>;
expiration: <br/>;
  time: 3600 #In seconds <br/>;
  checkEvery: 72000 #In ticks <br/>;
limitations: # Number of auction per rank <br/>;
  default: 5 <br/>;
min-price: # Min price per item. Ex : 1 CobbleStone at 0.5. Set {} to disable it <br/>;
  COBBLESTONE: 0.5 <br/>;
`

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
Default: default: 5 <br/>
Description : Sets the auction number per grade <br/>

## price
Values: map(string : double) <br/>
Default: COBBLESTONE: 0.5 <br/>
Description : Set a minimum price per item  <br/>