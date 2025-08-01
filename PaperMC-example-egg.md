```
"papermc": {
    "install": {
        "dependency_installs": [
            [
                "wget https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.8%2B9/OpenJDK21U-jdk_x64_linux_hotspot_21.0.8_9.tar.gz",
                "tar -xzf OpenJDK21U-jdk_x64_linux_hotspot_21.0.8_9.tar.gz",
                "rm OpenJDK21U-jdk_x64_linux_hotspot_21.0.8_9.tar.gz",
                "mv jdk-21.0.8+9 java",
                "chmod u+x java/bin/java"
            ]
        ],
        "egg_installs": [
            [
                "wget https://fill-data.papermc.io/v1/objects/9457d1279efcc2094e818cacb2f17670d9479e5f6b4ea2517eb93a6a3face51f/paper-1.21.8-11.jar",
                "mv paper-1.21.8-11.jar server.jar"
            ]
        ]
    },
    "running": {
        "start_command": "./java/bin/java -jar server.jar nogui",
        "running_text": "s)! For help, type \"help\""
    },
    "version": "1.0.0",
    "upstream": null
}
```