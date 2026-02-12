# Script Digistar – Bridge

```bash
bridge delete gpon-[portaalias]-[onuID]-[vlanGEM]-[portavlan]
onu delete [portaalias]/[onuID]
onu set [portaalias]/[onuID] [serial]
bridge add gpon-[portaalias] onu [onuID] gem [vlanGEM] gtp 2 vlan [portavlan]
upload onu [portaalias]/[onuID]
onu reboot [portaalias]/[onuID]
```
