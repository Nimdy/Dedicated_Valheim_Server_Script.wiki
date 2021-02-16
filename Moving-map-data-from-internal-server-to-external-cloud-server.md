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



Or try:
# Not responsible for their script but it seems to work so far! Great job by them!!!

https://geekstrom.de/valheim/fwl/

The .fwl is a binary file containing your Valheim world metadata. If you want to or somehow must rename that file and use it (for example on your dedicated server) you run into problems. You will probably spawn in a new generated world, which looks like your old one, but without your progress like buildings, chests, dungeons, etc.. Even some commercial server providers don't get this renaming right, and you run into problems with some of them too.

To save you from all that hassle, use this site to quickly rename your Valheim world without corrupting your world files. Nothing of your .fwl is stored on this server.

After you get your new .fwl file, just rename your .db filename and copy it together with your new .fwl into your worlds directory.

Your world files are located at:

windows: C:\Users\%username%\AppData\LocalLow\IronGate\Valheim\worlds

linux: ~/.config/unity3d/IronGate/Valheim/worlds

Enjoy the awesome game and have fun playing Valheim!