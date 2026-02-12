# Exemplos ZTE F6xx

## ZTE F601 - BRIDGE

```bash
conf t
!
interface gpon_olt-1/[portaslotid]/[portaid]
onu [onuID] type F601 sn [serial]
bind-onu [onuID] profile line BRIDGE-VLAN558
bind-onu [onuID] profile service BRIDGE-VLAN558
!
interface vport-1/[portaslotid]/[portaid].[onuID]:[onuID]
service-port [servicoPortaID] user-vlan 558 vlan 558
!
interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
name [usuario]
!
pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
service 1 gemport 1 vlan 558
vlan port eth_0/1 mode tag vlan 558
!
end
write
```

## ZTE F670 - BRIDGE

```bash
conf t
!
interface gpon_olt-1/[portaslotid]/[portaid]
onu [onuID] type F670L sn [serial]
bind-onu [onuID] profile line ROUTER-VLAN558
!
interface vport-1/[portaslotid]/[portaid].[onuID]:[onuID]
service-port [servicoPortaID] user-vlan 558 vlan 558
!
interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
name [usuario]
!
pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
service 1 gemport 1 vlan 558
vlan port eth_0/1 mode tag vlan 558
security-mgmt 1 state enable mode forward protocol web
firewall enable
wan-ip ipv4 mode pppoe username [usuario] password [senha] vlan-profile 558
ssid auth wpa wifi_0/1 encrypt aes key [ssidpassword]
ssid auth wpa wifi_0/5 encrypt aes key  [ssidpassword]
ssid ctrl wifi_0/1 name [ssidname] user-isolation disable
ssid ctrl wifi_0/5 name [ssidname] user-isolation disable
!
end
write
```

## ZTE F680 - BRIDGE

```bash
conf t
!
interface gpon_olt-1/[portaslotid]/[portaid]
onu [onuID] type F680 sn [serial]
bind-onu [onuID] profile line ROUTER-VLAN558
!
interface vport-1/[portaslotid]/[portaid].[onuID]:[onuID]
service-port [servicoPortaID] user-vlan 558 vlan 558
!
interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
name [usuario]
!
pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
service 1 gemport 1 vlan 558
vlan port eth_0/1 mode tag vlan 558
security-mgmt 1 state enable mode forward protocol web
firewall enable
wan-ip ipv4 mode pppoe username [usuario] password [senha] vlan-profile 558
ssid auth wpa wifi_0/1 encrypt aes key [ssidpassword]
ssid auth wpa wifi_0/5 encrypt aes key  [ssidpassword]
ssid ctrl wifi_0/1 name [ssidname] user-isolation disable
ssid ctrl wifi_0/5 name [ssidname] user-isolation disable
!
end
write
```
