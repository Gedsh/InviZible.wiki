### You can can configure the Firefox browser to use Tor without root.

* Start Tor:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-Tor-Firefox/Screenshot_invizible_tor_firefox_1.png)

* Configure Firefox to use Tor:

In the search bar, type _about:config_ and accept the risk to continue

Type _proxy_ in the search field

Enter: _network.proxy.socks_: 127.0.0.1, _network.proxy.socks_port_: 9050, _network.proxy.socks_remote_dns_: true, _network.proxy.type_: 1

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-Tor-Firefox/Screenshot_invizible_tor_firefox_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-Tor-Firefox/Screenshot_invizible_tor_firefox_3.png)

If you want access to onion sites, please configure the following:

Type _onion_ in the search field

Enter: _network.dns.blockDotOnion_: false, _network.http.referer.hideOnionSource_: true

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-Tor-Firefox/Screenshot_invizible_tor_firefox_4.png)

Once configured, you can use Firefox almost like an analogue of Tor Browser.