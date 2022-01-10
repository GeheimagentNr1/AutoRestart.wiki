In this example, we suppose, that you installed the Minecraft server in the directory "*C:\\servers\\Minecraft Server\\*" and use the Minecraft version *1.16.5* and the Forge version *36.2.23*.

First, you create a file named *start.cmd* in the "*C:\\servers\\Minecraft Server\\*" directory.  
Next, you insert the start script into the *start.cmd* file:
```cmd
cd "<Path of your Minecraft server>"
start java -jar forge-<Minecraft version>-<Forge version>.jar
```

In our example with the directory "*C:\\servers\\Minecraft Server\\*", Minecraft version *1.16.5* and Forge version *36.2.23* it would look like this:
```cmd
cd "C:\\servers\\Minecraft Server\\"
start java -jar forge-1.16.5-36.2.23.jar
```

Last, we have to feed the configuration file named **auto_restart-server.toml**. It is located in the *world\\serverconfig* directory in the installation directory of your server. In our example is in the directory "*C:\\servers\\Minecraft Server\\world\\serverconfig*".

## Restart Command Script
This script can be used to run the server once, i.e. if you configured Auto Restart to not use an external restart script.  
You configure "restart_command" as the script with the path, where your start-script is located, i.e "&lt;Path of your Minecraft server&gt;\\\\&lt;Name of your script&gt;.cmd" (All "\\" have to be "\\\\")  
```cmd
cd "<Path of your Minecraft server>"
start java -jar forge-<Minecraft version>-<Forge version>.jar
```

Now we can start configuring the features of the **AutoRestart** mod.  
[[Auto Restart Feature|Simple Instructions: 2 Feature: Auto Restart]]