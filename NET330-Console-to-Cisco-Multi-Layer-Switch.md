## Work through a real switch and connect knowledge from CISO Packet Tracer to a physical switch ##

**Console into Catalyst Switch using Putty**

### Physical Console ###

i. Plug the power cord into outlet and into the back of the switch.

ii. Plug light blue serial console cable into port and into the USB port of your PC.

### Open putty on your PC and go to _Serial_. ###

- Serial Line to connect: COMx (where x is the port given to you in device manager)

- Bits per second: 9600

- Data bits: 8

- Stop bits: 1

- Parity: none

- Flow control: none

**In the Session category select Serial as the connection type and enter COMx.**

**Click open and hit _enter_.**

## Resetting Privileged Mode Password ##

### Reset Switch ###

**Hold the mode button and power on the switch.**

_After roughly 15 seconds you will see an output that discusses the flash filesystem. This means you are in recovery mode._

**When** you are prompted to type, type the following:

i. Enter ```flash_init```  which will mount the flash file system

ii. Once that is completed enter ```dir flash:``` 

iii. In here delete both the config.text and vlan.dat file by entering ```del flash:x ``` where x is the filename.

iv. After completing this enter boot and the switch will boot to the factory state. If prompted for entering 
setup type ```N```

## Clear Current configuration ##

i. Enter ```enable``` to enter privileged mode

ii. Enter ``` write erase ``` which erases the NVRAM file system and removes all files. Confirm when prompted

iii. Enter ```reload``` and enter no if prompted to save the configuration. Confirm if prompted

iv. Say ```no``` if prompted to use setup wizard.

### Show Configuration ###

i. Enter privileged mode and run ```show run```

ii. Look over the default configuration

iii. Change the hostname by entering ```hostname x``` where x = the hostname

iv. Run ```show run``` to see the updated hostname.

