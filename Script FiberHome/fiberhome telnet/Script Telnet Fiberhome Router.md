# FiberHome Telnet – Script Router

```bash
cd gpononu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] link [portaid] onu [onuID] type 5506-02-b
cd epononu
cd qinq
set wancfg slot [portaslotid] [portaid] [onuID] index 1 mode internet type route [portavlan] 0 nat enable qos disable dsp pppoe proxy disable [usuario] [senha] null auto active enable
set wanbind slot [portaslotid] [portaid] [onuID] index 1 entries 2 fe1 fe2 fe3 fe4
apply wancfg slot [portaslotid] [portaid] [onuID]  
apply wanbind slot [portaslotid] [portaid] [onuID]
cd gpononu
set web_cfg_mng slot [portaslotid] link [portaid] onu [onuID] index 1 web_user admin web_password 102030 group admin
apply web_cfg_mng slot [portaslotid] link [portaid] onu [onuID]
```
