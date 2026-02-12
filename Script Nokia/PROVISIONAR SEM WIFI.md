# Provisionar sem Wi-Fi

Script para configurar ONU Nokia em modo Router (VEIP), mas sem configuração explícita de parâmetros Wi-Fi neste bloco.

```bash
ENT-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DESC1="[splitUsuario]",DESC2="NOKIA ROUTER,SERNUM=[serial],SWVERPLND=AUTO,OPTICSHIST=ENABLE,PLNDCFGFILE1=AUTO,DLCFGFILE1=AUTO,VOIPALLOWED=VEIP;
ED-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]:::::IS;
SET-QOS-INTERFACE::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DSQUEUESHARE=TRUE;
ENT-ONTCARD::ONTCARD-1-1-[portaslotid]-[portaid]-[onuID]-14:::VEIP,1,0::IS;
ENT-LOGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::;
ED-ONTVEIP::ONTVEIP-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::::IS;
SET-QOS-USQUEUE::ONTL2UNIQ-1-1-[portaslotid]-[portaid]-[onuID]-14-1-0::::USBWPROFNAME=HSI_1G_UP;
SET-VLANPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::MAXNUCMACADR=4,CMITMAXNUMMACADDR=3;
ENT-VLANEGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-14-1:::0,[portavlan]:PORTTRANSMODE=SINGLETAGGED;
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-1::::PARAMNAME=InternetGatewayDevice.WANDevice.1.WANConnectionDevice.1.X_CT-COM_WANGponLinkConfig.VLANIDMark,PARAMVALUE=[portavlan];
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-2::::PARAMNAME=InternetGatewayDevice.WANDevice.1.WANConnectionDevice.1.WANPPPConnection.1.Username,PARAMVALUE="[usuario]";
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-3::::PARAMNAME=InternetGatewayDevice.WANDevice.1.WANConnectionDevice.1.WANPPPConnection.1.Password,PARAMVALUE="[senha]";
```