QuickShop-Hikari will automatically create some tables.

## qs_data
The most important table that stores metadata for shops, including owner, staff, price, item, unlimited, etc.
Not included: Location

## qs_shops
This table is a mapping table that stores the data-id <-> shop-id mapping relations.
Multiple shops can share one data record to save database space and save query costs.

## qs_shop_map
This table is a mapping table that stores shop-id <-> world pos cord mapping relations.
Used for shop loading and shop location parse.

## qs_metadata
This table records some metadata about the database like database schema version, etc.

## qs_players
This table records player metadata used by QuickShop-Hikari like the last used player's locale, so we can send correct offline messages to offline players.

## qs_external_cache
This table's data is not used by QuickShop-Hikari but WebUI (if somebody writes one for Hikari aha), you can read stock or space from this table.

## qs_log_purchase
[BETA] When the logging method was set to the database, purchase-related things will record in this table.

## qs_transaction
[BETA] When the logging method was set to the database, transaction-related things will record in this table.

## qs_log_changes
[BETA] When the logging method was set to the database, shop-changes-related things will record in this table.

## qs_log_others
[BETA] When the logging method was set to the database, any things not belong above will record in this table.