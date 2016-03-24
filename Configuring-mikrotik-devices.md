1. Reset the device
2. Using winbox or mac-telnet, setup the device with a valid IP, DNS, and default route in your LAN.
3. Configure your inventory file to have the ansible_ssh_host var defined for the hosts you'er configuring, in my case, the line read like this: `r1.sco.memhamwan.net ansible_ssh_host=10.0.7.96`
4. Run the playbook (work in progress)