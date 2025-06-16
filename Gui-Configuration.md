# General

## Base
    gui:
      size: 54 # Position are 0 to 53
      type: CHEST # type of gui do you want
      name: "Auction house {Page}/{TotalPage}"
      title: "&eItem : &6{ItemName}"
      description:
        - "&5Sell by : &6{ProprietaireName}"
        - "&5Price : &6{Price}"
        - "&5Expires on : &6{ExpireTime}"
        - "&5Lore :"
        - "{lore}"

## Generic Block

    '0': ### Is the position in the gui
        utility: barrier
        material: GRAY_STAINED_GLASS_PANE
        title: "-"
        description: {}

## PLAYER_HEAD Block

    '1': ### Is the position in the gui
        utility: barrier
        material: PLAYER_HEAD
        title: "-"
        texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY0MzlkMmUzMDZiMjI1NTE2YWE5YTZkMDA3YTdlNzVlZGQyZDUwMTVkMTEzYjQyZjQ0YmU2MmE1MTdlNTc0ZiJ9fX0="
        description: {}

Possible value:
utility: 
  - barrier : have no effect
  - auction (Auction.yml) or expire (Expire.yml) : contains an auction
  - expire (Only Auction.yml) : access to expired items
  - auctionGui (Only Expire.yml) : access to auctions list
  - close : Close the gui
  - previous : previous page
  - next : next page
  - player : it's used to swith between GlobalView for auction and PLayerView
  - command : to send a command

material : view minecraft material page : is used to define the representation item

title: title

description: lore

texture: to set a texture in Hex64 for PLAYER_HEAD (only for paper server)

customModelData: to set au customModelData for item

replacement: is used only by next and previous utility
   - next : replacement is used if we have no more page
   - previous : replacement is used if we have no previous page

value: only use for command action to define the command

# Menu specification

```
id: "main"
```
id is a configuration need to be add in menu configuration