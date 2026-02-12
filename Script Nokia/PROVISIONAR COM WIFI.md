# Provisionar com Wi-Fi

Script completo para configurar ONU Nokia em modo Router com Wi-Fi, definindo SSID, senha, VLAN de WAN e credenciais PPP.

```bash
ENT-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DESC1="[splitUsuario]",DESC2="NOKIA ROUTER",SERNUM=[serial],SWVERPLND=DISABLED,OPTICSHIST=ENABLE,PLNDCFGFILE1=AUTO,DLCFGFILE1=AUTO,VOIPALLOWED=VEIP;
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
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-4::::PARAMNAME=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID,PARAMVALUE="[ssidname]";
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-5::::PARAMNAME=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.PreSharedKey.1.PreSharedKey,PARAMVALUE="[ssidpassword]";
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-6::::PARAMNAME=InternetGatewayDevice.LANDevice.1.WLANConfiguration.5.SSID,PARAMVALUE="[ssidname]";
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-7::::PARAMNAME=InternetGatewayDevice.LANDevice.1.WLANConfiguration.5.PreSharedKey.1.PreSharedKey,PARAMVALUE="[ssidpassword]";
ENT-HGUTR069-SPARAM::HGUTR069SPARAM-1-1-[portaslotid]-[portaid]-[onuID]-9::::PARAMNAME=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.X_ASB_COM_BannedNumbers,PARAMVALUE="12,13";
```