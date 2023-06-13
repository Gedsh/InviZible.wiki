![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Tor-over-VPN_scheme.png)

## For InviZible in VPN mode only!

InviZible and its modules (Tor, DNSCrypt, Purple I2P) can be used with VPN in various combinations. One of them is Tor over VPN.

In this case, Internet traffic goes first through the VPN and then through the Tor network to the destination site.

For this scheme, you should use a VPN with the option to disable "VPN" and only use a proxy.

One of them is [ShadowSocks VPN](https://f-droid.org/packages/com.gitlab.mahc9kez.shadowsocks.foss/)

## Configure VPN to only act as a proxy

**_MENU -> Settings -> Service mode -> Proxy only; SOCKS5 proxy port -> 1080_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn3.png)

**Activate ShadowSocks**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn4.png)

## Configure InviZible to use ShadowSocks proxy

* **_MENU -> Common Settings -> Use socks5 proxy -> Proxy server: 127.0.0.1; Proxy port:1080_**

* **All apps you have selected as excluded will not use Tor and Proxy!**

* **Use _Exclude Applications_ to exclude at least _ShadowSocks VPN_, otherwise, it won't work!**

* **Check _Use proxy for Tor_ for _"Tor over VPN"_  scheme**

* **Press _Save and enable_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn5.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn6.png)

You can also activate _Use proxy for DNSCrypt_ and/or _Use proxy for Purple I2P_ for _DNSCrypt over VPN_ and _I2P over VPN_ respectively. But these schemes may be unstable and provide little benefit.

**All applications and sites that have been added to _Fast Settings -> Exclude Applications; Exclude WebSites_ will use proxy only and therefore ShadowSocks! So you can use Tor, DNSCrypt, Purple I2P, and Shadowsocks together!**

You can flexibly configure which application uses Tor, which uses ShadowSocks, and which uses only DNSCrypt DNS and connects directly to the Internet!

##  Benefits of using Tor over VPN
* The ISP will never know that you are using Tor. It's even better than using Tor bridges.
* You can use Tor in countries where Tor doesn't even work with bridges, but a VPN can work.
* You can use almost all untrusted VPNs because a VPN can only see your IP address and Tor encrypted traffic, but not the sites you visit.
* The Tor entry node (or Tor bridge) will never see your real IP address because it can only see the IP address of the VPN server.
* You can additionally use Tor bridges with Tor over VPN to improve your privacy and anonymity.

### You can read what the Tor developers think of Tor over VPN [You -> VPN/SSH -> Tor](https://trac.torproject.org/projects/tor/wiki/doc/TorPlusVPN#You-VPNSSH-Tor)

Some thoughts on using a VPN with Tor [blog.pastly.net] (https://blog.pastly.net/posts/2016-11-12-vpn-tor-not-net-gain/)