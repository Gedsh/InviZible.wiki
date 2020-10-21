![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Tor-over-VPN_scheme.png)

InviZible and its modules (Tor, DNSCrypt, Purple I2P) can be used with VPN in different combinations. One of them is Tor over VPN.

In such a case internet traffic passes first through VPN and then through Tor network to destination website.

For this scheme you should use VPNs with ability to switch off "VPN" and use only proxy. 

One of them is [ShadowSocks VPN](https://f-droid.org/packages/com.gitlab.mahc9kez.shadowsocks.foss/)

## Configure VPN to act only as proxy

**_MENU -> Profiles -> Service mode -> Proxy only -> SOCKS5 proxy port -> 1080_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn3.png)

**Activate ShadowSocks_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn4.png)

## Configure InviZible to use Shadowsocks proxy

**_MENU -> Common Settings -> Use socks5 proxy -> Proxy server: 127.0.0.1; Proxy; port:1080_**

**All applications which you select as excluded will not use Tor and Proxy!**

**Use _Exclude Applications_ to bypass at least ShadowSocks VPN, otherwise it cannot work**

**_Check Use proxy for Tor_ for scheme Tor over VPN**

**Press _Save and enable_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn5.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Tor%20over%20VPN/Screenshot-tor-over-vpn6.png)