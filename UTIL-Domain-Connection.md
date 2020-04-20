### Network Setup 
* _nmtui_
* set IP: 10.0.5.15/25
* fill out all networks
* hostname: util-group14
* systemctl restart network
***
### Connect to Domain
* commands below
```
sudo yum install oddjob realmd samba samba-common oddjob-mkhomedir sssd adcli

realm discover group14.local

sudo realm join --user=administrator@group14.local group14.local

Password for administrator@group14.local: (insert)

realm list
```