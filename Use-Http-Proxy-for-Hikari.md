# This article has been moved to new location!

See: https://quickshop-community.github.io/QuickShop-Hikari-Documents/docs/modules/networking

---

QuickShop-Hikari uses Unirest library for http(s) requesting, it does not follow regular Java properties proxy settings, but you can set a special startup flag to enable the proxy feature for QuickShop-Hikari.

Note: It will force all QuickShop-Hikari's Unirest library requests to use the specified proxy.

```
-Dcom.ghostchu.quickshop.QuickShop.proxyHost=<host> -Dcom.ghostchu.quickshop.QuickShop.proxyPort=<port>
```

If your proxy requires authentication:

```
-Dcom.ghostchu.quickshop.QuickShop.proxyHost=<host> -Dcom.ghostchu.quickshop.QuickShop.proxyPort=<port> -Dcom.ghostchu.quickshop.QuickShop.proxyUsername=<user> -Dcom.ghostchu.quickshop.QuickShop.proxyPassword=<password>
```