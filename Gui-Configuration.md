# Auction.yml

## Base
    gui:
      size: 54
      name: "Auction house {Page}/{TotalPage}"
      title: "&eItem : &6{ItemName}"
      description:
        - "&5Sell by : &6{ProprietaireName}"
        - "&5Price : &6{Price}"
        - "&5Expires on : &6{ExpireTime}"
        - "&5Lore :"
        - "{lore}"

## Generic Block

    '0':
        utility: barrier
        material: GRAY_STAINED_GLASS_PANE
        title: "-"
        description: {}
Possible value:
utility: 
  - barrier : have no effect
  - auction : contains an auction
  - expire : access to expired items
  - close : Close the gui
  - previous : previous page
  - next : next page

material : view minecraft material page : is used to define the representation item

title: title

description: lore

replacement: is used only by next and previous utility