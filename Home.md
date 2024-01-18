## One way to connect to the WP is via Modbus RTU.

I ordered the Ovum component "EPoCA EVlink Wi-Fi remote maintenance" for this purpose. During installation, a LAN cable was laid out of the WP and connected to the Wi-Fi module. If you then unplug the Wifi module and connect it with a separate cable, you can connect your computer or smart home system directly and access it via Modbus RTU.

In my case, I simply bought a USB to RS485 adapter and connected the two lines A+ and B-.

However, this does not work without interference if the Wifi module and USB are connected at the same time. I therefore do not recommend this connection, as Modbus TCP also works with the Wifi module.

![](https://www.loxforum.com/filedata/fetch?photoid=409803&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409803)
![](https://www.loxforum.com/filedata/fetch?photoid=409804&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409804)

## One way to access the data without the Wifi module is also Modbus RTU, but then directly in the system.

To do this, you only need to connect the A+ and B- via the Epoca ports directly in the WP and lead them to your smart home system. These Epoca ports are exactly the ones that also lead to the Wifi module.

I'm not sure if all Ovum WPs have the same controllers, but the labelling on the controller should help.

Attention: Opening the WP is certainly only something for professionals and should only be carried out by trained personnel. In my case, the WP was open during the installation by the electrician and I was able to take the photos. As I have the Wifi module, I didn't need to open it.

![](https://www.loxforum.com/filedata/fetch?photoid=409806&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409806)
![](https://www.loxforum.com/filedata/fetch?photoid=409807&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409807)

## Now the Modbus RTU settings. 
These can be read off directly in your own system if you have the specialist PIN. However, I assume that most systems are delivered with the same settings.

![](https://www.loxforum.com/filedata/fetch?photoid=409809&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409809)

## Interface via Modbus TCP

My preferred solution, which I also use, is the interface via Modbus TCP. The big advantage is that the WLAN module runs in parallel.

If you have purchased the "EPoCA EVlink Wi-Fi remote maintenance" component, you can operate Modbus TCP via it.

I'm not sure whether Modbus TCP is activated in every installation, but you can activate it directly in the EPoCA EVlink settings and then use it.

This allows you to establish a Modbus-TCP connection with the "EPoCA EVlink Wi-Fi remote maintenance" and use it to read out your data.

Modbus TCP setting:

_<IP address of the EPoCA EVlink module> Port 502_

![](https://www.loxforum.com/filedata/fetch?photoid=409811&type=thumb)
[Open image](https://www.loxforum.com/filedata/fetch?photoid=409811)

