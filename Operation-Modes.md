## Overview

InviZible can be used with rooted device in both **"root mode"** or **"proxy mode"**.

InviZible can be used with device that has no root access, only in **"proxy mode"**.

**"Root mode"** uses iptables to redirect internet traffic to InviZible modules such as DNSCrypt, Tor and Purple I2P. Also, using iptables can prevent unwanted data leakage. With **"root mode"** you can use InviZible for entire device or for individual applications, or even for individual IP addresses.

**"Proxy mode"** does not use iptables, so you should use applications with proxy support, such as the [Firefox](https://f-droid.org/en/packages/org.mozilla.fennec_fdroid) browser or [Telegram](https://f-droid.org/en/packages/org.telegram.messenger/) messenger, to redirect internet traffic from these applications to InviZible modules. Or you can use applications that can create their own local VPN tunnel to redirect all of the device's internet traffic to InviZible modules. Here are a few applications: [NetGuard](https://github.com/M66B/NetGuard) firewall, [personalDNSfilter](https://github.com/IngoZenz/personaldnsfilter) DNS filter proxy.

## Root mode

InviZible redirects and allows/blocks various parts of the internet traffic depending on the running modules, and switch position: _MENU -> Fast Settings -> Route All traffic through Tor_

**Only DNSCrypt is running:**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. It is possible to change DNSCrypt server: _MENU -> Fast Settings -> Select DNSCrypt server._ Depending on the selected server, ads, malicious sites, and tracking may be blocked.

**DNSCrypt and Tor are running (Route All traffic through Tor OFF):**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. You can add sites, applications to use them with Tor: _MENU -> Fast Settings -> Select WebSites, Applications._ You have access to onion sites from any browser.

**DNSCrypt and Tor are running (Route All traffic through Tor ON):**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. All tcp internet traffic goes through Tor. 
You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion sites from any browser. All other internet traffic is blocked.

**DNSCrypt and Purple I2P are running:**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. You have access to i2p sites from any browser.

**DNSCrypt, Tor and Purple I2P are running (Route All traffic through Tor OFF):**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. You can add sites, applications to use them with Tor: _MENU -> Fast Settings -> Select WebSites, Applications._ You have access to onion and i2p sites from any browser.

**DNSCrypt, Tor and Purple I2P are running (Route All traffic through Tor ON):**
InviZible encrypts DNS queries and sends them to the selected DNSCrypt server. All tcp internet traffic goes through Tor. 
You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion and i2p sites from any browser. All other internet traffic is blocked.

**Only Tor is running (Route All traffic through Tor OFF):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You have access to onion sites from any browser. All other internet traffic is blocked.

**Only Tor is running (Route All traffic through Tor OFF):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion sites from any browser. All other internet traffic is blocked.

**Only Purple I2P is running:**
You have access to i2p sites only through socks or http proxy.

**Tor and Purple I2P are running (Route All traffic through Tor OFF):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You have access to onion sites from any browser. You have access to i2p sites only through socks or http proxy. All other internet traffic is blocked.

**Tor and Purple I2P are running (Route All traffic through Tor ON):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion sites from any browser. You have access to i2p sites only through socks or http proxy. All other internet traffic is blocked.
