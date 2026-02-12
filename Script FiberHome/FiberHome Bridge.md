# Script FiberHome – Bridge

```bash
ADD-ONU::OLTID=[nameolt],PONID=NA-NA-[portaalias]:CTAG::AUTHTYPE=MAC,ONUTYPE=AN5506-01-A1,NAME=[usuario],ONUID=[serial];

CFG-LANPORTVLAN::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial],ONUPORT=NA-NA-NA-1:CTAG::CVLAN=[portavlan],CCOS=0; 

CFG-WEBADMINISTRATOR::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial]:CTAG::WEBUSERNAME=[admwebuser],WEBPASSWORD=[admwebpass];

RESET-ONU::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial]:CTAG::;
```
