Lab Simulation Report on Wazuh SOC Implementation

Prepared by: Dhrumit Asari
Date: 20 September 2025

Table of Contents

Introduction

Environment Setup

Experiment: Rule Creation and Testing

Results and Observations

Conclusion

1. Introduction

This report documents a lab simulation focusing on the deployment and use of the Wazuh Security Operations Center (SOC).
The main objective was to explore:

Log collection from endpoints (Windows 11 and Ubuntu).

Threat detection using Wazuh rules.

Alert management and visualization using the Wazuh dashboard.

This exercise demonstrates how an open-source SIEM solution can provide visibility into system activity and adversarial behavior in a controlled lab environment.

2. Environment Setup

The lab environment was carefully structured to simulate a SOC workflow.

Tools & Components

Wazuh Manager: Installed on a dedicated server for centralized monitoring.

Wazuh Agents: Deployed on:

Windows 11 endpoint

Ubuntu endpoint

Wazuh Dashboard: Used to visualize logs, detect threats, and manage alerts.

Network Topology (Illustration)
+-------------------+       +-------------------+       +-------------------+
|   Windows 11 PC   | --->  |                   | <---  |    Ubuntu PC      |
|  (Wazuh Agent)    |       |   Wazuh Manager   |       |  (Wazuh Agent)    |
+-------------------+       |   + Dashboard     |       +-------------------+
                            +-------------------+
                                      ^
                                      |
                              +-------------------+
                              |   Kali Linux      |
                              | (Attack Machine)  |
                              +-------------------+

3. Experiment: Rule Creation and Testing

The experiment focused on designing and validating Wazuh rules to detect malicious activity.

Custom Wazuh Rules were created to track suspicious system activity.

Agents forwarded logs from endpoints to the Wazuh Manager.

The Dashboard was used to visualize and verify the alerts triggered.

Attack Simulation

An attack was launched using a Kali Linux machine, targeting the Windows and Ubuntu endpoints.

The simulated attack involved a Denial of Service (DoS) flood designed to consume RAM and network bandwidth.

Wazuh captured and flagged unusual traffic and abnormal system resource usage.

4. Results and Observations

Detection:
The Wazuh rules successfully triggered alerts during the attack.

Dashboard View:
Alerts displayed the source IP (attacker), target system, and type of abnormal activity.

Attribution:
The logs clearly identified the adversary (Kali Linux device) and mapped the attack to its originating location.

Effectiveness:
This validated Wazuh’s ability to detect adversarial actions in real-time across both Windows and Linux systems.

5. Conclusion

The lab simulation provided hands-on experience with the Wazuh SOC environment, specifically focusing on:

Rules: Custom detection of adversarial activity.

Agents: Endpoint monitoring and log forwarding.

Dashboard: Real-time alerting and event visualization.

This exercise demonstrated the potential of open-source SIEM platforms like Wazuh in security monitoring, adversarial detection, and SOC workflows.

Future work could extend the setup by integrating Sysmon for Windows, Suricata for network traffic analysis, and Splunk/ELK for log correlation.
