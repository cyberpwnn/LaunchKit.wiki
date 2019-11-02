Profiles do several awesome things
* Separate those of the PC Master Race and Laptop Peasants
* Activate different [Install](Install) and [Tweaks](Tweaks) entries based on what profile was selected
* Launch the game with different jvm arguments (i.e mem)
* Auto select profiles based on system hardware

```
"profiles": [
        {
            "name": "default",
            "launchArgs": [
                ...
            ],
            "activation": [
               ...
            ]
        },
        
        ...
],
```

### A Profile

```json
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

### Activation Types

* total_system_memory (in MB)
* free_system_memory (in MB)
* used_system_memory (in MB)
* cpu_threads (logical)
* free_space (in MB)
```