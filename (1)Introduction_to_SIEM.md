Introductinon to SIEM

ㆍ What is SIEM : SIEM is a Security Information and Event Management system
ㆍ Purpose of learning : How different devices in a network generate logs and 
why it's essential to have a centralized solution to collect these logs.

![Linux/Windows-based Endpoints](image.png)

(The image above shows an example of a simple network that comprises multiple Linux/Windows-based Endpoints, one data server, and one website. )

Each device (log source) generates logs. Log sources can be broadly categorized as:

1. Host-centric log sources: Linux and Windows systems, servers, and endpoints

2. Network-centric log sources: Firewalls, IDS/IPS devices, routers, and VPNs

→ A SIEM collects logs from these devices—either directly or through agents, Syslog, or other log collectors—and centralizes them for searching and correlation. Since devices can generate large volumes of logs every second, manually reviewing and correlating them across sources is impractical. SIEM helps analysts investigate activity more efficiently.

Core SIEM capabilities: Log collection, parsing, and real-time alerting

---------------------------------------------------------------------------------------------------------------------


❓Questions About SIEM Limitations

►SIEM centralizes logs and correlates events to identify potential threats. However:

1. Can a SIEM detect every threat?

   : No. It may miss threats if relevant logs are not collected or if no detection rule exists for the activity.

2. Can a SIEM generate false positives?

    : Yes. Legitimate activity may match suspicious patterns and trigger an alert. Rules should be tuned to the environment, and analysts should investigate alerts.

3. Is a SIEM itself protected from attacks?

    : Not completely. Because it contains sensitive logs and has access to important systems, it should be protected with access controls, multifactor authentication, regular updates, and backups.



►Ways to Address These Limitations
Security operations teams can reduce these risks by:

1. Monitoring log collection, conducting regular checks, and maintaining an incident response plan.

2. Reviewing and improving detection rules regularly.

3. Having analysts investigate alerts rather than treating them as confirmed incidents.

4. Using the SIEM alongside other security tools, such as EDR and firewalls.

As an analyst, it is important to distinguish false positives from genuine threats and to regularly review and improve detection rules.

![Splunk](image-1.png)

 (An example of a dashboard made in Splunk SIEM)

  -These features include integration with threat intelligence feeds, extensive data retention, powerful searching capabilities

