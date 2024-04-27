### You can configure the Firefox browser to use Purple I2P.

* Start Purple I2P and wait at least 10 minutes:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-I2P-Firefox/Screenshot_invizible_i2p_firefox_1.png)

* Configure Firefox to use Purple I2P:

In the search bar, type _about:config_ and accept the risk to continue

Type _proxy_ in the search field

Enter: _network.proxy.socks_: 127.0.0.1, _network.proxy.socks_port_: 4447, _network.proxy.socks_remote_dns_: true, _network.proxy.type_: 1

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-I2P-Firefox/Screenshot_invizible_i2p_firefox_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-Tor-Firefox/Screenshot_invizible_tor_firefox_3.png)

* You have access to i2p sites now. 

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-I2P-Firefox/Screenshot_invizible_i2p_firefox_3.png)

Such combination works much better than a regular I2P browser. After configuration, you can use this browser only for i2p sites, but not for regular ones. Therefore, it is better to have a separate Firefox browser for this purpose.

Firefox recently blocked access to the about:config. You should therefore use [Firefox Nightly](https://play.google.com/store/apps/details?id=org.mozilla.fenix&hl=en&gl=US) or [Fennec](https://f-droid.org/ru/packages/org.mozilla.fennec_fdroid/) for this purpose.