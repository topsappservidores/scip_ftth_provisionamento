# Script Intelbras – Bridge

```bash
onu set gpon [portaid] onu [onuID] id [serNumID] meprof intelbras-110g
bridge add gpon [portaid] onu [onuID] downlink vlan [portavlan] tagged eth 1

onu set gpon [portaid] onu [onuID] id [serNumID] meprof intelbras-110
bridge add gpon [portaid] onu [onuID] downlink vlan 4001 tagged eth 1 uni-vlan 4001
onu description add gpon [portaid] onu [onuID] text [nomeCliente]
```
