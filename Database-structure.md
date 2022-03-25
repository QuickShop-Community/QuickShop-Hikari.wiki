QuickShop-Hikari will automatically create some tables.

## qs_shops
The table `qs_shops` stores shop metadata which contains position, amount, tax, tax account, extra, etc. This table is the most important table in QuickShop.

## qs_messages
The table `qs_messages` stores player offline messages including transaction notify out-of-stock/space notify, and staff notifies.  
Once messages are successfully sent to players or out-of-date, messages will purge.

## qs_metrics
The table `qs_metrics` was added by Hikari which stores every transaction detail.

## qs_external_cache
The table `qs_external_cache` will store the shop space and stock data, But it is unused in QuickShop, we will calculate them in real-time, so this table is designed for web ui.

## qs_players
The table `qs_players` stores player locales last online for sending correct offline messages. In future, this table may contain more data about player.

 