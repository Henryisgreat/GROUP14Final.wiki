# Domainn Control 1
### Set up DC1 Network `sconfig`
* Computer Name: DC1-group14
* IP: 10.0.5.10
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* Preferred DNS: 10.0.5.10
***
### Active Directory
* cd.. out of all directories
* _cd \Windows\System32\en-US_
* _powershell_
* _Install-WindowsFeature AD-Domain-Services -IncludeManagementtools_
* _Install-ADDSForest -DomainName group14.local_
* test: _whoami_ (group14\adiminstrator)
* Run [Script for dns](https://raw.githubusercontent.com/Henryisgreat/GROUP14Final/master/DNSPTRscript.ps1)