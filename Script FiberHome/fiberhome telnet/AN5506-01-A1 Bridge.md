# FiberHome Telnet – AN5506-01-A1 Bridge

```bash
cd onu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] pon [portaid] onu [onuID] type 5506-01-A1
cd lan
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service number 1
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service 1 vlan_mode tag 0 33024 [vlanID]
apply onu [portaslotid] [portaid] [onuID] vlan
cd .
set web_cfg_mng slot [portaslotid] pon [portaid] onu [onuID] index 1 web_user admin web_password virtualnet group admin
apply web_cfg_mng slot [portaslotid] pon [portaid] onu [onuID]
```
