# Redundant Domain Controller
### Set up DC2 Network information using `sconfig`
* Computer Name: DC2-Group14
* IP: 10.0.5.11
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* Preferred DNS: 10.0.5.10
* Alternate DNS: 10.0.5.11
### Add active Directory
* `powershell`
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
# From MGMT
### Make DC2 redundant ADDS
* From Server Manager
1. click flag in top right
2. Promote this server to a DC
3. Add a DC to an existing domain
4. Domain `group14.local`
5. Replicate from `DC1-Group14`
6. Install

