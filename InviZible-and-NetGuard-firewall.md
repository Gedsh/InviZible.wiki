### You can configure the NetGuard firewall to use DNSCrypt and Tor without root.

* Enable proxy mode

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_14.png)

* Start DNSCrypt and Tor:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_1.png)

* Exclude InviZible from NetGuard rules, "Apply rules and conditions" must be disabled:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_3.png)

* Configure NetGuard settings to redirect DNS queris to DNSCrypt:

_MENU -> Settings -> Advanced options -> Filter Traffic_ Enable 

_VPN DNS:_ 9.9.9.9

_VPN DNS:_ 149.112.112.112

_Port forwarding_ -> _Protocol:_ UDP, _Source Port_: 53, _Destination Address_: 127.0.0.1, _Destinatiom Port_: 5354, _Destination app_: nobody 

_Port forwarding_ -> _Protocol:_ TCP, _Source Port_: 53, _Destination Address_: 127.0.0.1, _Destinatiom Port_: 5354, _Destination app_: nobody 

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_4.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_5.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_6.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_7.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_8.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_9.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_10.png)

* Configure NetGuard settings to redirect TCP internet traffic to Tor:

_Use SOCKS5 proxy_ enable, _SOCKS5 address_: 127.0.0.1, _SOCKS5 port_: 9050

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_11.png)

* If Tor is not more required you can simply disable "Use SOCKS5 proxy" whenever you want:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_12.png)


This is a unique chance to protect your privacy and security with non-rooted device!  

DNSCrypt can block ads, malicious sites, and prevent DNS tracking. Tor provides access to all blocked Internet resources and protects your privacy. You will also have access to Darknet (onion sites) from any browser.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_13.png)