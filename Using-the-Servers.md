 ‎ ‎ ‎ On the servers tab, you're going to find all the servers that you've created, aswell as two buttons, `Options` and `Start`. They do exactly what you think they do.
<br><br>
![imagem](https://github.com/MrKelpy/MCSMLauncher/assets/58192513/c133c8f5-b7fc-46e8-b180-ffd6b52e7b44)


# Page Overview
 ‎ ‎ ‎ In this page you can observe the server grid, composed of various attributes for your convenience. Those are the `Server`, showing you the server type, the `Version`, showing you the minecraft version the server is running on, the `Server Name`, showing you the server's name, the `Server IP`, showing you the current server IP, and the `Options` and `Start` buttons. Apart from these inside the grid, you can also observe a refresh button close to the right top of the page. Lets get into more detail about some of these.

* **Server Type and Version** - These two are tracked internally through the `server_settings.xml` file, alongside a bunch of other settings. If this file somehow gets corrupted, these properties will try adjust itself to reflect an "Unknown" server type.

* **Server Name** - Even though this is simply the server name, represented by the directory name in the `/servers` directory, you should only use the built-in options to change its name.

* **Server IP** - When the server starts up, the currently used IP:PORT combination will be displayed (Unless a custom server IP is specified). Clicking on this option will copy the text in it to the clipboard.

* **Start Button** - This will start up the server, aswell as two other processes. One that tracks the current state of the server so the "Running" button can be updated, and another that handles the backups.

* **Refresh** - Refreshes the grid.

# Options Menu
 ‎ ‎ ‎ After clicking in any of the `Options` buttons, a new display will appear. Here, you can control the most important aspects of a server's customisation. These settings interact with the `server.properties` and `server_settings.xml` files, which change throughout the various versions. This makes it so some of them might not be available or change anything past certain versions.
<br><br>
<p align="center">
  <img src="https://github.com/MrKelpy/MCSMLauncher/assets/58192513/790f9aa0-c3ea-4521-ae7b-cd25194c4c84">
</p>
<br><br>
 ‎ ‎ ‎ Let's have a brief look at what each setting does, so you can better customise your own minecraft servers.

* **Server Name** - This is where you can change your server's name.

* **Allocated RAM** - The amount of RAM allocated for your server.

* **Server Base Port** - The base port for your server. Essentially, MCSM will try to open your server in a certain port, **however** if it is already taken, it will move up to the next port, and so on, until it finds a free one. The base port is the one where it starts trying.

* **Seed** - The world seed.

* **Level Type** - The world type. You can check different parameters for this setting in the Minecraft/Mod Wikis.

* **World Size** - The world size.

* **Server/Playerdata Backups** - See [Backups](https://github.com/MrKelpy/MCSMLauncher/wiki/Using-the-Servers#backups).

* **Java Runtime** - The Java Runtime path for your server.

* **Gamemode** - The default gamemode

* **Difficulty** - The server's difficulty

* **Cracked** - Whether or not to allow cracked minecraft accounts to join the server (No one will have skins if this mode is activated).

* **Command Blocks** - Whether to enable command blocks or not.

* **PVP** - Whether to enable PVP or not.

* **Allow Flight** - Whether to enable flight or not.

* **Hardcore** - Whether to make the server Hardcore or not.

* **Playerdata Backups** - Whether to turn on the Playerdata Backups for this server or not.

* **Server Backups** - Whether to turn on the Server Backups for this server or not.

* **Spawn Protection** - Whether to turn on spawn protection for this server or not.

* **Use GUI** - Whether or not to use the default server GUI. (Using it may cause performance issues).

* **[⚠️ Use Responsibly ⚠️] Use UPnP** - Whether to allow MCSM to automatically set up your router to port forward incoming traffic to your server's IP or not. This might not always work due to the specifications of your router. If you're not familiar with this concept, check out the [Wikipedia Article on Port Forwarding](https://en.wikipedia.org/wiki/Port_forwarding). TLDR: You don't need a virtual network to play with others, you just create the server, run it, and that's it.

* **Open Server Folder** - If all of this still isn't enough customisation for you, you can always click this button to open the server files and interact with them directly. **Use this at your own risk.**

# Backups
 ‎ ‎ ‎ MCSM comes equipped with an automatic backup creation system, with two separate types of backups, the `Playerdata` and the `Server` backup types. Let's take a look at how each of them behave and work.

* **Server Backups** - These are the normal backups you're used to. Once a server starts, these are created every **two hours** and are stored over at the `Server Backups Path`. This path can be changed in the options menu for each server.

* **Playerdata Backups** - Due to my personal incredible inability to stay alive whilst playing Minecraft (Seriously, I single-handedly surpassed the collective amount of deaths of every single one of my friends in a server once), I added in the Playerdata Backups. These are way lighter and way more frequent types of backups that are created every 5 minutes, storing only the playerdata for every world in the server. (Yes, you can use Multiverse with this). These are stored over at the `Playerdata Backups Path`, which can be changed in the options menu for each server.

 ‎ ‎ ‎ **Every backup type supports UNC-Styled paths, meaning that you can send the backups directly into a backup server.**

# RCON
 ‎ ‎ ‎ If you're running the server without the GUI, you're probably still going to want to send in commands through the console. To do this, you should use RCON. This is pretty easy, so lets take a look at how its done.  
 ‎ ‎ ‎ Firstly, turn off the MCSM Launcher AND the server you're running - This avoids many issues with the MCSM overwriting your changes.  
 ‎ ‎ ‎ Navigate to your server's installation folder (`%APPDATA`/.MCSMLauncher/servers/YOURSERVER) and open the server.properties file. There, you'll see many settings, but you should be able to locate one called `rcon.enabled`. Set it to true.  
 ‎ ‎ ‎ After doing that, set up the settings below in the following way: (If they don't exist, create them)
```
rcon.port=25575 (Or another port of your choice)
rcon.password=PASSWORD (Change this to your own password)
```
 ‎ ‎ ‎ And... you're pretty much done. Now you just need to install an RCON client and connect to your server! (Uh, turn it on first). I recommend the usage of [Gorcon's RCon-CLI Client](https://github.com/gorcon/rcon-cli) - It gets the job done and is pretty straightforward. Remember that the IP Address to insert is your machine's!