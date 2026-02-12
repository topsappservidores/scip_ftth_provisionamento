# Script V-SOL

```bash
interface gpon 0/[portaid]
onu add [onuID] profile default sn [serial]
onu [onuID] profile line name PON_0[portaid]
onu [onuID] profile srv name SERVICE_01


interface gpon 0/[portaid]
onu add [onuID] profile default sn [serial]
onu [onuID] profile line name PON_0[portaid]
onu [onuID] profile srv name SERVICE_ROUTER

interface epon 0/[portaid]
onu mac-auth add [serial]
onu [onuID] description [splitUsuario]
onu [onuID] pri wan_adv add route
onu [onuID] pri wan_adv index 1 route mode internet mtu 1492 
onu [onuID] pri wan_adv index 1 route ipv4 pppoe proxy disable user [splitUsuario] pwd [senha] mode auto nat enable 
onu [onuID] pri wan_adv commit
exit
```
