# This article has been move to new location!

See: https://quickshop-community.github.io/QuickShop-Hikari-Documents/docs/modules/shops/protection-checker#resolve-the-plugin-conflicting

---

QuickShop-Hikari have a *Protection Listener Filter* that allow user bypass any plugin listener to avoid possible conflicts.

## Listener bypass
If you received QuickShop alert that may conflicting, you should seen a message like this:

> (AdminOnly) \<SOMEPLUGIN\> denied the permission checks, If this not excepted, try add \<LISTENER\> to listener blacklist. Configure Guide: https://github.com/Ghost-chu/QuickShop-Hikari/wiki/Use-protection-listener-filter


You can add that listener to there:

```yaml
  #The listener list to skip when protection-checking.
  #Examples:
  #- xx.xxx.xxx.xxxxx.BlockBreakListenerClass
  #  This will skip calling the xx.xxx.xxx.xxxxx.BlockBreakListenerClass listener.
  #
  #- xx.xx.xxx.xxxxx
  #  This will skip calling all listener that class name start with xx.xx.xxx.xxxxx.
  #
  #- @PluginName
  #  This will skip calling all listeners registered by this plugin.
  #
  #- REGEX
  #  It also supports regex.
  protection-checking-listener-blacklist:
    - <LISTENER_HERE>
```

## Plugin bypass
Sometimes, the plugin may processed by obfuscators, that mean listener name will changed after update or unreadable.  
For this case, you can simply blacklist all listeners that registed by that plugin by add `@` prefix.

```yaml
  #The listener list to skip when protection-checking.
  #Examples:
  #- xx.xxx.xxx.xxxxx.BlockBreakListenerClass
  #  This will skip calling the xx.xxx.xxx.xxxxx.BlockBreakListenerClass listener.
  #
  #- xx.xx.xxx.xxxxx
  #  This will skip calling all listener that class name start with xx.xx.xxx.xxxxx.
  #
  #- @PluginName
  #  This will skip calling all listeners registered by this plugin.
  #
  #- REGEX
  #  It also supports regex.
  protection-checking-listener-blacklist:
    - @<PLUGINNAME_HERE>
```