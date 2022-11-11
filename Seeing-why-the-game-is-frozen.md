# Linux

In Terminal:
1. `ps -ef | grep ClassiCube` - to find PID / process ID of ClassiCube (first number in an output line)
2. `sudo eu-stack -id -p [PID]` - to print stacktrace for that process

# Windows

1. Get process hacker https://processhacker.sourceforge.io/ 
2. Double click the **second / child** ClassiCube.exe in processes list 
3. Go to Threads tab 
4. Double click first line in list to get the stacktrace

It should end up looking similar to this (when the game is frozen):
![image](https://user-images.githubusercontent.com/6509348/200553436-1fa1a3e3-2fe7-4ee9-9753-d1f163918381.png)