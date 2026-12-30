# Integrating InsecureWeb Threat Intelligence with Wazuh SIEM

Local CDB-list threat intelligence integration in **Wazuh** using **ThreatWinds InsecureWeb** feeds so IP, domain, hostname, MD5, and SHA-256 matching runs in memory without external API calls per event[cite: 21, 22].

- **Author:** Ahmad Butt (`ahmadbuttvu`)[cite: 21]
- **Date:** December 20, 2026[cite: 22, 25]
- **Credit:** Based on the article and guidance of **Muhammad Moiz Uddin Rafay** (Wazuh Ambassador)[cite: 21]
- **Sync Script:** `/opt/update_insecureweb.py` (`chown wazuh:wazuh`, `chmod 750`)[cite: 21, 22]
- **Lists Directory:** `/var/ossec/etc/lists/` (compiled `.cdb` files)[cite: 21, 22]
- **Monitored Test Log:** `/var/log/insecure_web.log`[cite: 23]

## Feed Counts Loaded (Dec 20, 2026)

| Feed | Source Endpoint | Indicators Loaded |
| :--- | :--- | :--- |
| IP | `https://apis.threatwinds.com/api/feeds/v1/download/list/level1/accumulative/ip` | `1,691,318` |
| Domain | `https://apis.threatwinds.com/api/feeds/v1/download/list/level1/accumulative/domain` | `335,284` |
| Hostname | `https://apis.threatwinds.com/api/feeds/v1/download/list/level1/accumulative/hostname` | `380` |
| MD5 | `https://apis.threatwinds.com/api/feeds/v1/download/list/level1/accumulative/md5` | `126,167` |
| SHA-256 | `https://apis.threatwinds.com/api/feeds/v1/download/list/level1/accumulative/sha256` | `8,882`[cite: 21, 22]

## Validation & Key Takeaways

- Verified `99.89.126.104` against `insecureweb-ip`, tested with `wazuh-logtest` and `/var/log/insecure_web.log`, and confirmed **Rule `110001` (Level 12)** alert generation[cite: 25].
- Live alerts require `<localfile>` registration in `ossec.conf` even when `wazuh-logtest` succeeds[cite: 25].
- Use full script paths in `crontab`, and remove test log sources in production before enabling Active Response[cite: 25].
