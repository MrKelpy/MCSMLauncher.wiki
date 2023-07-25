 ‎ ‎ ‎ On the servers tab, you're going to find all the servers that you've created, aswell as two buttons, `Options` and `Start`. They do exactly what you think they do.
<br><br>
![imagem](https://github.com/MrKelpy/MCSMLauncher/assets/58192513/c133c8f5-b7fc-46e8-b180-ffd6b52e7b44)


# Page Overview
 ‎ ‎ ‎ In this page you can observe the server grid, composed of various attributes for your convenience. Those are the `Server`, showing you the server type, the `Version`, showing you the minecraft version the server is running on, the `Server Name`, showing you the server's name, the `Server IP`, showing you the current server IP, and the `Options` and `Start` buttons. Apart from these inside the grid, you can also observe a refresh button close to the right top of the page. Lets get into more detail about some of these.

* **Server Type and Version** - These two are tracked internally through the `server_settings.xml` file, alongside a bunch of other settings. If this file somehow gets corrupted, these properties will try adjust itself to reflect an "Unknown" server type.

* **Server Name** - Even though this is simply the server name, represented by the directory name in the `/servers` directory, you should only use the built-in options to change its name.

* **Server IP** - When the server starts up, the currently used IP:PORT combination will be displayed (Unless a custom server IP is specified). Clicking on this option will copy the text in it to the clipboard.
 

