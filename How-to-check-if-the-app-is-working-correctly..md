You must use secure browsers with InviZible Pro. Otherwise, the result may not be very good. One of them is [Fennec](https://f-droid.org/en/packages/org.mozilla.fennec_fdroid/), based on Firefox. Or [Cromite](https://github.com/uazo/cromite), based on Chromium.

Please note, if you are using Chromium based browsers such as Cromite or Brave, you should disable secure DNS in your browser settings! Otherwise, InviZible will not be able to handle DNS, causing the browser to be unable to open websites.

It is better to disable WebRTC in Fennec. It can leak your IP even if you use Tor or VPN.

Type _**about:config**_ in the search bar. Then find the variable _**media.peerconnection.enabled**_ and change it to false.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_9.png)

You should open a personal tab in your browser for each test. Otherwise, the results may be incorrect.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_2.png)

There are many sites where you can test InviZble Pro. But personally, I like [https://browserleaks.com/ip](https://browserleaks.com/ip)

Follow the link and you will see your IP address, ISP name, and the DNS addresses that are used by your browser. It can be your provider's DNS  or Google's DNS as usual.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_3.png)

Open InviZible Pro, check all three checkboxes and press the START button. Wait until you see the InviZible's DNSCrypt, Tor, and I2P modules Running.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_4.png)

Open private tab in your browser and follow the link [https://browserleaks.com/ip](https://browserleaks.com/ip)

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_2.png)

If InviZible is working correctly, you will see that your IP, ISP name and DNS are changed. 

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_5.png)

To check Tor hidden services in Fennec, you should enable "onion" sites in browser settings. Type _**about:config**_ in the search bar. Then find the variable _**network.dns.blockDotOnion**_ and change it to false.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_1.png)

Follow the link [http://eweiibe6tdjsdprb4px6rqrzzcsi22m4koia44kc5pcjr7nec2rlxyad.onion](http://eweiibe6tdjsdprb4px6rqrzzcsi22m4koia44kc5pcjr7nec2rlxyad.onion/tpo) to the Tor Project Organisation site on the Dark Web.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_6.png)

If your browser is unable to open this site, make sure Private/Secure DNS is turned OFF in both your Android and browser settings.

You should wait at least 10 minutes after starting I2P to visit Invisible Internet ("i2p" sites).

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_7.png)

Follow the link [http://i2p-projekt.i2p/en/](http://i2p-projekt.i2p/en/) to visit the official I2P site in uncensored hidden network Invisible Internet.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/How%20to%20check/Screenshot_how_to_check_8.png)

You should know that InviZible actually uses [Purple I2P](https://i2pd.website/). It is a full-featured C++ implementation of the official I2P client, which is written on Java.





