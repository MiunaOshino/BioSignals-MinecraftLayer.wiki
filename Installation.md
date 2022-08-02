# Minecraft layer for BioSignals
## 1. Server installation
* First, make sure you have java 17 installed, this is required by Minecraft in recent versions.
* Then, we need to download Spigot. Download the [BuildTool.jar](https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar) and place it in the directory you want to install the server in.
* In a command line, use Java 17 to install the server, with the command `java -jar BuildTools.jar --rev 1.19.1`. Make sure `java` points to Java 17, or use the path to Java 17 directly, typically `C:\Program Files\Java\jre-17.0.1\bin\java -jar Buildtools.jar --rev 1.19.1` or similar depending on your exact version number.
* BuildTools will now generate the server executable, called "spigot-1.19.1.jar". You can run the server with the same java 17 executable, with `java -jar spigot-1.19.1.jar`.
* Upon running the server, it will stop, asking you to edit the file eula.txt to agree to the terms of use and restart the server.

## 2. Plugin installation
* After running the server successfully, a folder named "plugins" will be created. Download the dependency plugin [DecentHolograms](https://github.com/DecentSoftware-eu/DecentHolograms/releases) and place it in this folder. (This plugin was built against version 2.5.2 but newer versions should be compatible)
* Download [the jar file from this plugin](https://github.com/MiunaOshino/BioSignals-MinecraftLayer/releases) and place it in the folder as well.

## 3. Resource pack structure
* Due to Minecraft limitations, it is not possible to automatically download and play sounds and send them to the player to use, we have to work through a resource pack, which also has its limitations.
* Download [the sample resource pack](https://github.com/MiunaOshino/BioSignals-MinecraftLayer/releases) provided in this repository. This will give you an example of the structure of a resource pack.
### Important files
* pack.mcmeta: this file contains crucial information for the pack. **Do not edit the value "pack_format".** "description" can be changed to reflect the description of the pack, visible to the player.
### Image resources
* Due to Minecraft limitations without a client modification, the only way we can display images above a player is through items. Thus, we have to trick the player's game into displaying custom items for us. There are 4 crucial files for this : 

1. assets/minecraft/models/item/barrier.json: to display a custom item, we need to change the data of an existing item. I have chosen the [barrier](https://minecraft.fandom.com/wiki/Barrier) because of its appearance resembling the emoji 🚫 by default (which will be used if the resource pack does not load). The data that needs to be changed is "overrides", it is an array of objects that define conditions in which the texture can be replaced.
   ```JSON
   "overrides": [
      {
         "predicate":
         {
            "custom_model_data": 1
         },
         "model": "biosignals:item/error"
      }
   ]
   ```
   Essentially, "custom_model_data" is a unique ID that points to the field "model", telling the game to load this texture instead. The plugin sends the ID, this file points the game to the model, which is the second file in this list :

2. assets/biosignals/models/item/error.json: notice the format in the model property in barrier.json, it points to this file name.
   ```JSON
   {
      "parent": "minecraft:item/generated",
      "textures":
      {
         "layer0": "biosignals:item/error"
      }
   }
   ```
   "parent" points to the internal name for a simple item in the game, without any special rendering properties.
   "textures" is an object containing different texture names, we only need one specified in "layer0", the default layer. Notice the format here too, it points to the next file :
3. assets/biosignals/textures/item/error.png

   This is simply our image texture. It needs to be a PNG with height equal to width, preferably a power of 2 for rendering issues.

4. ⚠️Lastly this file is outside of the resource pack. In the server's directory, in the folder plugins/BioSignals-MinecraftLayer, is config.json:
   ```JSON
   {
      "config_version": 1,
      "material_override": "BARRIER",
      "custom_model_data_map": {
          "error": 1
      }
   }
   ```
   "config_version" is simply the version of the configuration, it resets the file if a mismatch is found between what the plugin expects.

   "material_override" points to the material name of the item we want to use to display custom items. A material points to an item, which needs to correspond to file 1 here in this list.

   "custom_model_data_map" is an object containing all the custom model names, mapped to a custom_model_data. This will then be evaluated against file 1 in the list to find the corresponding model. Note that this specific variable does not need to exactly correspond to file 2 and 3's names, it is the name however that the plugin expects to receive from its database query, as "picture_url".

### Sound resources
* There are only two files we need to worry about for sounds : 

1. assets/biosignals/sounds.json: This is a file that contains the name and the path of all custom sounds of our plugin.
   ```JSON
   {
       "entity.player.realtimeupdate.test" :
       {
           "replace": "false",
           "sounds": [
               {
                   "name": "biosignals:player/realtimeupdate/test",
                   "volume": 1.0
               }
           ]
       }
   }
   ```

   The root object contains a list of named items, containing information about the sound. This name is what will be send by the server, and what the plugin expects it will receive through the database query.

   "replace" is a boolean defining if the sound is a replacement of one of the game's default sounds,

   "sounds" is an array of objects that will be chosen at random. Each of them contains the parameter "name" which points to a path which has to be an OGG file : in this example, again note the format, which points to : 

   2. assets/biosignals/sounds/player/realtimeupdate/test.ogg: this is the sound file, which has to be in the OGG format.

## 4. server.properties
   * This file in the server's root directory contains crucial settings for the server. A detailed documentation can be found at https://minecraft.fandom.com/wiki/Server.properties, but the parameters important for this plugin are : 
   1. `resource-pack` : this parameter is an URL pointing to a downloadable file that contains the resource pack in ZIP form and needs to be hosted on a web server. e.g. `resource-pack=http://127.0.0.1/resources.zip`. It will be prompted to the players when they log in.
   2. `require-resource-pack` : if this is true, players will be kicked if they decline downloading the resource pack.
   3. `resource-pack-sha1` : this is a [sha1 checksum](https://emn178.github.io/online-tools/sha1_checksum.html) of the resource pack, essentially a condensation of its data that the game can compare it to to make sure it is the exact same file. This needs to be updated every time the resource pack is updated, as if the checksum does not match, the player will be prompted to redownload the resource pack, so it is our main tool to notice the player of an update.

## 5. Adding an image
### 1. Registering the custom model ID
First, in the plugin configuration, **outside of the resource pack**, in plugins/BioSignals-MinecraftLayer/config.json, we need to map a name to a unique number that will serve as an ID for our custom image. This is done by adding an entry in the JSON object "custom_model_data_map". For example :
```JSON
   {
      "config_version": 1,
      "material_override": "BARRIER",
      "custom_model_data_map": {
          "error": 1,
          "an_image": 2,
          "another_image": 3
      }
   }
   ```
**This is the name that will have to be sent by the database server for the image.** We also need to remember the number, which we will call the custom_model_data ID, that we assigned the name to for the next step : 
### 2. Adding the custom model ID to the original item
In the resource pack, open assets/minecraft/models/item/barrier.json ; adding a custom model can be done by adding another object in the "overrides" JSON array. For example : 
```JSON
   "overrides": [
      {
         "predicate":
         {
            "custom_model_data": 1
         },
         "model": "biosignals:item/error"
      },
      {
         "predicate":
         {
            "custom_model_data": 2
         },
         "model": "biosignals:item/an_image"
      },
      {
         "predicate":
         {
            "custom_model_data": 3
         },
         "model": "biosignals:item/another_image"
      }
   ]
   ```
Remember, this custom_model_data number was assigned to a name in the previous step, and will correspond to that name as well.
### 3. Adding the image itself
The image you want to display has to be in PNG format have a height equal to width, and preferably a power of 2 for minimal rendering issues (ex. 64x64, 128x128, 256x256). Place it in the resource pack under `assets/biosignals/textures/item/`, for example `assets/biosignals/textures/item/an_image.png`.

### 4. Making a model file for the image
This has to be a new file under `assets/biosignals/models/item/`, it has to be a json file and have its name correspond to a name in step 2, for example `assets/biosignals/models/item/an_image.json`. . There has to be one of these files for every image. This image has to point to the image added in step 3. For example : 
```JSON
   {
      "parent": "minecraft:item/generated",
      "textures":
      {
         "layer0": "biosignals:item/an_image"
      }
   }
   ```
Replace `an_image` with the name of your image file without its extension.
Move to section 7 for the steps on how to send the updated resources to the players.

## 6. Adding sounds
### 1. Registering a name for our sound
In the resource pack, open the file `assets/biosignals/sounds.json`. This is a file that contains the name and the path of all custom sounds of our plugin. To add a sound, we need a text identifier for it, which has categories that are separated by dots (those are internal for minecraft and some examples can be found [here](https://minecraft.fandom.com/wiki/Sounds.json#Java_Edition_values)). This identifier will point to an object which contains "sounds", an array of sounds chosen at random every time the sound is called. In "name" is a part of the path to the filename for the sound, detailed in step 2. For example :
```JSON
   {
       "entity.player.a_sound" :
       {
           "replace": "false",
           "sounds": [
               {
                   "name": "biosignals:player/a_sound"
               }
           ]
       },
       "entity.player.another_sound" :
       {
           "replace": "false",
           "sounds": [
               {
                   "name": "biosignals:player/another_sound"
               }
           ]
       },
       "entity.player.third_sound" :
       {
           "replace": "false",
           "sounds": [
               {
                   "name": "biosignals:player/third_sound"
               }
           ]
       }
   }
   ```
The data that needs to be send by the server to play the sound is the text identifier, for example `entity.player.another_sound`.

### 2. Adding the sound file
Place the sound file, which has to be in OGG format, in `assets/biosignals/sounds/<path_added_in_previous step>`. For example : 
* `assets/biosignals/sounds/player/a_sound.ogg`
* `assets/biosignals/sounds/player/another_sound.ogg`
* `assets/biosignals/sounds/player/third_sound.ogg`

## 7. Updating the resource pack
Once all the modifications to the files are complete, create a zip archive of the resource pack. Open a command line next to the server executable, and with it execute the program sha1sum.exe that I placed, with argument the resource pack. For example `sha1sum.exe resources.zip`. It will give you a long string that looks like `1f65ddd0d4e3c5ebaca306dd8a140f8a0c109162`, save it, we will call it the checksum.

Upload the resource pack to a web server, accessible to direct download for players.

Open `server.properties` next to the server executable. Locate the property `resource-pack`, set it to the URL to the resource pack that players can download. Locate the property `resource-pack-sha1`, set it to the checksum we got earlier.

Finally, restart the server.