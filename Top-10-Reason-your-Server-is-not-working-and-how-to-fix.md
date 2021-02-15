After helping over 300 people setup there servers, here is the top 10 reasons their servers did not work.

1.  Password was less that 5 characters or password match public display name; must be unique and not special characters ( ! @ # $ %..etc)
```sh
Will not work:
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password awesomeserver
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password 1234
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password 123
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password 12
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password 1
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password 1
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AwesomeServer -password (NO FREAKING PASSWORD!!!!)

Will work
./valheim_server.x86_64 -name "My Awesome Server" -port 2456 -nographics -batchmode -world AweWorldServer -password SuperDuperPass
```

2.  Server stats where less than 2 CPU and less than 4 GB RAM ( 100% success for starting on 4CPU / 8GB RAM)
3.  AWS Networking Tab not setup correctly to allow SSH, 2456, 2457, 2458 TCP/UDP in and out
4.  Google Cloud networking not setup correctly.  Not tagging the VM resources with 2456, 2457, 2458 TCP/UDP ingress and egress
5.  Azure not setting up networking correctly. Allowing 2456, 2457, 2458 TCP/UDP ports on firewall
6.  DigitalOcean cannot connect to my server.
__*DigitalOcean private IP and routing fix for Valheim: *__
```sh
edit 50-cloud-init.yaml
vi /etc/netplan/50-cloud-init.yaml
remove private IP address on eth0 (might be 10.10.something - do not remove your public IP the same one you use to SSH into the server or access it)
netplan apply
reboot
```
7.  Valheim Server not showing up in Steam Servers or Valheim Server: This is hit or miss. Do manual connections, it will work.
8.  ---add more when stuff happens---
9.  ---add more when stuff happens---
10. ---add more when stuff happens---


So really it comes down to.... Misconfigurations of the network security policy of your hosting company.  I highly recommend getting SSH to work first. Meaning if you can SSH into your Ubuntu virtual machine, then your networking is configured successfully for SSH.  Which means, all you have to do is copy the rules for SSH and add ports: 2456,2457,2458 TCP/UDP. 

Also make sure you set your passwords correctly. Do not have ' " @ ! within your passwords.... it will break the script. Make sure they are over 5 chars and not the same as your Public Display Name... the server will not start.

Hope this helps!