Question: How would I go about running the server using a world I've uploaded that already exists?

"Warning: renaming the save files to something other than the original name will break your world" -woutwoot

SFTP into your Server as steam (recommend using WINSCP)

default world file location: 

/home/steam/.config/unity3d/IronGate/Valheim/worlds/
or
~/.config/unity3d/IronGate/Valheim/worlds/



Copy your saved world information
```sh
/home/steam/Downloads/whateverworldname.db
/home/steam/Downloads/whateverworldname.fwl
```
```sh
ls /home/steam/.config/unity3d/IronGate/Valheim/worlds
```
```sh
cp /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.db /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.dbOLDBAD
cp /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.fwl /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.fwlOLDBAD
```
```sh
rm /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.db
rm /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.fwl
```
```sh
cp /home/steam/Downloads/whateverworldname.db /home/steam/.config/unity3d/IronGate/Valheim/worlds/
cp /home/steam/Downloads/whateverworldname.fwl /home/steam/.config/unity3d/IronGate/Valheim/worlds/
```
Make sure the configuration file reflects the worldname correctly

/home/steam/valheimserver/start_valheim.sh
```sh
./valheim_server.x86_64 -name steam -port 2456 -nographics -batchmode -world whateverworldname -password YourPass
```

start the server
