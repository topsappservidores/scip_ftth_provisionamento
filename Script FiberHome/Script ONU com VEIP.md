# Script FiberHome – Script ONU com VEIP

```bash
ADD-ONU::OLTID=[nameolt],PONID=NA-NA-[portaalias]:CTAG::AUTHTYPE=MAC,ONUTYPE=HG260,NAME=[codServico]|[splitUsuario]|[nomeCliente],ONUID=[serial];

CFG-LANPORTVLAN::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial],ONUPORT=NA-NA-NA-1:CTAG::CVLAN=2023,CCOS=0; 

CFG-VEIPSERVICE::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial],ONUPORT=NA-NA-NA-1:CTAG::CVLANID=2023,ServiceId=1,ServiceModelProfile=razecon,ServiceType=DATA;
```
