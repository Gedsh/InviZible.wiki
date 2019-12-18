## Overview

InviZible can be used with rooted device in both **"root mode"** or **"proxy mode"**.

InviZible can be used with device that has no root access, only in **"proxy mode"**.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Operation%20modes/Screenshot_operation_modes_1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Operation%20modes/Screenshot_operation_modes_2.png)

**"Root mode"** uses iptables to redirect internet traffic to InviZible modules such as DNSCrypt, Tor and Purple I2P. Also, using iptables can prevent unwanted data leakage. With **"root mode"** you can use InviZible for entire device or for individual applications, or even for individual IP addresses.

**"Proxy mode"** does not use iptables, so you should use applications with proxy support, such as the [Firefox](https://f-droid.org/en/packages/org.mozilla.fennec_fdroid) browser or [Telegram](https://f-droid.org/en/packages/org.telegram.messenger/) messenger, to redirect internet traffic from these applications to InviZible modules. Or you can use applications that can create their own local VPN tunnel to redirect all of the device's internet traffic to InviZible modules. Here are a few applications: [NetGuard](https://github.com/M66B/NetGuard) firewall, [personalDNSfilter](https://github.com/IngoZenz/personaldnsfilter) DNS filter proxy.

* [InviZible and NetGuard firewall](https://github.com/Gedsh/InviZible/wiki/InviZible-and-NetGuard-firewall)
* [InviZible and personalDNSfilter](https://github.com/Gedsh/InviZible/wiki/InviZible-and-personalDNSfilter)
* [InviZible - Tor and Firefox browser](https://github.com/Gedsh/InviZible/wiki/InviZible---Tor-and-Firefox-browser)
* [InviZible - I2P and Firefox browser](https://github.com/Gedsh/InviZible/wiki/InviZible-I2P-and-Firefox-browser)
* [InviZible and Telegram messenger](https://github.com/Gedsh/InviZible/wiki/InviZible-and-Telegram-messenger)
