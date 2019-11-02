You can make changes to config files easily

```json
"tweaks": [
    {
        "file": "config/optionsof.txt",
        "find": "ofSmoothFps:",
        "replace": "ofSmoothFps:true",
        "addIfMissing": true
    },
    {
        "file": "config/optionsshaders.txt",
        "find": "handDepthMul=",
        "replace": "handDepthMul=0.125",
        "addIfMissing": true
    }
]
```