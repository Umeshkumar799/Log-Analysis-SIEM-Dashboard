# Log Analysis and SIEM Dashboard (ELK Stack)

## Overview
A cyber security internship project that collects and analyzes Linux
system logs using Elasticsearch, Logstash and Kibana.

## Environment
- Ubuntu 22.04 LTS (VirtualBox VM)
- ELK Stack 7.17.3
- OpenJDK 11

## Architecture
/var/log/syslog → Logstash → Elasticsearch (9200) → Kibana (5601)

## Steps
1. Updated the system and installed Java.
2. Installed Elasticsearch, Logstash and Kibana.
3. Enabled the services and verified their status.
4. Ingested syslog data into the `syslog` index.
5. Searched and analyzed events in Kibana Discover.
6. Generated a test log entry and confirmed it appeared in Kibana.

## Results
- About 44,000 log events indexed and searchable.
- Test log entry found using a KQL search.

## Screenshots
See the [project report](SECURITY_ANALYSIS_REPORT.pdf).

## Future Improvements
- Brute-force and port-scan detection rules
- Security monitoring dashboard

## Author
Jakkineni Umesh Kumar
[LinkedIn](https://www.linkedin.com/in/umesh-kumar-822ba7297/)
