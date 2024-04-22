## Overview

InviZible can be used with rooted device in **"Root mode"**, **"VPN mode"** or **"Proxy mode"**.

InviZible can be used with device that has no root access, both in **"VPN mode"** or **"Proxy mode"**.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Operation%20modes/Screenshot_operation_modes_1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Operation%20modes/Screenshot_operation_modes_2.png)

**[VPN mode](https://github.com/Gedsh/InviZible/wiki/VPN-mode-(no-root-required))** uses local VPN to redirect internet traffic to InviZible modules such as DNSCrypt, Tor and Purple I2P. For Android 5.1 and above.

**[Root mode](https://github.com/Gedsh/InviZible/wiki/Root-mode)** uses iptables to redirect internet traffic to InviZible modules. In addition, the use of iptables can prevent unwanted data leaks. With “Root mode” you can use InviZible for entire device or for individual applications, or even for individual IP addresses.

**[Proxy mode](https://github.com/Gedsh/InviZible/wiki/Proxy-mode-(no-root-required))** does not use iptables or local VPN, so you should use applications with proxy support, such as the [Firefox](https://f-droid.org/en/packages/org.mozilla.fennec_fdroid) browser or [Telegram](https://f-droid.org/en/packages/org.telegram.messenger/) messenger, to redirect internet traffic from these applications to InviZible modules. Or you can use applications that can create their own local VPN tunnel to redirect all of the device's internet traffic to InviZible modules. Here are a few applications: [NetGuard](https://github.com/M66B/NetGuard) firewall, [personalDNSfilter](https://github.com/IngoZenz/personaldnsfilter) DNS filter proxy.

