# Configuring DHCP Server #

### Add and Turn on DHCP ###

_i_. Start by creating or adding a **server** to your packet tracer environment. 

_ii_. Click on that server, and under the _"services"_ tab find the DHCP service. 

_iii_. Enable the service by switching it from off to on in the upper right and corner. It would be wise to name this server DHCP Server.  

## Server Pool ##

_i_. The table down below with "serverpool" is where we will create a pool for each VLAN and enter the correct information for each

### Editing the Server Pool ###

- Leave serverpool as it is, that is the default VLAN 1 and _**cannot be changed**_ 

- Enter one of your VLAN names in the space provided, yes put it where it says Server Pool. 

- Also enter the _**VLAN number**_, _**default gateway**_, an address in which you want being the_** first handed out**_, and the _**subnet of that IP address**_. 

- Enter the maximum number of users as a little over the amount of users that was laid out in the network requirements **(10 or 20 over)**. 

- Leave TFT Server and WLC Address as 0.0.0.0 

**IMPORTANT:** Click the add button NOT the save button. 

_i_. **Do the above steps for every VLAN in the network.** 

## TEST ##

_i_. You should be able to test DHCP by connecting a PC directly to the core switch on VLAN 1 (is will be vlan 1 by default). 

_ii_. The PC should be able to receive an IP from DHCP VLAN 1, so it should be the IP range of the address you set as VLAN 1. 

## Configure Relay ##

_i_. **We need to tell the router what the IP address of our DHCP server is so it can forward the VLAN addresses.** 

_ii_. On **every switch/router**, go into the **CLI** for **every VLAN** in that zone. config:```interface vlan 1```

### IP Helper Address ###

_i_. Use **ip helper-address** to provide the DHCP server address. ```ip helper-address x.x.x.x```

_ii_. Remember to do this command **for each VLAN** so after running IP Helper, use ```exit``` then ```interface vlan x``` to switch vlans!!!

  _iii_. Devices in each VLAN range should now get appropriate DHCP address, and should be able to ping corresponding subnets. 




