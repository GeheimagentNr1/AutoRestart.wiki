TODO: Script ändern

## Restart Command Script
This script can be used to run the server once, i.e. if you configured Auto Restart to not use an external restart script.  
You configure "restart_command" as the script with the path, where your start-script is located, i.e "&lt;Path of your Minecraft server&gt;/&lt;Name of your script&gt;.sh"  
```sh
bash -c 'cd <Path of your Minecraft server>; screen -d -m -S <Name of your Screen, i.e. your folders name without spaces> java -jar forge-<Minecraft version>-<Forge version>.jar'
```