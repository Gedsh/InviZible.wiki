![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/InviZible%20with%20VPN.png)

## For InviZible in VPN mode only!

InviZible can be used alongside with VPN. In this case, you have the flexibility to choose which apps and sites use Tor, which apps and sites use a VPN, and which apps connect directly to the Internet.

For this scheme, you should use a VPN with the option to disable "VPN" and only use a proxy.

One of them is [ShadowSocks VPN](https://f-droid.org/packages/com.gitlab.mahc9kez.shadowsocks.foss/)

## Configure VPN to only act as a proxy

**_MENU -> Profiles -> Service mode -> Proxy only; SOCKS5 proxy port -> 1080_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn3.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn5.png)

**Activate ShadowSocks**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn4.png)

## Configure InviZible to use ShadowSocks proxy

* **_MENU -> Common Settings -> Use socks5 proxy -> Proxy server: 127.0.0.1; Proxy port:1080_**

* **All apps you have selected as excluded will not use Tor and Proxy!**

* **Use _Exclude Applications_ to exclude at least _ShadowSocks VPN_, otherwise, it won't work!**

* **Press _Save and enable_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn5.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn1.png)

**Now you can start the required InviZible modules.**

If you have started Purple I2P, all applications can access I2P sites.
If you have started Tor, all applications can access the Tor onion sites.

**You can choose which sites and applications should use or bypass Tor:**

![](https://github.com/Gedsh/InviZible/raw/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_6.png)

Browserleaks.com passes through Tor:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn2.png)

**Apps and sites that don't use Tor are starting to use VPN!**

Browserleaks.com passes through VPN:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn3.png)

**You can also select applications that passes no through Tor no through VPN:**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn6.png)

Browserleaks.com passes directly to the Internet::

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn4.png)

**Regardless of the above settings, all applications are protected by DNSCrypt if it is running.**

In the screenshots above, you can see that browserleaks.com detects DNSCrypt DNS every time.



