![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/InviZible%20with%20VPN.png)

## For InviZible in VPN mode only!

InviZible can be used alongside with VPN. In such a case you can flexible select what apps and sites are using Tor, what apps and sites are using VPN, and what apps performs direct connection to the Internet.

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

**Now you can start required modules of the InviZible.**

If you started Purple I2P all applications can access I2P sites.
If you started Tor all applications can access Tor onion sites.

**You can select which sites and applications should use or bypass Tor:**

![](https://github.com/Gedsh/InviZible/raw/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_6.png)

Browserleaks.com passes through Tor:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn2.png)

**Those applications and sites that are not using Tor start using VPN!**

Browserleaks.com passes through VPN:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn3.png)

**Also you can select applications that are passes no through Tor no through VPN:**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn6.png)

Browserleaks.com passes to Internet directly:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible%20with%20VPN/Screenshot-InviZible-with-vpn4.png)

**Regardless above mentioned setting, all applications protected by DNSCrypt.**

You can see on the above screenshots that browserleaks uses everytime DNSCrypt DNS.



