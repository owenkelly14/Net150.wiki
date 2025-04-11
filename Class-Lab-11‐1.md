In this Lab we learned how to properly configure a VLAN 

PCs on separate VLANS cannot ping each other because we have logically divided them.


![image](https://github.com/user-attachments/assets/9c56ada9-533a-46d2-8da7-01218805972e)


To create a VLAN on a Switch you have to first go the config tab then the VLAN Database. From there you can create a VLAN and assign it a name and number

To configure an interface as a trunk or access port you must go into the switch its connected to then the config tab then the port that the interface is connected to. From there you can choose whether its a trunk or access port. If you choose access you must also specify a VLAN to connect to.