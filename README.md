# My home SOC lab

I wanted a place to practice investigating alerts where I could also see exactly what triggered them. So I built a SOC at home on two Proxmox hosts. One stays on for the firewall and DNS. The other is a mini PC that I shut down between sessions.

## The alert that never made it to IRIS

I added a temporary value to the registry on a Windows 11 VM. Wazuh picked up the change, but I couldn't find the alert in DFIR-IRIS. I checked the Wazuh integration log and found the same error five times in about three minutes.

> unable to get local issuer certificate

Wazuh couldn't verify the IRIS certificate. I added my lab's certificate authority to the integration's trust file and repeated the registry change.

This time the alert showed up in IRIS about a second after Wazuh logged it. I matched the source event ID, opened a case and wrote up what changed. I also checked that the test value was gone.

## Would I get the same alert twice?

On the network side, Security Onion collects Zeek logs. An Elastic rule checks destination IPs against indicators from MISP, and a Python relay sends matches to IRIS.

I checked that live traffic was showing up in Zeek, then used two synthetic records to test the rule. One matched a test IP in MISP and the other didn't. No need to connect to a malicious host.

Elastic flagged only the match. Both delivery checks returned the same IRIS alert ID, and there was only one copy in the queue.

## Checking my backups

I restored MISP to a temporary VM and disconnected its network adapter before the first boot. That let me check that the services started and the data was there without putting a second copy of MISP on my network.
