# HomeLab Detection and Response

A SOC home lab for Active Directory monitoring, threat detection and investigation, built in an isolated Oracle VirtualBox environment with Windows Server, a Windows endpoint, Kali Linux, Sysmon and Wazuh SIEM.

## Overview

The lab follows a detection-engineering workflow: generate controlled security activity, collect the telemetry, investigate it in Wazuh and develop detections based on the observed event fields.

**Highlights**

- Isolated four-VM Active Directory environment (`soclab.local`)
- Centralized Windows Security and Sysmon telemetry in Wazuh
- Password-spraying simulation with Kerbrute, investigated through Event ID 4771
- Custom Wazuh correlation rule and Sigma event selection for password spraying
- MITRE ATT&CK mapping for credential-access techniques

## Architecture

```mermaid
flowchart TB
    HOST["Windows 11 Host"] --> VB["Oracle VirtualBox"] --> NET[["SOC_Lab<br/>192.168.100.0/24"]]

    NET --- KALI["KALI-ATTACKER<br/>192.168.100.250"]
    NET --- DC["DC-01<br/>192.168.100.20"]
    NET --- ENDPOINT["WIN10-END<br/>192.168.100.30"]
    NET --- WAZUH["WAZUH-SRV<br/>192.168.100.10"]

    KALI -->|"Controlled activity"| DC
    DC -->|"Security + Sysmon events"| WAZUH
    ENDPOINT -->|"Security + Sysmon events"| WAZUH
```

| Hostname | Operating system | Role | Internal IP |
|---|---|---|---|
| `WAZUH-SRV` | Ubuntu | Wazuh Manager, Indexer and Dashboard | `192.168.100.10` |
| `DC-01` | Windows Server 2022 | Active Directory Domain Services and DNS | `192.168.100.20` |
| `WIN10-END` | Windows 10 Enterprise LTSC | Domain-joined endpoint | `192.168.100.30` |
| `KALI-ATTACKER` | Kali Linux | Controlled security testing | `192.168.100.250` |

**Networking:** Adapter 1 uses NAT for updates. Adapter 2 uses the internal network `SOC_Lab` for domain communication and testing. All attack simulation is confined to this internal network and dedicated lab accounts.

## Technology Stack

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Isolated virtualization |
| Windows Server 2022 | Active Directory and DNS |
| Windows 10 | Domain-joined endpoint |
| Kali Linux | Security testing |
| Wazuh 4.14.7 | SIEM, event analysis, rules and alerting |
| Sysmon 15.21 | Process, network, file and registry telemetry |
| Kerbrute 1.0.3 | Kerberos password-spraying simulation |
| Impacket | Active Directory and Kerberos testing |
| Sigma | Portable detection format |
| MITRE ATT&CK | Technique classification |

## Active Directory Environment

- **Domain:** `soclab.local`
- **NetBIOS name:** `SOCLAB`
- **User accounts:** `alice`, `bob`, `charlie`
- **Service accounts:** `svc_backup` (with SPN), `svc_sql`

## Telemetry Collection

Wazuh agents on `DC-01` and `WIN10-END` forward Windows Security and Sysmon events. The relevant `ossec.conf` configuration is:

```xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
</localfile>

<localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
</localfile>
```

## Attack Scenarios

### Password Spraying (T1110.003)

Kerberos password spraying against the lab users with an intentionally invalid password:

```bash
kerbrute passwordspray -d soclab.local ~/users.txt '<LAB-ONLY-INVALID-PASSWORD>' --dc 192.168.100.20
```

**Investigation query** (`wazuh-archives-*`):

```text
data.win.system.eventID:4771 AND agent.name:"DC-01" AND data.win.eventdata.ipAddress:"192.168.100.250"
```

**Observed telemetry:** The test produced three Event ID 4771 (Kerberos pre-authentication failure) events on `DC-01`, originating from the Kali host. This path records 4771, so detection is built on it instead of the logon-failure Event ID 4625.

### Kerberoasting (T1558.003)

The scenario targets the `svc_backup` service account and is investigated through Windows Security Event ID 4769.

```bash
GetUserSPNs.py soclab.local/alice -dc-ip 192.168.100.20 -request
```

## Detection Engineering

The password-spraying detection logic looks for multiple failed authentications against different accounts from the same source within a short time window.

### Wazuh Correlation Rule (Experimental)

```xml
<group name="windows,authentication,password_spraying,">

  <rule id="100500" level="12" frequency="3" timeframe="60">
    <if_matched_sid>60104</if_matched_sid>

    <field name="win.system.eventID">^4771$</field>

    <same_field>win.eventdata.ipAddress</same_field>
    <different_field>win.eventdata.targetUserName</different_field>

    <description>Possible Windows Kerberos password spraying: multiple 4771 failures from the same source against different accounts</description>

    <mitre>
      <id>T1110.003</id>
    </mitre>

    <group>authentication_failed,password_spraying,</group>
  </rule>

</group>
```

### Sigma Event Selection

```yaml
title: Kerberos Pre-Authentication Failure (Password Spraying Indicator)
id: 7c1e4b9a-3f62-4d8e-a5b1-9e2c6f0d8a47
status: experimental
description: >
  Selects Kerberos pre-authentication failures that may indicate password
  spraying when correlated across distinct accounts from a common source.
author: Pratyush Raj
date: 2026-12-24
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4771
  condition: selection
falsepositives:
  - Legitimate authentication failures from a shared system
  - Misconfigured applications or services
  - Administrative or scripted authentication tests
level: low
tags:
  - attack.credential-access
  - attack.t1110.003
```

## MITRE ATT&CK Mapping

| Scenario | Tactic | Technique | Key Event ID |
|---|---|---|---|
| Password Spraying | Credential Access | T1110.003 | 4771 |
| Kerberoasting | Credential Access | T1558.003 | 4769 |

## References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Sigma Documentation](https://sigmahq.io/docs/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Kerbrute](https://github.com/ropnop/kerbrute)
- [Impacket](https://github.com/fortra/impacket)
