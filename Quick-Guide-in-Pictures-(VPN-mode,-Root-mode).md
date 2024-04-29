## To encrypt DNS, click:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_1.png)

You can choose different servers with different capabilities. For example, some servers block "adult sites".
_Filtering_ - phishing and malware protection, ad blocking*.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_3.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_4.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_5.png)

Also you can enable [Anonymized Relays](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Anonymized-DNS) to use DNSCrypt servers anonymously.

## By default, if Tor is running, everything opens through it.

However, you can exclude necessary sites and applications from Tor so that they can use a direct connection:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_12.png)

You can also exclude UDP from Tor. This may be necessary to allow calls in messengers that cannot use the TCP protocol for calls. Be careful, UDP traffic will not pass through Tor, so your call cannot be anonymous!

Finally, you can completely exclude the application from all InviZible Pro services (VPN mode only). Thus, the app will not use Tor, DNSCrypt, I2P and Firewall. Note that this app will be blocked if you have activated Block connections without VPN in your phone settings.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_13.png)

Routing all traffic through Tor is the best choice for privacy. But if you need to open only some sites or applications through Tor, turn off _**“Route All traffic through Tor”**_ and add the necessary sites or applications:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_3.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_6.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_7.png)

Do not add too many sites. Only necessary. Preferably no more than a dozen or two. The reason is the limitation of the android.

Start Tor:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_8.png)

Wait for Tor to display _"Tor Running"_.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_9.png)

Now we have Tor + DNSCrypt running, DNS queries are protected and selected sites are opened using Tor. Blocks bypassed. 
All other sites open directly, and there are no latencies. You can also visit Dark Net onion sites from any browser.

## If you need access to the Invisible Internet, these are I2P sites, just click:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_10.png)

It should wait a while until I2P connects to the I2P P2P network, and get access to the I2P sites and services from any browser.

## To run everything after a restart, activate these switches:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Quick%20guide/Screenshot_quick_guide_11.png)

That's the whole setup. Nothing complicated. Anyone who needs deeper tuning will find everything they need in the corresponding menu items.

*Ad blocking not available for Google Play version.