Question: How would I go about running the server using a world I've uploaded that already exists?

"Warning: renaming the save files to something other than the original name will break your world" -woutwoot

SFTP into your Server as steam (recommend using WINSCP)

*This is based off the my script configurations for initial setup.
*Default user is steam. If your user is different than steam use that username instead for permissions and folder locations
*Default script is start_server.sh | My script is start_valheim.sh - Edit whatever your file is for starting your server.


1. Stop Valheim Server Service
```sh
sudo systemctl stop valheimserver.service
```

2.  Connect to you Ubuntu Server and copy over the two files required for the server to run your saved world.

Recommend putting them into the /home/steam/
```sh
WorldNameFile.db
WorldNameFile.swl
```

3. Navigate to Valheim server world folder location:

Default world file location: 
```sh
/home/steam/.config/unity3d/IronGate/Valheim/worlds/
or
~/.config/unity3d/IronGate/Valheim/worlds/
```

4. Copy your saved world information
```sh
/home/steam/WorldNameFile.db
/home/steam/WorldNameFile.fwl
```

5. Check to see what files already exist
```sh
ls /home/steam/.config/unity3d/IronGate/Valheim/worlds
```

6. Make a backup of the old files
```sh
cp /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.db /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.dbOLDBAD
cp /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.fwl /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.fwlOLDBAD
```

7. Remove old Valheim world data
```sh
rm /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.db
rm /home/steam/.config/unity3d/IronGate/Valheim/worlds/whateverworldname.fwl
```
8. Copy over the world data files you want to run on your Valheim server.
```sh
cp /home/steam/WorldNameFile.db /home/steam/.config/unity3d/IronGate/Valheim/worlds/
cp /home/steam/WorldNameFile.fwl /home/steam/.config/unity3d/IronGate/Valheim/worlds/
```
9. Make sure start_valheim.sh configuration -world "WorldNameFile" and world data files (WorldNameFile.db WorldNameFile.fwl) are the same.
```sh
vi /home/steam/valheimserver/start_valheim.sh

./valheim_server.x86_64 -name "My Valheim Server Public Display" -port 2456 -nographics -batchmode -world "WorldNameFile" -password "MyPassWord"
```
10. Set Steam permissions to WorldNameFile.db WorldNameFile.fwl
```sh
sudo chown steam:steam /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.db 
sudo chown steam:steam /home/steam/.config/unity3d/IronGate/Valheim/worlds/WorldNameFile.fwl 
```

11. Start the Valheim Server service
```sh
sudo systemctl start valheimserver.service
```

12. Check to see if Valheim Server service started
```sh
sudo systemctl status valheimserver.service
```

13. Conduct manual connection to Valheim Server (Currently Server listings in Steam are hit or miss -Known IronGate issue)
```sh
* Open Steam
* Right Click Valheim Game Logo
* Select Properties
* Type in the Launch Options
* +connect IPADDRESS:PORT
* Press X
* Start Valheim
* Select Viking toon to play (game should go strait to Character select screen, not the main menu. If this happens... something is not correct...firewalls...Valheim server did not start correctly.... misconfiguration....)
* Press Start
* Start slaying Necks!!!
```




# Or try:

# Not responsible for their script but it seems to work if you need to rename your world data files! Great job by them!!!

https://geekstrom.de/valheim/fwl/

The .fwl is a binary file containing your Valheim world metadata. If you want to or somehow must rename that file and use it (for example on your dedicated server) you run into problems. You will probably spawn in a new generated world, which looks like your old one, but without your progress like buildings, chests, dungeons, etc.. Even some commercial server providers don't get this renaming right, and you run into problems with some of them too.

To save you from all that hassle, use this site to quickly rename your Valheim world without corrupting your world files. Nothing of your .fwl is stored on this server.

After you get your new .fwl file, just rename your .db filename and copy it together with your new .fwl into your worlds directory.

Your world files are located at:

windows: C:\Users\%username%\AppData\LocalLow\IronGate\Valheim\worlds

linux: ~/.config/unity3d/IronGate/Valheim/worlds

Enjoy the awesome game and have fun playing Valheim!