## Pack Structure

The pack structure is pretty basic

```json
{
    "identity": {
        Who are you and where am i? Name version desc etc
        ...
    },
    "game": {
        What game version? Forge?
        ...
    },
    "profiles": [
        Configure profiles to activate based on host hardware and available resources
        You can also tweak launch args from here too
        ...
    ],
    "install": [
        What to download, how to install it etc
        ...
    ],
    "tweaks": [
        Great for single line changes in configs that may or may not exist
        ...
    ]
}
```

* [Identity](Identity)
* [Game](Game)
* [Profiles](Profiles)
* [Install](Install)
* [Tweaks](Tweaks)

## Copy Pasta

This config demonstrates almost everything you can do with launchkit. For more specifics on how elements work check the sidebar of pages.

```json
{
    "identity": {
        "name": "The name of this pack",
        "description": "The description of this pack",
        "version": "1"
    },
    "game": {
        "forgeVersion": "14.23.5.2838",
        "minecraftVersion": "1.12.2"
    },
    "profiles": [
        {
            "name": "ultra",
            "launchArgs": [
                "-Xmx4g",
                "-Xms1g",
                "-XX:+UseG1GC",
                "-XX:+UnlockExperimentalVMOptions",
                "-XX:MaxGCPauseMillis=12",
                "-XX:+DisableExplicitGC",
                "-XX:+ParallelRefProcEnabled",
                "-XX:ParallelGCThreads=16",
                "-XX:ConcGCThreads=6",
                "-XX:G1HeapWastePercent=15"
            ],
            "activation": [
                "free_system_memory >= 8000",
                "cpu_threads >= 8"
            ]
        },
        {
            "name": "default",
            "launchArgs": [
                "-Xmx2g",
                "-Xms500m",
                "-XX:+UseG1GC",
                "-XX:+UnlockExperimentalVMOptions",
                "-XX:MaxGCPauseMillis=14",
                "-XX:+DisableExplicitGC",
                "-XX:+ParallelRefProcEnabled",
                "-XX:ParallelGCThreads=8",
                "-XX:ConcGCThreads=5",
                "-XX:G1HeapWastePercent=15"
            ],
            "activation": [
                "free_system_memory >= 4000",
                "cpu_threads >= 4"
            ]
        },
        {
            "name": "potato",
            "launchArgs": [
                "-Xmx1g",
                "-Xms1m",
                "-XX:+UseG1GC",
                "-XX:+UnlockExperimentalVMOptions",
                "-XX:MaxGCPauseMillis=16",
                "-XX:+DisableExplicitGC",
                "-XX:+ParallelRefProcEnabled",
                "-XX:ParallelGCThreads=6",
                "-XX:ConcGCThreads=4",
                "-XX:G1HeapWastePercent=13"
            ]
        }
    ],
    "install": [
        {
            "download": "https://github.com/You/Launcher-Mods/archive/master.zip",
            "location": "mods",
            "type": "zip",
            "hint": "repository"
        },
        {
            "download": "https://github.com/You/Launcher-Mods/archive/master.zip",
            "location": "mods",
            "type": "zip",
            "hint": "repository"
        },
        {
            "download": "https://github.com/You/Launcher-Resourcepacks/raw/master/Ordnance-Alpha.zip",
            "location": "resourcepacks",
            "type": "zip",
            "hint": "resourcepack"
        },
        {
            "download": "https://github.com/You/Launcher-Configs/archive/master.zip",
            "location": "config",
            "type": "zip",
            "hint": "repository"
        },
        {
            "download": "https://optifine.net/adloadx?f=OptiFine_1.12.2_HD_U_E3.jar",
            "hint": "optifine",
            "location": "mods",
            "type": "jar"
        },
        {
            "download": "https://www.curseforge.com/minecraft/mc-mods/dynamic-surroundings/download",
            "location": "mods",
            "type": "jar",
            "activation": "ultra"
        },
        {
            "download": "https://www.curseforge.com/minecraft/texture-packs/unity/download",
            "hint": "resourcepack",
            "location": "resourcepacks",
            "type": "zip"
        }
    ],
    "tweaks": [
        {
            "file": "config/splash.properties",
            "find": "showMemory=true",
            "replace": "showMemory=false"
        }
    ]
}
```