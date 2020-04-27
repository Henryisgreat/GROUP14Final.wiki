##Overview
* Both are windows server core systems that will be used for a distributed file system and remote software installation.

# Steps
* on both servers use sconfig to assign IP addresses, set names, and join the group14.local domain.
* Set dfs1 to 10.0.5.129 and dfs2 to 10.0.5.130
* **ON MGMT1**
* Add dfs1 and 2 servers to the all servers tab and install file server role on both machines
* 