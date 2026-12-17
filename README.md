# Security Operations Center (SOC) Homelab

**Status — Operational | December 2026**

I designed and built a virtualized SOC environment to develop my skills in security operations, incident response, detection engineering, and infrastructure administration.

The lab is fully operational and serves as my primary environment for hands-on cybersecurity training. I use it to investigate alerts, validate detection rules, troubleshoot integrations, and develop incident response procedures.

## Architecture

The environment runs across two physical Proxmox hosts, separating core infrastructure from security operations. This allows me to maintain essential network services while bringing the SOC environment online as needed.

Network segmentation, centralized logging, certificate management, and automated backups are incorporated into the design.

| Technology | Purpose |
|---|---|
| Proxmox VE | Virtualization and infrastructure management |
| pfSense | Firewall, routing, and network segmentation |
| Pi-hole | Internal DNS and filtering |
| Security Onion | Network security monitoring and threat hunting |
| Elasticsearch / Kibana | Log analysis, visualization, and detection engineering |
| Wazuh | Endpoint monitoring and file integrity monitoring |
| DFIR-IRIS | Alert triage, case management, and incident documentation |
| Cortex | Automated observable analysis and enrichment |
| MISP | Threat intelligence management and indicator correlation |
| Python / PowerShell | Integration development and infrastructure automation |

## Security Operations and Integration Testing

A significant portion of this project involved configuring the individual platforms to work together and verifying that security events could be followed through the investigation process.

### Endpoint Monitoring and Incident Investigation

During integration testing, I introduced a controlled registry change on a Windows 11 endpoint. Wazuh successfully detected the modification, but the corresponding alert failed to reach DFIR-IRIS.

Reviewing the integration logs revealed a certificate trust issue. I corrected the certificate chain configuration for the affected integration while maintaining TLS verification.

After repeating the test, I confirmed that the alert reached IRIS, matched the original Wazuh event identifier, and successfully escalated it into an investigation case.

### Threat Intelligence and Network Detection

I integrated MISP with Elastic Security to correlate network activity against threat intelligence indicators using Zeek telemetry.

To validate the detection logic, I created two synthetic network records representing matching and nonmatching indicators. The detection rule generated a single alert for the expected match.

I also implemented a Python-based alert relay between Elastic Security and DFIR-IRIS, including duplicate detection and delivery tracking. Repeated delivery checks confirmed that the same alert was retained without creating additional records.

### Incident Enrichment

DFIR-IRIS is integrated with Cortex to support automated indicator analysis and return results directly to investigation cases. MISP lookups provide additional threat intelligence context during triage.

## Infrastructure Management

Maintaining the environment has also provided practical experience with systems administration and operational reliability.

- Scheduled backups across both Proxmox hosts
- Isolated backup restoration and recovery testing
- Automated startup and graceful shutdown procedures
- Internal certificate authority and TLS management
- VLAN configuration and network segmentation
- Resource allocation and capacity planning
- Configuration documentation and change tracking

## Current Training Focus

- Security alert triage and investigation
- Windows event log and Sysmon analysis
- Network traffic analysis and threat hunting
- Detection rule development and validation
- Incident documentation and escalation
- Threat intelligence enrichment
- Python and PowerShell automation

## Planned Expansion

The next phase will introduce a simulated enterprise environment with Active Directory, Windows Server, domain-joined workstations, and additional application services.

Longer-term development will include infrastructure as code with Terraform, isolated security testing environments, and AI-assisted investigation workflows through my Veyra project.

## About This Repository

This repository documents the architecture, implementation, and ongoing development of my personal SOC environment. I will continue adding sanitized investigation reports, detection examples, automation projects, and lessons learned as my training progresses.

Sensitive configurations, credentials, and internal network information are excluded from public documentation.
