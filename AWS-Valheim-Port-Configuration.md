1. Configure Networking
```sh
* Once Ubuntu is up and ready, select it, and click the Networking tab. 
```
2. Networking tab, add firewall rule to allow ports 2456-2458.  (this will be all three ports)
```sh
* Open port 2456-2458 to enable Valheim clients access to the server.
```
```sh
* Application: (Custom)
* Protocol: TCP/UDP
* Port Range: 2456-2458 
```
3. Also ensure SSH is added as well.
```sh
* Application: SSH
* Protocol: TCP (default)
* Port Range: 22 (default)
```
