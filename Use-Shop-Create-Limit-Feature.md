QuickShop-Hikari Rank limit feature allows you to control how many shops players can create.

Limit feature are disabled by default, if you want use limit feature, check the `plugins/QuickShop-Hikari/config.yml ` 

## For example:
```yaml
limits:
  #Disable these if you're not using them! If this is false, the rest of this section gets ignored.
  use: true
  #The default number of shops a players can make.
  default: 10
  #Use old algorithm to calculate unlimited shops into limits.
  old-algorithm: false
  #Here you can setup shop amount limits with permissions.
  #You can create as many as you like!
  ranks:
    #Players with the quickshop.vip permission can create 20 shops.
    quickshop:
      vip: 20
    #Players with the bar.foo permission can create 20 shops.
    bar:
      foo: 40
```