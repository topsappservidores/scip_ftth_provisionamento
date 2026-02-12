# RP1200 Telnet – VEIP

```bash
cd onu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] pon [portaid] onu [onuID] type HG260
cd lan
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 onuveip 1 33024 [portavlan] 65535 33024 65535 65535 33024 65535 65535 0 2 65535 servn null service_type 1
apply onu [portaslotid] [portaid] [onuID] vlan
```
