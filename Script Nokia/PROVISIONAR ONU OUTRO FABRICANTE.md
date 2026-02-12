# Provisionar ONU Outro Fabricante

Comandos genéricos para provisionamento de ONU de terceiros (não-Nokia) conectada à OLT, configurada como Bridge sem Wi-Fi.

```bash
ENT-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]::::DESC1="[splitUsuario]",DESC2="NOKIA",SERNUM=[serial],SWVERPLND=DISABLED;		
ED-ONT::ONT-1-1-[portaslotid]-[portaid]-[onuID]:::::IS;		
ENT-ONTCARD::ONTCARD-1-1-[portaslotid]-[portaid]-[onuID]-1:::10_100BASET,1,0::IS;		
ENT-LOGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::;		
ED-ONTVEIP::ONTVEIP-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::::IS;		
SET-QOS-USQUEUE::ONTL2UNIQ-1-1-[portaslotid]-[portaid]-[onuID]-1-1-0::::USBWPROFNAME=HSI_1G_UP;		
SET-VLANPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::MAXNUCMACADR=32,CMITMAXNUMMACADDR=1;		
SET-VLANPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::PVIDTAGGINGFLAG=OLT;	
ENT-VLANEGPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::0,[portavlan]:PORTTRANSMODE=UNTAGGED;		
SET-VLANPORT::ONTL2UNI-1-1-[portaslotid]-[portaid]-[onuID]-1-1:::DEFAULTCVLAN=[portavlan];
```