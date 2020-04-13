
* Set up DC02 Network information using `sconfig`

* DC02 Primary DNS: 10.0.5.5
* DC02 Alternate DNS: 10.0.5.6
* Select Add Roles and Features.

* Select the MGMT01 server.

* Select and install the DNS Management Tools feature.

* Add DC01 and DC02 in the server finder to add to the mgmt box.

* Make the Domain on DC01 using the commands:

* Add-WindowsFeature AD-Domain-Services(Installs ADDS)
* Install-ADDSForest -DomainName group11.local -InstallDNS
* Go through the options and run this through
* This sets DC01 as the Domain Controller
* Add DNS Management tools to MGMT01.

* Install the Remote Server Administration Tools feature on MGMT01.