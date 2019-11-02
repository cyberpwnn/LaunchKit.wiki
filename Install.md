Install types are used to add shit to your pack without actually adding it.

### Add a Jar Mod
```json
{
    "download": "https://somewhere/mod.jar",
    "location": "mods",
    "type": "jar"
},
```

### Add a zip of jars
```json
{
    "download": "https://sdf/mods.zip",
    "location": "mods",
    "type": "zip",
    "hint": "extract"
},
```

### Add (download) optifine
Just click the (mirror) link (dont click download just copy url)

```json
{
    "download": "https://optifine.net/adloadx?f=OptiFine_1.12.2_HD_U_E3.jar",
    "hint": "optifine",
    "location": "mods",
    "type": "jar"
}
```

### Add a Resource pack (and configure it to load)
It will be added to the options.txt. You can add multiple, loaded in the order set in json

```json
{
    "download": "https://yourpack/pack.zip",
    "hint": "resourcepack",
    "location": "resourcepacks",
    "type": "zip"
}
```

### Add Stuff to the root directory (.minecraft)
Such as a server.dat file?

```json
{
    "download": "hhttps://something/servers.dat",
    "location": "/",
    "type": "dat"
},
```

### Add a bunch of configs
```json
{
    "download": "https://sdf/cfg.zip",
    "location": "config",
    "type": "zip",
    "hint": "extract"
},
```

### Add a bunch of files from a zip via github
Since github has a nested folder in the archive we need to specify it as a repository

```json
{
    "download": "https://github.com/cyberpwnn/LaunchKit/archive/master.zip",
    "location": "mods",
    "type": "zip",
    "hint": "repository"
},
```