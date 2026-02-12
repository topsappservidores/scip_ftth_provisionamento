# ONU Nokia Wi-Fi Telnet

Comandos TL1/CLI para provisionamento de ONU Nokia com Wi-Fi ativado, VLAN local e parâmetros TR-069.

```bash
ENT-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DESC1="[splitUsuario] - [codServico]",DESC2="NOKIA ROUTER",SERNUM=[serial],SWVERPLND=AUTO,OPTICSHIST=ENABLE,DLSW=AUTO,VOIPALLOWED=IPHOST,PLNDCFGFILE1=AUTO,DLCFGFILE1=AUTO;
ED-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]:::::IS;
SET-QOS-INTERFACE::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DSQUEUESHARE=TRUE;
ENT-ONTCARD::ONTCARD-1-1-[portaslotid]-[portaid]-[onuID]-14:::VEIP,1,0::IS;
ENT-LOGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::;
ED-ONTVEIP::ONTVEIP-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::::IS;
SET-QOS-USQUEUE::ONTL2UNIQ-1-1-[portaslotid]-[portaid]-[onuID]-14-1-0::::USBWPROFNAME=HSI_1G_UP;
SET-VLANPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::MAXNUCMACADR=100,CMITMAXNUMMACADDR=1;
ENT-VLANEGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::0,999:L2FWDERSVLAN=0,L2FWDERCVLAN=[portavlan],VLANSCOP=local,PORTTRANSMODE=SINGLETAGGED;
END-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]::::=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.[ssidname]
END-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]::::=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.PreSharedKey.1.[ssidpassword]
END-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]::::=InternetGatewayDevice.LANDevice.1.WLANConfiguration.5.[ssidname]
END-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]::::InternetGatewayDevice.LANDevice.1.WLANConfiguration.5.PreSharedKey.1.[ssidpassword]
```