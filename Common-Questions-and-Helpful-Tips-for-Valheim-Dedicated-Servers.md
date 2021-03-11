#### Table of contents
* [What specs should my server have?](#specs) 
* [How do I update my Valheim Server](#update) 
* [How do players connect to the server](#connect) 
* [How often does the server save?](#save-freq) 
* [Can I force the server to save?](#force-save) 
* [How do I change my server password](#password) 
* [How do I add an admin to my server](#admin) 
* [How do I edit a file](#file-edit) 
* [How do I connect via ssh](#ssh)


## Server Specific Questions

<a name="requirements"></a>
### What specs should my server have?
Below are the spec recommendations:
```sh
Test results from lab environment
* Software: Linux Server distro.
* Minimal Hardware: 1CPU 1GB RAM 4GB Storage (STUFF WILL BREAK but it will start... for how long... results will vary )
* Recommended Hardware: 4CPU+ 16GB RAM 256GB Storage
--------------------------------------------
1-3  players 1 CPU 1GB RAM 4GB Storage    (using cloud services will be hit or miss to keep server running)
2-5  players 2 CPU 4GB    RAM 64GB  Storage 
5-7  players 3 CPU 6GB    RAM 100GB Storage
8-10 players 4 CPU 8-16GB RAM 256GB Storage (16GB RAM+ for larger servers)
Network Connection 5 players 10MBps (up/down) Latency 1-20ms
```

***
<a name="update"></a>
### How do I update my Valheim Server?
The server updates whenever it's started. So you just need to stop & start the server/service.

For a detailed walkthrough on updating your server see the wiki page: [How to Update Your Valheim Server](https://github.com/Nimdy/Dedicated_Valheim_Server_Script/wiki/How-to-Update-Your-Valheim-Server)

***
<a name="connect"></a>
### How do players connect to the server?
v0.145.6 added a "Join IP" button to the community tab in-game. You can now just click that and enter your service IP:PORT

Example: `123.123.123.4:2456` where `123.123.123.4` is your server IP and `2456` is the default server port. If you didn't tinker with this, use 2456.

**To auto-connect to the game:**
Open the Valheim page in steam (game no store) and click the gear icon > properties. On the bottom of the first page you should see **Launch Properties** with an input field. In that field enter:
```
+connect 123.123.123.4:2456
```
Again, `123.123.123.4` should be replaced with your server IP. There's no save button in that window, so just click the X and run the game.

![Screenshot of the Game Properties Tab](https://media.discordapp.net/attachments/775315445178695710/809837193233170502/unknown.png?width=724&height=517)

When you launch the game everything will be the same, just choose your character and the game will automatically try to join the server. 

***
<a name="save-freq"></a>
### How often does the server save?
As of release v0.145.6 the server saves the data **every 20 mins by default**

***
<a name="force-save"></a>
### Can I force the server to save?
According to the patch notes for v0.145.6, any player on the admin list can open the console by hitting `f5` and type in `save` to trigger a world save.

***
<a name="password"></a>
### How do I change my server password?
Edit the `start_valheim.sh` file by using the command below:

`vi /home/steam/valheimserver/start_valheim.sh`

At the end of line 8 you'll see `-password "**XXXXXX**"` replace XXXXXX (your current password) with your new one. 

Save & restart the `valheimserver` service.

***
<a name="admin"></a>
### How do I add an admin to my server?

To add an admin, you need to add the user's steam id to the `adminlist.txt` file located in the `/home/steam/.config/unity3d/IronGate/Valheim` directory

To do this, ssh into the server and use:
```
vi /home/steam/.config/unity3d/IronGate/Valheim/adminlist.txt
```
Add the player's Steam 64 id to the file and save. Restart the `valheimserver.service`


## General information
<a name="file-edit"></a>
### How do I edit a file?

There's numerous ways to edit the files on the server. All of our examples and instructions edit via the terminal editor vi. Below are some basic references if you're unfamiliar with the vi editor. 

* **Edit a file:** `vi /path/to/file.sh`
* **Move within a file:** Arrow keys or press J (down), K (up), H (left), L (right)
* **Insert or remove text within a file:** Press `i` to enter insert mode at your cursor, edit text normally. Hit the `esc` key when finished. 
* **Save a file:** To save a file in vi hit `esc` to insure you're out of edit/insert mode, then type `:w!` and press enter.
* **Exit a file:** To exit, hit `esc` until you're out of edit/insert mode, the type `:q!` to exit.
* **Save & Exit a file:** Same as above, but combine the 2 commands and enter `:wq!` 

***
<a name="ssh"></a>
### How do I connect via ssh?
This is beyond the scope of this project, but you can check out [this guide from DigitalOcean.](https://www.digitalocean.com/docs/droplets/how-to/connect-with-ssh/)

  