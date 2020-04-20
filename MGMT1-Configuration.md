### Network Configuration
* sudo vi /etc/netplan.50-cloud-init.yaml
```
network:
    Version: 2
    ethernets:
        ens160:
            dhcp4: false
            addressess:
                - 10.0.5.16/24
            gateway4: 10.0.5.2
            nameservers:
                addressess: [10.0.5.10, 10.0.5.11]
                search: [group14.local]
```
* sudo netplan try
* sudo netplan apply
* sudo systemctl restart systemd-networkd
* verify ip: _ip a_
* sudo hostnamectl set-hostname mgmt2-group14
* sudo vi /etc/hosts
* change hostname
* sudo vi /etc/cloud/cloud.cfg
* _perserve_hostname true_
* hostnamtctl
***
### Ansible
* sudo apt-add-repository ppa:ansible/ansible
* sudo apt-get update
* sudo apt-get install sshpass ansible -y
* sudo apt-get install python-pip python-setuptools -y
* sudo pip install wheel pywinrm pywinrm[kerberos]
* ansible --version
