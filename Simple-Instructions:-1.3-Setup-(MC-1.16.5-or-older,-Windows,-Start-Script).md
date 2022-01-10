In this example, we suppose, that you installed the Minecraft server in the directory "C:\\servers\\Minecraft Server\\".

First you create a file named *start.cmd* in the "C:\\servers\\Minecraft Server\\" directory.

## Restart Command Script
This script can be used to run the server once, i.e. if you configured Auto Restart to not use an external restart script.  
You configure "restart_command" as the script with the path, where your start-script is located, i.e "&lt;Path of your Minecraft server&gt;\\\\&lt;Name of your script&gt;.cmd" (All "\\" have to be "\\\\")  
```cmd
cd "<Path of your Minecraft server>"
start java -jar forge-<Minecraft version>-<Forge version>.jar
```

Now we can start configuring the features of the **AutoRestart** mod.  
[[Auto Restart Feature|Simple Instructions: 2 Feature: Auto Restart]]