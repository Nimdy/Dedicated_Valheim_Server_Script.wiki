**AWS:**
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


**Azure:**
```sh
After creating your Azure VM, shutdown it down HARDCORE, just softly.

* Go to "All resources"

* Click the network card that is assigned to your server.

* Click on "IP Addresses"

* Enable "Public IP address"

* Click on configuration of the public ip address.

* Change the public ip address to static. IP address will be automatically assigned

* Save settings and go back to All resources

* Click on the network security group that is bound to the network card

* Click on inbound security rules

* Add: Any/2456, Any/2457, Any/2458

* Click on outbound security rules

* Add: Any/2456, Any/2457, Any/2458

* Start your vm
```

**Google Cloud Platform:**
 
[![Thumbnail](https://img.youtube.com/vi/aBlI5HzypkI/0.jpg)](https://www.youtube.com/watch?v=aBlI5HzypkI)


**DigitalOcean:**

[![Thumbnail](https://img.youtube.com/vi/0YPLf7Bw5W4/0.jpg)](https://www.youtube.com/watch?v=0YPLf7Bw5W4)

```sh
edit 50-cloud-init.yaml
vi /etc/netplan/50-cloud-init.yaml
remove private IP address on eth0 (might be 10.10.something - do not remove your public IP the same one you use to SSH into the server or access it)
netplan apply
reboot
```

**DigitalOcean Example:**
```sh
    eth0:
        addresses:
        - 12.345.678.9/24                 <---whatever this is leave it alone
        - 10.10.0.7/19                    <---Remove this
        gateway4: 46.101.192.1            <---Do not Touch
        match:                            <---Do not Touch
            macaddress: f6:0b:60:97:61:d5 <---Do not Touch
        nameservers:                      <---Do not Touch
            addresses:                    <---Do not Touch
            - 67.xxx.xx.xx                <---Do not Touch
            - 67.xxx.xx.xx                <---Do not Touch
            search: []                    <---Do not Touch
        set-name: eth0                    <---Do not Touch
    eth1:                                 <---Do not Touch
        addresses:                        <---Do not Touch
        - 10.114.0.9/20                   <---Do not Touch
```