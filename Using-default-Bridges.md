Bridge servers (or "bridges" for short) are Tor servers that aren't listed in the main Tor directory. Since there is no complete public list of them, even if your ISP is filtering connections to all the known Tor servers, they probably won't be able to block all the bridges. If you suspect your access to the Tor network is being blocked, you may want to use bridges.

The addition of bridges to Tor is a step forward in the blocking resistance race. It is perfectly possible that even if your ISP filters the Internet, you do not require a bridge to use Tor. So you should try to use Tor without bridges first since it might work.

To use bridges, you have two options. InviZible Pro provides some bridges by default. You can enable these easily. Unfortunately, because these bridges are publically distributed, it is easy for censors to block some of them, so some of them may not work. In this case, you'll need to [get new ones](https://github.com/Gedsh/InviZible/wiki/Adding-new-bridges).

## Open MENU -> Fast Settings -> Bridges

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Requesting%20new%20bridges/Screenshot_request_bridges_1.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Requesting%20new%20bridges/Screenshot_request_bridges_2.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Requesting%20new%20bridges/Screenshot_request_bridges_3.png)

## Select "Use Bridges Default List"

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_1.png)

## You can enable all of them to use with Tor

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_2.png)

## Obfs4 bridges are the most commonly used bridges type. But depending on your location, ISP, or network you may select the other types.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_3.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_4.png)

## Meek_lite bridge should be used in situations when obfs4 bridges do not work or for [requesting new obfs4 bridges](https://github.com/Gedsh/InviZible/wiki/Requesting-new-bridges).

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_5.png)

## Snowflake bridge is a new and progressive technology to circumvent censorship. But it can be unstable.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_6.png)

You can change the STUN server for the snowflake bridge if the default server is blocked. One of the alternative servers is _**stun.ekiga.net**_

Open _**MENU -> Tor Settings -> STUN server for SnowFlake Bridges**_

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_7.png)
![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_8.png)

If you use InviZible Pro in Root Mode with DNSCrypt and Tor running, make sure that the "*stun" line is disabled in the DNSCrypt blacklist. Otherwise, snowflake bridge won't work.

![](https://github.com/Gedsh/InviZible/blob/master/Wiki/Screenshots/Options/Tor%20bridges/Using%20default%20bridges/Screenshot_using_default_bridges_9.png)

## Once you connected to the Tor network using Default Bridges it is recommended to [request new ones!](https://github.com/Gedsh/InviZible/wiki/Requesting-new-bridges)