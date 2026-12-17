# Home SOC lab

**Operational and in active use · December 2026**

I built and configured a security operations center (SOC) on two Proxmox hosts. I use it to investigate Windows events, test network detections and decide when an alert warrants a case.

## From a Windows event to an investigation

I made a harmless registry change on a Windows 11 endpoint. Wazuh detected it, but the alert initially failed to reach DFIR-IRIS. I traced the failure to certificate validation and corrected the integration's trust settings while keeping TLS verification enabled.

On retest, I matched the event reference in Wazuh to the alert in IRIS. I manually escalated the alert to a case for practice, removed the test value and verified its removal. The exercise showed why I check both the source event and the analyst queue when testing an integration.

## Testing a network detection

Security Onion collects network telemetry through a dedicated sensor. I verified live Zeek data separately, then tested an Elastic rule that compares destination IP addresses with indicators from MISP. I used two synthetic records in an isolated index so the test required no connection to a malicious host.

| Test | Observed result |
| --- | --- |
| Destination matched the labeled test indicator | Elastic generated one alert. |
| Destination did not match | Elastic generated no alert. |
| Rechecked delivery through the Python relay | IRIS retained one alert with the same ID across both checks. |

I removed the temporary index after the test. The result shows that the rule distinguished the two inputs and the delivery check avoided a duplicate. A real match would still need investigation into the host, timing and surrounding activity.

## How I run the lab

- **Infrastructure.** I keep core network services on the always-on host and run the analysis systems during training. This lets me shut down the training host between sessions.
- **Enrichment.** I verified that Cortex returned analysis reports to IRIS and tested manual MISP lookups with matching and nonmatching indicators.
- **Recovery.** I restored a MISP backup to a temporary VM, disconnected its network adapter before boot, checked the services and data, then removed the test VM.

This project documents personal lab exercises. Public examples omit private network details, credentials and raw event records.
