**You can use InviZible to create a secure and ad-free WiFi access point with any rooted android device.**

* Please check first if you portable hotspot is working properly.

You can open the hotspot setting directly from InviZible:

_MENU -> Common Settings -> Open Tethering config_

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_1.png)

Configure the hotspot name and password here:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_2.png)

Check if all InviZible modules are stopped, check if you have access to the internet. Turn on portables hotspot and try using it with the any other device.

* To create an access point that blocks ads, simply enable hotspot and start DNSCrypt:

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_3.png)

* To create a secure portable hotspot, please open:

_MENU -> Common Settings_

Configure the following:
_Allow Tor Tethering_ enable, _Route All through Tor_ enable, _Allow I2P Tethering_ enable. 

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_4.png)

Start DNSCrypt, Tor and I2P.

There is no ads on all connected devices, internet traffic passes through Tor, you have access to onion and i2p sites from any browser.

You can add sites to use without Tor for connected devices: _MENU -> Common Settings -> Exclude WebSites_.

* To create fast portable hotspot configure the following:

_Allow Tor Tethering_ enable, _Route All through Tor_ disable, _Allow I2P Tethering_ enable. 

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_5.png)

There is no ads on all connected devices, you have access to onion and i2p sites from any browser. You can add sites to use with Tor for connected devices: _MENU -> Common Settings -> Select WebSites._

* To activate portable hotspot auto start, enable the option _MENU ->  Common Settings -> Start Tethering On Boot_

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_6.png)

* For a USB tethering, please connect the device to the PC and enable USB tethering in the device Settings.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Hotspot/Screenshot_hotspot_7.png)

Allow Tor and I2P tethering, as described above, and start the required InviZible modules.