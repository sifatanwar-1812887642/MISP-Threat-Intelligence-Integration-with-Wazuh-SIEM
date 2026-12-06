# Wazuh–MISP integration and EICAR validation

## 1. Enable real-time FIM
Create a dedicated monitored directory on the Ubuntu agent. Add the following fragment inside its existing syscheck section in /var/ossec/etc/ossec.conf (replace the example directory path):
```xml
<directories check_all="yes" realtime="yes">/MONITORED_DIRECTORY_PATH</directories>
```
Restart the agent and create a harmless test file. The lab observed Rule 554.

## 2. Create a MISP IOC
Create an event named Wazuh MISP EICAR Test with an md5 attribute:
`44d88612fea8a8f36de82e1278abb02f`.
Enable For Intrusion Detection System (to_ids=1). Generate and securely store an AuthKey.

## 3. Deploy the upstream integration
On the Wazuh manager:
```bash
git clone https://github.com/MISP/wazuh-integration.git
sudo cp wazuh-integration/scripts/custom-misp_file_hashes.py /var/ossec/integrations/
sudo chown root:wazuh /var/ossec/integrations/custom-misp_file_hashes.py
sudo chmod 750 /var/ossec/integrations/custom-misp_file_hashes.py
sudo cp wazuh-integration/rules/misp_file_hashes.xml /var/ossec/etc/rules/
sudo chown root:wazuh /var/ossec/etc/rules/misp_file_hashes.xml
sudo chmod 640 /var/ossec/etc/rules/misp_file_hashes.xml
```

## 4. Configure the manager
Insert the integration fragment inside the manager's ossec_config. Use a trusted TLS certificate and replace the key placeholder locally.
```xml
<integration>
  <name>custom-misp_file_hashes.py</name>
  <hook_url>https://10.0.2.7</hook_url>
  <api_key>YOUR_MISP_AUTH_KEY</api_key>
  <group>syscheck</group>
  <rule_id>554</rule_id>
  <alert_format>json</alert_format>
  <options>{"timeout":10,"retries":3,"debug":true,"push_sightings":true,"sightings_source":"wazuh"}</options>
</integration>
```
Check syntax and restart:
```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

## 5. Test
Use the official EICAR harmless test file in the monitored directory within the isolated lab. The documented workflow triggered Rule 554, performed a MISP hash lookup, returned found=1 and pushed a sighting successfully.
```bash
sudo tail -30 /var/ossec/logs/integrations.log
```
In Wazuh Dashboard, filter `rule.id:100802`. The final match alert was Level 12. The original screenshots on pages 7–8 of the integration report show the alert and enriched fields, including the MISP event UUID, permalink, MD5 and SHA1.

## 6. TLS troubleshooting
The lab encountered SSLCertVerificationError due to a self-signed certificate. The source report documents a temporary verify=False workaround. Do not use that workaround in production; install a trusted CA or valid server certificate instead.

## Attribution
Integration script and rule definitions are from the [official upstream repository](https://github.com/MISP/wazuh-integration).
