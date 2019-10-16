# How to use Proxy Interceptor

First of all you need to download your favorite proxy app for desktop, for example [Burp Suite](https://portswigger.net/burp).

Be sure that your device has **root** and installed *su* app.

Clone the repo and make proxy interceptor in Android Studio or simple download [latest release apk](https://github.com/JohnJacket/proxyinterceptor/releases/latest).

Install apk on your device and run it.

Enter your proxy address and port in fields *address* and *port*. Dest ports save as default. App will generate iptables command and you will see it in *command* filed. Press *Start* for start routing.

When you finished press *Reset* button - it will resets iptables settings.

If you **already** have nat routing, app will inserts nat data to address and port fields and indicates about it in icon and notification way.

Some devices may not display notifications and may have own nat routing. So be aware.

**Note:** For Burp Suite use Invisible option in Proxy listener options:
![1](https://raw.githubusercontent.com/JohnJacket/proxyinterceptor/master/invisible.png)
