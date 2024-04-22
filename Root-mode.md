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
InviZible sends DNS queries to the Tor network. You can add sites, applications to use them with Tor: _MENU -> Fast Settings -> Select WebSites, Applications._ You have access to onion sites from any browser. All other internet traffic is blocked.

**Only Tor is running (Route All traffic through Tor ON):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion sites from any browser. All other internet traffic is blocked.

**Only Purple I2P is running:**
You have access to i2p sites only through socks or http proxy.

**Tor and Purple I2P are running (Route All traffic through Tor OFF):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You have access to onion sites from any browser. You have access to i2p sites only through socks or http proxy. All other internet traffic is blocked.

**Tor and Purple I2P are running (Route All traffic through Tor ON):**
InviZible sends DNS queries to the Tor network. All tcp internet traffic goes through Tor. You can add sites, applications to use them without Tor: _MENU -> Fast Settings -> Exclude WebSites, Applications._ You have access to onion sites from any browser. You have access to i2p sites only through socks or http proxy. All other internet traffic is blocked.

* [Run Modules With Root option](https://github.com/Gedsh/InviZible/wiki/Run-Modules-With-Root-option)

* [Portable Hotspot](https://github.com/Gedsh/InviZible/wiki/Portable-hotspot)

* [Fix TTL (tethered device data leakage inspection)](https://github.com/Gedsh/InviZible/wiki/Fix-TTL-(tethered-device-data-leakage-inspection))
