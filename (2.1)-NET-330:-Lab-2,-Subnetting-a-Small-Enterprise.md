**NOTE: Pay attention to the current menu. the current menu can be seen from the command prompt, in the parenthesis before the command. Before each command, make sure you are in the correct menu.** 

# Adding VLAN's to the database:
- Click on switch/router and go to "config" tab. VLAN database is under the header "switching"
- Enter an unused VLAN number and name it. 
- Perform above tasks on every switch/router necessary.

## Commands to add VLANS's to the database are as follows: ##

```
(config)#vlan "number of VLAN"
 
(config-vlan)#name "name of VLAN"
```

_**Check to ensure addition of VLAN to database.**_


# Assign VLAN's on multiple specific ports: #
```
(config)interface range FastEthernet 0/x-y 
(config-if-range)switchport access vlan x 
```


_**READ: If Core or Gateway Switches are involved, make sure to add the VLAN numbers in the database of those switches**_

## Configure End Devices: ##
- make sure End Devices have IP's in the correct VLAN range
- make sure netmask and gateway are correct


### _**Cable end devices to switches using copper cables.**_


# Configuring Fast Ethernet ports as either Trunk, or Access #

Click on the switch you want the ports configured on. Go to config, then choose which ethernet to configure. Click on access, and change it to trunk. You can also set which VLAN the port is assigned to in this menu. 

# Connecting VLANS: #

_**NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan**_

_Enable Routing on the Gateway switch:_ 
```
(config)ip routing
```
_Go into VLAN config mode:_
```
(config)interface vlan x (x = VLAN number you want to configure)
```
_Assign the router addresses to each VLAN_
```
(config-if)ip address "router address" "subnet"
```

## Cabling: ##
- copper cables for switch to end devices
- Cross-over cables for switch to Core switch/routers







