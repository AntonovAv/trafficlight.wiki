Without wifi possible to connect to board via LAN or via debug UART  

```
 ____________
|
| gnd rx tx
| o o o 
|______
|      |
| LAN  |
|______|
|______
|_ USB_|

```

![schematics](http://chiptron.petus.cz/OrangePi_Zero_shield_expansion_board/OrangePi_Zero_Pinout_header.jpg)

Config below need to put into new file with `name =  ``wpa_supplicant.conf`  
For connect to Enterprise WiFi netwotk  

1. Open `nmtui` and create new wifi connection with `NAME` (select _auto connect_)  
2. go to /etc/NetworkManager/system-connections/  
3. edit `NAME` file as below    

```
[connection]
id=NAME
uuid=<uuid>
type=wifi

[wifi]
ssid=SSID
mode=infrastructure
mac-address=<mac>

[802-11-wireless-security]
key-mgmt=wpa-eap
auth-alg=open

[802-1x]
eap=peap;
identity=useranme
password=password
phase2-auth=mschapv2

[ipv4]
method=auto

[ipv6]
method=auto
```