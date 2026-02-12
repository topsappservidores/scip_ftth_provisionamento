# FiberHome Telnet – VEIP Telnet

```bash
cd gpononu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] link [portaid] onu [onuID] type 5506-02-B
cd epononu
cd qinq
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 onuveip 1 33024 [onuvlan0] 65535 33024 65535 65535 33024 65535 65535 0 3 65535 servn null
apply onu [portaslotid] [portaid] [onuID] vlan
```
