# Config.yml

```
    lang: "en" 
    defaultGui: AUCTION # The default gui open with /ah command

    feature-flipping:
       item-expiration: true
       cache-update: true

    decimalFormat: "0.00"

    message-send:
       AUCTION_OPEN: true
    
    orderBy: "ASC" # ASC or DESC / ASC : More recent to older / DESC : Older to more recent 
    onBuy: 
        sendCommand: # Command sends if item is buying 
            use: false 
            command: "" 
    expiration: 
        time: 3600 #In seconds 
        checkEvery: 72000 #In ticks 
    cacheUpdate: 72000 #In ticks 72000 ticks == 1 Hour
    
    limitations-use-meta-luckperms: false
    limitations: # Number of auction per rank
        default: 5 
    min-price-default:
        enable: false
        value: 0
    max-price-default:
        enable: false
        value: 100000000
    min-price: # Min price per item. Ex : 1 CobbleStone at 0.5. Set {} to disable it
        COBBLESTONE: 0.5
    max-price: # Man price per item. Ex : 1 CobbleStone at 0.5. Set {} to disable it
        COBBLESTONE: 5
    item-blacklist: []
```

## lang
Values : en or fr <br/>
Default : en <br/>
Description : Define language of lang file <br/>

## defaultGui
Values : AUCTION, EXPIRE, HISTORIC, PLAYER, MENU:id <br/>
Default : AUCTION <br/>
Description : Define default gui <br/>

## feature-flipping
Values : item-expiration, cache-update <br/>
Default : true <br/>
Description : feature flipping <br/>

## decimalFormat
Values : String <br/>
Default : 0.00 <br/>
Description : Define default format for price <br/>

## message-send
Values : String <br/>
Default : true <br/>
Description : Enable or Disable message send <br/>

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

## cacheUpdate
Values: tick <br/>
Default: 72000 <br/>
Description : Sets the time between each update of cache <br/>

## limitations-use-meta-luckperms
Values: boolean <br/>
Default: false <br/>
Description : Define if you want to use LuckPerms meta <br/>

Information : the meta is named "maxAuctions" and it's a integer

## limitations
Values: map(string : integer) <br/>
Default: default: 5 <br/>
Description : Sets the auction number per grade <br/>

## min-price:
Values: map(string : double) <br/>
Default: COBBLESTONE: 0.5 <br/>
Description : Set a minimum price per item  <br/>

## max-price:
Values: map(string : double) <br/>
Default: COBBLESTONE: 0.5 <br/>
Description : Set a maximum price per item  <br/>

# Database.yml

## For SQLite
    database:
      type: SQLite
      url: "jdbc:sqlite:database.db"
      user: "root"
      password: ""

## For Mysql
    database:
      type: MySQL
      url: "jdbc:mysql://localhost:3306/test"
      user: "root"
      password: ""