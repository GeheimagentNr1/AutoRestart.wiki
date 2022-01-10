TODO

\## Restart Command Script  
This script can be used to run the server once, i.e. if you configured Auto Restart to not use an external restart script.    
You configure "restart\_command" as the script with the path, where your start-script is located, i.e "\<Path of your Minecraft server>\\\\\\\\\<Name of your script>.cmd" (All "\\\\" have to be "\\\\\\\\")    
\`\`\`cmd  
cd "\<Path of your Minecraft server>"  
start java -jar forge-\<Minecraft version>-\<Forge version>.jar  
\`\`\`