# Minecraft layer for BioSignals
## 1. Server installation
* First, make sure you have java 17 installed, this is required by Minecraft in recent versions.
* Then, we need to download Spigot. Download the [BuildTool.jar](https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar) and place it in the directory you want to install the server in.
* In a command line, use Java 17 to install the server, with the command `java -jar BuildTools.jar --rev 1.19.1`. Make sure `java` points to Java 17, or use the path to Java 17 directly, typically `C:\Program Files\Java\jre-17.0.1\bin\java -jar Buildtools.jar --rev 1.19.1` or similar depending on your exact version number.
* BuildTools will now generate the server executable, called "spigot-1.19.1.jar". You can run the server with the same java 17 executable, with `java -jar spigot-1.19.1.jar`.
* Upon running the server, it will stop, asking you to edit the file eula.txt to agree to the terms of use and restart the server.

## 2. Plugin installation
* After running the server successfully, a folder named "plugins" will be created. Download the dependency plugin [DecentHolograms](https://github.com/DecentSoftware-eu/DecentHolograms/releases) and place it in this folder. (This plugin was built against version 2.5.2 but newer versions should be compatible)
* Download [this plugin](https://github.com/MiunaOshino/BioSignals-MinecraftLayer/releases) and place it in the folder as well.

## 3. Resource pack creation
* Due to Minecraft limitations, it is not possible to automatically download and play sounds and send them to the player to use, we have to work through a resource pack, which also has its limitations.
* 