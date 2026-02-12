# Script FiberHome – 5506-04-F1 WiFi Dtel

```bash
cd onu
set white phy_addr address [serial] password null action add slot [portaslotid] pon [portaid] onu [onuID] type 5506-04-F1
cd lan
set wancfg slot [portaslotid] [portaid] [onuID] index 1 mode internet type route [vlanID] 0 nat enable qos disable dsp pppoe proxy disable [splitUsuario] [senha] null auto entries 6 fe1 fe2 fe3 fe4 ssid1 ssid5
apply wancfg slot [portaslotid] [portaid] [onuID]  
apply wanbind slot [portaslotid] [portaid] [onuID]
cd.
set wancfg slot [portaslotid] [portaid] [onuID] index 1 ip-stack-mode ipv4 ipv6-src-type dhcpv6 prefix-src-type delegate
set wifi_serv_wlan slot [portaslotid] pon [portaid] onu [onuID] serv_no 1 index 1 ssid enable [ssidname] hide disable authmode wpa_psk/wpa2psk encrypt_type aes wpakey [ssidpassword] interval 0 radius_serv ipv4 null port 0 pswd null wep_length 40bit key_index 1 wep_key null null null null wapi_serv_addr 0.0.0.0 0 wifi_connect_num 0
set wifi_serv_cfg slot [portaslotid] pon [portaid] onu [onuID] serv_no 1 wifi enable district brazil channel 2 standard 802.11bgn txpower 28 frequency 2.4ghz freq_bandwidth 20mhz/40mhz
set wifi_serv_wlan slot [portaslotid] pon [portaid] onu [onuID] serv_no 2 index 1 ssid enable [ssidname]-5g hide disable authmode wpa2psk encrypt_type tkipaes wpakey [ssidpassword] interval 0 radius_serv ipv4 null port 0 pswd null wep_length 40bit key_index 1 wep_key null null null nul wapi_serv_addr 0.0.0.0 0 wifi_connect_num 32
set wifi_serv_cfg slot [portaslotid] pon [portaid] onu [onuID] serv_no 2 wifi enable district brazil channel 0 standard 802.11ac txpower 20 frequency 5.8ghz freq_bandwidth 80mhz
```
