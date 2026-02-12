# FiberHome Telnet – AN5506-01-A1 Router

```bash
cd onu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] pon [portaid] onu [onuID] type 5506-01-A1
cd lan
set wancfg slot [portaslotid] [portaid] [onuID] index 1 mode internet type route [portavlan] 0 nat enable qos disable dsp pppoe proxy disable [usuario] [senha] null auto entries 1 fe1
set wancfg slot [portaslotid] [portaid] [onuID] index 1 ip-stack-mode ipv4 ipv6-src-type dhcpv6 prefix-src-type delegate
set wanbind slot [portaslotid] [portaid] [onuID] index 1 entries 1 fe1
apply wancfg slot [portaslotid] [portaid] [onuID]
apply wanbind slot [portaslotid] [portaid] [onuID]
apply onu [portaslotid] [portaid] [onuID] vlan
cd .
apply port_ps_mode_cfg slot [portaslotid] pon [portaid] onu [onuID]
set web_cfg_mng slot [portaslotid] pon [portaid] onu [onuID] index 1 web_user admin web_password null group admin
apply web_cfg_mng slot [portaslotid] pon [portaid] onu [onuID]
```
