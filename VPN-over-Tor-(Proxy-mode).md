![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/VPN-over-Tor-scheme.png)

## For InviZible in Proxy mode!

InviZible and its Tor module can be used for VPN over Tor.

In this case, internet traffic first passes through the Tor network and then through the VPN to its destination.

A VPN with a proxy option should be used for this scheme.

One of them is **[Psiphon](https://www.psiphon3.com)**

## Start Tor in Proxy mode:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy2.png)

## Configure VPN to use Tor HTTP Proxy:

**_Options -> Proxy settings -> Connect through an HTTP Proxy; Host Address: 127.0.0.1; Port 8118_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy3.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy4.png)

## Exclude InviZible in _VPN settings_:

**_Options -> VPN settings -> Don't tunnel selected apps -> Select apps_**

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy5.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/VPN%20over%20Tor/Proxy%20mode/Screenshot-vpn-over-tor-proxy6.png)

##  Benefits of using VPN over Tor:
* The sites you visit will never know that you are using Tor, so you will not see the annoying ReCaptcha or that you have a suspicious IP address and the site is blocking it.
* Internet traffic that passes through Tor is encrypted with a VPN. No one Tor server knows which sites you are visiting.
* You can additionally use Tor bridges with VPN over Tor to improve your privacy and anonymity.

## Disadvantages of using VPN over Tor:
* The VPN service can see your unencrypted traffic, so the VPN needs to be truly trustworthy. Otherwise, you will lose the privacy and anonymity that Tor provides. Also, untrusted VPNs can perform MITM attacks.
* The Tor exit node is constantly connected to the same VPN server. This will make it easier to de-anonymize you.
* It is not easy to use other InviZible modules (DNSCrypt, Purple I2P) in proxy mode.

### You can read what the Tor developers think of VPN over Tor [You -> Tor -> VPN/SSH](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TorPlusVPN#you-tor-vpnssh)

Some thoughts on using a VPN with Tor [blog.pastly.net](https://blog.pastly.net/posts/2016-11-12-vpn-tor-not-net-gain/)