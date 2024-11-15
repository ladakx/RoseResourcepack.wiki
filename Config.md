```yaml
lang: "en"
loadDefaultFiles: true

# Open port on the server on which the resourcepack will be located.
# The port must be open and not occupied by other programs.
# it cannot be the same as the server port (25565 for example).
port: 8085
# Your server IP. Example: 141.148.166.48 NOT localhost/127.0.0.1
# The plugin can automatically fetch it. If the plugin failed to
# get the IP address of the server, enter it manually.
#ip: "127.0.0.1"

# The list of resource packs that players will join with.
joinPacks:
  - main

# Whether to reset the resourcepack to the player when leaving the server
resetPackOnLeave: true

# List of resourcepacks
packs:
  main:
    # Enables hash checking for the pack.
    enableHash: true
    # Protects the pack to prevent unauthorized modifications.
    protect: true
    # Whether to replace the conflicting files
    replaceDuplicate: false
    # Message displayed to the player when they are prompted to download the resource pack.
    prompt: "Please download the resource pack!"
    # Indicates whether this pack is required for players.
    required: true
    # List of connected packs that will be included with the main pack.
    connectedPacks:
      BetterHUD:
        # Path to the ZIP file or Folder for the resource pack.
        path: "BetterHud/build.zip"
        # Enable/Disable the use of absolute paths
        absolutePath: false
        # Files or directories to skip when including this pack.
        skipFiles:
          - assets/minecraft/textures/gui/
      BackpackPlus:
        path: "/home/user/server/plugins/BackpackPlus/resourcepack.zip"
        absolutePath: true
        skipFiles: []
      EliteMobs:
        #path: "EliteMobs/exports/elitemobs_resource_pack.zip"
        #absolutePath: false
        # URL for downloading a ZIP archive from the Internet
        url: http://123.123.123.123/addon.zip
        # Timeout connection and read
        timeout:
          read: 180
          timeout: 180
        skipFiles: []
      Oraxen:
        path: "Oraxen/pack/pack.zip"
        absolutePath: false
        skipFiles: []
      ItemsAdder:
        path: "ItemsAdder/output/generated.zip"
        absolutePath: false
        skipFiles: []
      ModelEngine:
        path: "ModelEngine/resource pack.zip"
        absolutePath: false
        skipFiles: []

  low_quality:
    # Enables hash checking for the low quality pack.
    enableHash: true

  - "zip"  # Ignore zip files
  - "txt"  # Ignore text files
  - "yml"  # Ignore YAML files
  - "json1"  # Ignore JSON files with 'json1' extension
```

### Lang
Language selection, available languages in the plugin: Ukrainian (ua), English (en), Russian (ru)


### LoadDefaultFiles
Loading default files


### Port
Any open and unused port on your server that will be used to host the resource pack


### IP
The plugin itself determines the IP address of the server on which it is running. But if the plugin cannot do this, help it by manually entering the IP address.


### JoinPacks
A list of resourcepacks that will be sent to the user when he enters the game.


### ResetPackOnLeave
Resets the installed resource packs when the player leaves the server.


# Packs
```yaml
packs:
  main:
    # Enables hash for the pack.
    enableHash: true
    # Protects the pack to prevent unauthorized modifications.
    protect: true
    # Whether to replace the conflicting files
    replaceDuplicate: false
    # Message displayed to the player when they are prompted to download the resource pack.
    prompt: "Please download the resource pack!"
    # Indicates whether this pack is required for players.
    required: true
    # List of connected packs that will be included with the main pack.
    connectedPacks:
      BetterHUD:
        # Path to the ZIP file or Folder for the resource pack.
        path: "BetterHud/build.zip"
        # Enable/Disable the use of absolute paths
        absolutePath: false
        # Files or directories to skip when including this pack.
        skipFiles:
          - assets/minecraft/textures/gui/
      BackpackPlus:
        path: "/home/user/server/plugins/BackpackPlus/resourcepack.zip"
        absolutePath: true
        skipFiles: []
      EliteMobs:
        #path: "EliteMobs/exports/elitemobs_resource_pack.zip"
        #absolutePath: false
        # URL for downloading a ZIP archive from the Internet
        url: http://123.123.123.123/addon.zip
        # Timeout connection and read
        timeout:
          read: 180
          timeout: 180
        skipFiles: []

```

### Enable Hash
Enables or disables the use of a hash in a resourcespack. It is not recommended to turn this off as it will make it problematic for the client to update the resourcespack afterwards

### Protect
Breaks the resourcespack archive so that it cannot be read by winrar. This is a rudimentary protection and resourcepack can never be fully protected from stealing. 

### ReplaceDuplicate
This setting is related to connectedPacks. It determines whether to replace conflicting files or not.

### Prompt
Message displayed to the player when they are prompted to download the resource pack.
Only works with minecraft version 1.18.1 or higher_

### Required
Indicates whether this pack is required for players.
Only works with minecraft version 1.18.1 or higher

## Connected Packs
Resourcespacks that will be added to the final archive

### Path
Path to the ZIP file or Folder for the resource pack.

### Absolute Path
Absolute path means that you specify the full path to a file or folder. If it is not used, the parent folder will always be the Plugins folder.

Let's consider the situation. You have a dedicated virtual server on which you have created several servers in one directory
```/home/user/server1/```
```/home/user/server2/```
So, using absolute path you will be able to specify the path to a file that is located on another server. For example
```/home/user/server2/Plugins/BetterHud/pack.zip```

### URL
Ability to download resourcepack from the web site. For this to work you must provide a direct link. Например https://123.123.123.123/main.zip. Using this disables loading the resourcepack from the disk on the path

### Timeout
The time to wait for a response from the server where the resourcepack is located. It may take a few minutes for your server to connect to download the resourcepack.

### Skip Files
Files or folders that will be skipped

## Ignore Files
List of file types to ignore when processing packs.
