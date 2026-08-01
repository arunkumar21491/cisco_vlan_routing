Objective

Allow communication between VLANs.

Procedure
Step 1

Configure trunk port.

interface g0/1

switchport mode trunk
Step 2

Configure Router-on-a-Stick.

interface g0/0

no shutdown

interface g0/0.10

encapsulation dot1Q 10

ip address 192.168.10.1 255.255.255.0

interface g0/0.20

encapsulation dot1Q 20

ip address 192.168.20.1 255.255.255.0
Step 3

Configure PC default gateways.

Verification
show ip interface brief

show interfaces trunk

ping

Expected Result

Devices in different VLANs can communicate.