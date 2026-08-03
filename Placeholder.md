Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to be installed. FAuction registers its expansion automatically under the identifier `fauction`.

| Placeholder                   | Description |
| -------------------------------| ----------- |
| `%fauction_auction_number%`   | Number of the player's active auction listings |
| `%fauction_expire_number%`    | Number of the player's expired items |
| `%fauction_historic_number%`  | Number of the player's transaction history entries |

Values are read from FAuction's in-memory cache, so they reflect the state as of the last cache refresh (`cacheUpdate` in `config.yml`), not a live database read.
