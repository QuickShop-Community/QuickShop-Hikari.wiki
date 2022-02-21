QuickShop-Hikari use TranslatableComponent to show the localized texts, but some times, plugin just register enchantments/potion effects to registry but not send the correct translations to client, which it will cause this issue:

<img width="716" alt="屏幕截图 2022-02-21 151730" src="https://user-images.githubusercontent.com/30802565/154906924-06ceaef9-dfc7-4a28-8f28-a385f3376870.png">

A good news is we can tweak them by manual:

<img width="372" alt="屏幕截图 2022-02-21 151831" src="https://user-images.githubusercontent.com/30802565/154906981-5cfb1267-d9ca-427c-9c97-e29b9c8b4573.png">

And now should looks fine :)

<img width="724" alt="屏幕截图 2022-02-21 151821" src="https://user-images.githubusercontent.com/30802565/154907020-03d3ef55-f580-4a1e-9d97-20c438599b13.png">

## Developer API

You could register them by call QuickShop API:

```java
QuickShopAPI api = ....
api.registerLocalizedTranslationKeyMapping("ecoenchants:enchantment.damage_artifact","Damage Artifact");

```