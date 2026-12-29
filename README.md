Wazuh Home Security Monitoring Lab

  Project Overview

A hands-on cybersecurity lab designed to practice security monitoring, endpoint detection, log analysis, and threat detection using Wazuh.

  Lab Environment

| Component |            | Configuration |

  Host OS-----------------Windows 11
  
  SIEM--------------------Wazuh 4.14.11
  
  SIEM Server-------------Ubuntu 24.04
  
  Virtualization----------Oracle VirtualBox
  
  Endpoint----------------Windows 11
  
  Endpoint Telemetry------Sysmon
  
  Log Collection----------Windows Event Channels
  

  Implemented Security Capabilities
  
1. Wazuh Deployment
  - Installed and configured Wazuh.
  - Configured Wazuh manager and dashboard.
  - Established Windows endpoint connectivity.

2. Windows Endpoint Monitoring
  - Deployed Wazuh Windows agent.
  - Configured Windows Security and Application event collection.
  - Integrated Sysmon telemetry.

3. Custom PowerShell Detection
  - Created custom detection rules.
  - Monitored suspicious PowerShell download activity.
  - Developed high-confidence download and execution detection.

4. File Integrity Monitoring
  - Configured monitoring of sensitive Windows directories.
  - Detected file modifications.
  - Analyzed file hashes and integrity events.

5. Windows NTFS Auditing
  - Configured Windows File System auditing.
  - Implemented NTFS auditing through SACL permissions.
  - Created custom Wazuh rules for monitored folder access.

  Custom Detection Rules

| Rule ID |     | Detection |

  100100         File integrity monitoring 
  100103         Suspicious PowerShell downloads 
  100104         PowerShell download and execution 
  100105         NTFS audited folder access 
  100106         Sensitive TAX folder access 

  Future Improvements
  
- Additional Windows security detections.
- Linux endpoint monitoring.
- Network traffic monitoring.
- Incident investigation and response exercises.
- MITRE ATT&CK mapping.

  Disclaimer

This project is conducted in a controlled personal lab environment for educational and professional development purposes.
