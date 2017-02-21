Config below need to put into `wpa_supplicant.conf`  
For connect to Enterprise WiFi netwotk

```
[connection]
id=SSID
type=wifi

[wifi]
ssid=Actinet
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