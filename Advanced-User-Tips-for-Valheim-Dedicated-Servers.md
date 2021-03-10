* Terraforming
* Menu shortcut commands


Terraforming your AWS instance:

***


If you wish to terraform your AWS instance please use Falkon's script:
"This repository is to build a Valheim Dedicated Server from Amazon Web Services. We assume you know how to use Amazon Web Services.

Pulling from Ubuntu Server immutable images and a dynamic Valheim Build library created by ZeroBandwidth and associates. Application Build Github."

https://github.com/EGartin/valheim-dedicated-server-aws




***

The menu system now has shortcuts thanks to the input from Lightkiwi

Menu Shortcuts:
_This shortcuts will not ask you for confirmation - beware_

Be sure to still use sudo... unless you know what you are doing and how to fix the issues that might happen

Start Valheim Service
```sh
yes | ./menu.sh start
```
Stop Valheim Service
```sh
yes | ./menu.sh stop
```
Restart Valheim Service
```sh
yes | ./menu.sh restart
```
Update Valheim Service
```sh
./menu.sh update
```
Backup Valheim Service
```sh
yes | ./menu.sh backup
```
Display Valheim Status
```sh
./menu.sh status
```
