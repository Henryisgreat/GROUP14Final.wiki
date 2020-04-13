# Overview
This is a windows VM with a manager server to set up ADDS through DC1 and DC2.
***
### Network
* IP Address: 10.0.5.5
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* DNS: 10.0.5.10
* Hostname: mgmt1-group14
* join domain
    * User: GROUP14\Administrator
    * Password: (password)
* After restarting, login to the domain not localhost
* install the following features
`Remote Server Administration Tools
    Role Administartion Tools
        AD DS and AD LDS Tools
        DHCP Server Tools
        DNS Sesrver Tools
        File Service Tools `