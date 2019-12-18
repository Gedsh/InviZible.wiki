You can use InviZible fully without root. This section describes how to do this with various applications.

## InviZible and NetGuard firewall

You can use InviZible and NetGuard firewall to use DNSCrypt and Tor.

* Start DNSCrypt and Tor.

![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_1.png)

* Exclude InviZible from NetGuard rules, "Apply rules and conditions" must be disabled:

![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_2.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_3.png)

* Adjust NetGuard settings to redirect DNS queris to DNSCrypt:

![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_4.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_5.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_6.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_7.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_8.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_9.png)
![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_10.png)

* Adjust NetGuard settings to redirect TCP internet traffic to Tor:

![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_11.png)

* If Tor is not required you can just disable "Use SOCKS5 proxy" whenever you want:

![](https://github.com/Gedsh/InviZible/blob/anonymized_dns/WiKi/Screenshots/InviZible-NetGuard/Screenshot_invizible_netguard_12.png)

