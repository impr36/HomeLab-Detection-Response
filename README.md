# HomeLab-Detection-Response

**A practical SOC home lab for Active Directory monitoring, threat
detection, investigation and response.**

A hands-on Blue Team / SOC detection-engineering project built in an
isolated Oracle VirtualBox environment. The lab combines Windows Server
Active Directory, a Windows endpoint, Kali Linux, Sysmon and Wazuh SIEM
to demonstrate how controlled security activity can be generated,
collected, investigated, detected, validated and documented.

> **Project status:** The core lab infrastructure and baseline were
> previously configured and verified. The lab is being re-verified after
> a pause. Password-spraying telemetry was previously observed, but the
> custom Wazuh correlation rule has not yet passed validation.
> Kerberoasting, complete detection validation, evidence automation and
> GitHub publication remain work in progress. This README distinguishes
> completed groundwork from work that still needs proof.

------------------------------------------------------------------------

## Project goals

-   Build an isolated Active Directory home lab using VirtualBox.
-   Collect Windows Security and Sysmon telemetry from domain systems.
-   Centralize endpoint events in Wazuh Manager, Indexer and Dashboard.
-   Simulate controlled password spraying and Kerberoasting using
    dedicated lab accounts.
-   Investigate the actual Windows events and Wazuh alerts produced by
    each test.
-   Identify gaps in default detection coverage.
-   Engineer custom Wazuh rules and corresponding Sigma detections based
    on observed event fields.
-   Retest detections and conduct legitimate-activity false-positive
    tests.
-   Measure Time to Detect (TTD) and other outcomes using real
    observations.
-   Map validated activity to MITRE ATT&CK.
-   Automate evidence collection using Python and the Wazuh API.
-   Publish sanitized detection rules, documentation, architecture and
    evidence.

## Detection-engineering workflow

``` text
Controlled Activity / Attack
          |
          v
Active Directory + Windows Endpoints
          |
          +------ Windows Security Events
          |
          +------ Sysmon Operational Events
          |
          v
       Wazuh Agents
          |
          v
 Wazuh Manager + Indexer
          |
          v
     Wazuh Dashboard
          |
          v
     SOC Investigation
          |
          v
 Default Detection Review
          |
          v
 Custom Wazuh Detection
          |
          v
       Sigma Rule
          |
          v
 Retest + False-positive Test
          |
          v
 Tuning + Metrics + MITRE ATT&CK
          |
          v
 Incident Timeline + Python Evidence
          |
          v
       GitHub Portfolio
```

------------------------------------------------------------------------

## Home lab architecture

### Virtual machines

The lab uses the `192.168.100.0/24` internal network named `SOC_Lab`.

  -------------------------------------------------------------------------
  VM / hostname     Operating system  Role              Internal IP
  ----------------- ----------------- ----------------- -------------------
  `WAZUH-SRV`       Ubuntu            Wazuh Manager,    `192.168.100.10`
                                      Indexer and       
                                      Dashboard         

  `DC-01`           Windows Server    Active Directory  `192.168.100.20`
                    2022              Domain Services   
                                      and DNS           

  `WIN10-END`       Windows 10        Domain-joined     `192.168.100.30`
                    Enterprise LTSC   endpoint and      
                                      telemetry source  

  `KALI-ATTACKER`   Kali Linux        Controlled        `192.168.100.250`
                                      security testing  

  Host              Windows 11        Runs VirtualBox   Not part of the lab
                                      only              subnet
  -------------------------------------------------------------------------

**Active Directory domain:** `soclab.local`\
**NetBIOS domain:** `SOCLAB`

Dedicated lab identities include `alice`, `bob`, `charlie`, `svc_backup`
and `svc_sql`. These accounts are for this lab only and must not be
reused for real services.

### Network design

  -----------------------------------------------------------------------
  VirtualBox adapter      Attachment              Purpose
  ----------------------- ----------------------- -----------------------
  Adapter 1               NAT                     Guest Internet access
                                                  for updates and package
                                                  downloads

  Adapter 2               Internal Network        Isolated lab traffic,
                          `SOC_Lab`               domain communication
                                                  and controlled tests
  -----------------------------------------------------------------------

**Safety boundary:** Do not use Bridged networking for attack traffic.
Do not target public IP addresses, home or office networks, or real
accounts. Use only the isolated `SOC_Lab` network and dedicated lab
identities.

### Architecture diagram

``` mermaid
flowchart TB
    HOST["Windows 11 Host"]
    VB["Oracle VirtualBox"]
    NET[["Internal Network: SOC_Lab<br/>192.168.100.0/24"]]

    KALI["KALI-ATTACKER<br/>Kali Linux<br/>192.168.100.250"]
    DC["DC-01<br/>Windows Server 2022<br/>AD DS + DNS<br/>192.168.100.20"]
    ENDPOINT["WIN10-END<br/>Windows 10<br/>192.168.100.30"]
    WAZUH["WAZUH-SRV<br/>Ubuntu<br/>192.168.100.10"]

    MANAGER["Wazuh Manager"]
    INDEXER["Wazuh Indexer"]
    DASH["Wazuh Dashboard"]

    HOST --> VB --> NET
    NET --- KALI
    NET --- DC
    NET --- ENDPOINT
    NET --- WAZUH
    KALI -->|"Controlled lab activity"| DC
    DC -->|"Security + Sysmon events via Wazuh Agent"| MANAGER
    ENDPOINT -->|"Security + Sysmon events via Wazuh Agent"| MANAGER
    MANAGER --> INDEXER --> DASH
```

The Windows 11 host is the hypervisor host, not a target or telemetry
endpoint. The Wazuh Dashboard is normally accessed inside the WAZUH-SRV
guest at `https://192.168.100.10`.

------------------------------------------------------------------------

## Technology stack

  Technology            Purpose
  --------------------- -----------------------------------------------------
  Oracle VirtualBox     Isolated virtualization
  Windows Server 2022   Active Directory and DNS
  Windows 10            Domain-joined endpoint
  Kali Linux            Controlled security testing
  Ubuntu                Wazuh single-node server
  Wazuh                 SIEM, event analysis, rules, alerting and API
  Sysmon                Process, network, file and registry telemetry
  Kerbrute              Controlled Kerberos password-spraying simulation
  Impacket              Active Directory and Kerberos testing utilities
  Sigma                 Portable detection-rule format
  Python                Evidence collection, timeline and metric automation
  Git / GitHub          Version control and portfolio publication
  MITRE ATT&CK          Adversary technique classification

Previously observed versions: Wazuh `4.14.7`, Wazuh Agent `4.14.7`,
Sysmon `15.21`, Kerbrute `v1.0.3`. Verify installed versions during lab
recovery rather than assuming they have not changed.

------------------------------------------------------------------------

## Repository structure

``` text
HomeLab-Detection-Response/
├── README.md
├── LICENSE
├── .gitignore
│
├── architecture/
│   ├── architecture.md
│   └── architecture.png
│
├── lab/
│   ├── inventory.md
│   ├── network-plan.md
│   ├── startup-checklist.md
│   └── recovery-checklist.md
│
├── attacks/
│   ├── password-spraying/
│   │   ├── README.md
│   │   ├── timeline.md
│   │   └── screenshots/
│   │
│   └── kerberoasting/
│       ├── README.md
│       ├── timeline.md
│       └── screenshots/
│
├── detections/
│   ├── password-spraying/
│   │   ├── wazuh-rule.xml
│   │   ├── password-spraying.yml
│   │   └── README.md
│   │
│   └── kerberoasting/
│       ├── wazuh-rule.xml
│       ├── kerberoasting.yml
│       └── README.md
│
├── evidence/
│   ├── password-spraying/
│   │   ├── alerts.json
│   │   ├── evidence.md
│   │   ├── metrics.json
│   │   ├── timeline.json
│   │   └── screenshots/
│   │
│   └── kerberoasting/
│       ├── alerts.json
│       ├── evidence.md
│       ├── metrics.json
│       ├── timeline.json
│       └── screenshots/
│
├── automation/
│   ├── collect_wazuh_evidence.py
│   ├── calculate_metrics.py
│   └── generate_timeline.py
│
├── experiments/
│   └── experiments.csv
│
├── reports/
│   ├── incident-report-password-spraying.md
│   └── incident-report-kerberoasting.md
│
├── mitre/
│   └── attack-mapping.md
│
└── .github/
    └── workflows/
        └── sigma-validation.yml
```

This is the intended structure. Add files when they contain a real
implementation or clearly labelled planned work. Do not commit empty
evidence placeholders or example metrics as if they were test results.

------------------------------------------------------------------------

## Lab startup and recovery

The lab was inactive for a period. Verify it before testing. Do not
reinstall components unless checks show that they are broken.

### Pre-flight checks

-   Confirm all four VMs still exist in VirtualBox.
-   Confirm Adapter 1 is NAT and Adapter 2 is Internal Network
    `SOC_Lab`.
-   Take fresh snapshots before making changes. Suggested snapshot name:
    `SOC-LAB-RECOVERY-2026-12`.
-   Check available host RAM. With a 16 GB host, stage VMs instead of
    starting all four simultaneously.

### Recommended startup order

For an Active Directory test, start:

-   `WAZUH-SRV`
-   `DC-01`
-   `WIN10-END`
-   `KALI-ATTACKER`

If host RAM is limited, leave Kali powered off until Windows and Wazuh
are ready. Keep WAZUH-SRV running while events are generated and
investigated.

### Verify network addresses

On Ubuntu and Kali:

``` bash
ip -br address
ip route
```

On Windows PowerShell:

``` powershell
ipconfig /all
hostname
```

From Kali, test lab connectivity:

``` bash
ping -c 4 192.168.100.10
ping -c 4 192.168.100.20
ping -c 4 192.168.100.30
```

A failed ping alone does not prove a service is unavailable; a firewall
may block ICMP. Verify the intended service as well.

### Verify Wazuh services

On WAZUH-SRV:

``` bash
sudo systemctl status wazuh-manager --no-pager
sudo systemctl status wazuh-indexer --no-pager
sudo systemctl status wazuh-dashboard --no-pager
sudo systemctl status filebeat --no-pager
sudo /var/ossec/bin/wazuh-control info
sudo /var/ossec/bin/agent_control -lc
```

Open the Dashboard inside Ubuntu:

``` text
https://192.168.100.10
```

### Verify Windows agents

Run PowerShell as Administrator on each Windows endpoint:

``` powershell
Get-Service Wazuh
```

If the service is stopped:

``` powershell
Start-Service Wazuh
```

After a deliberate agent-configuration change:

``` powershell
Restart-Service Wazuh
```

Previously registered agent identities:

-   `001` --- `WIN10-END` --- `192.168.100.30`
-   `002` --- `DC-01` --- `192.168.100.20`

Confirm current agent IDs and status in the live manager or Dashboard.

------------------------------------------------------------------------

## Windows Security and Sysmon telemetry

### Windows Security collection

The Wazuh Windows agent configuration is normally located at:

``` text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

A basic Security event-channel block is:

``` xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
</localfile>
```

Inspect and preserve the existing configuration before editing. The
previous WIN10-END configuration used an event filter; do not overwrite
it with a generic block without reviewing it.

After a deliberate change:

``` powershell
Restart-Service Wazuh
Get-Service Wazuh
```

### Sysmon collection

Sysmon should be installed on WIN10-END and DC-01. Ensure this block
exists in each agent's `ossec.conf`:

``` xml
<localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
</localfile>
```

Then restart the agent:

``` powershell
Restart-Service Wazuh
Get-Service Sysmon64
```

Verify locally in Event Viewer:

`Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

Generate a harmless process event:

``` powershell
Start-Process notepad.exe
```

In Wazuh Discover, select `wazuh-archives-*` and search:

``` text
data.win.system.eventID:1
```

Windows Security process-creation telemetry can be checked with:

``` text
data.win.system.eventID:4688
```

Raw archives can contain events that do not trigger alerts. An empty
alert view does not necessarily mean telemetry is missing.

### Verify Active Directory

On DC-01 PowerShell:

``` powershell
hostname
whoami
Get-ADDomain
Get-ADUser -Filter * | Select-Object Name,SamAccountName
setspn -L svc_backup
```

Expected domain: `soclab.local`. Verify the lab users and
service-account SPN before testing.

On WIN10-END:

``` powershell
whoami
nltest /dsgetdc:soclab.local
```

------------------------------------------------------------------------

## Password-spraying test

**Scope:** This procedure is for the isolated `SOC_Lab` network and
dedicated `alice`, `bob` and `charlie` lab accounts only. Keep the test
small and below the account-lockout threshold. Never use real
credentials or external targets.

### Kali pre-flight

``` bash
ip -br address
ping -c 4 192.168.100.20
command -v kerbrute
kerbrute version
cat ~/users.txt
```

The users file should contain only:

``` text
alice
bob
charlie
```

### Record and run a controlled test

Record the experiment ID, date, Kali IP, DC IP, target users, start time
and end time. Never put a real password in a public README or
screenshot.

Record the start timestamp:

``` bash
date '+%Y-%m-%d %H:%M:%S.%3N %Z'
```

Use a deliberately invalid lab-only password. Do not reuse a real or
operational password.

``` bash
kerbrute passwordspray -d soclab.local ~/users.txt '<LAB-ONLY-INVALID-PASSWORD>' --dc 192.168.100.20
```

Record the completion timestamp immediately afterward. The expected
result for the deliberately invalid test is zero successful logins. If a
success occurs, stop and investigate.

### Investigate events in Wazuh

The project manual initially calls out Event ID 4625. The previous
Kerbrute test in this lab instead produced Windows Security Event ID
**4771** (Kerberos pre-authentication failure) on DC-01. Preserve this
difference in the investigation report.

In Discover, select `wazuh-archives-*` and search:

``` text
data.win.system.eventID:4771
```

Narrow the search:

``` text
data.win.system.eventID:4771 AND agent.name:"DC-01" AND data.win.eventdata.ipAddress:"192.168.100.250"
```

Inspect timestamps, agent, event ID, target username, source IP, service
name, status, computer and associated rule fields.

Use `wazuh-archives-*` for raw telemetry and `wazuh-alerts-*` for
generated alerts.

------------------------------------------------------------------------

## Detection engineering

The target behaviour is:

``` text
Multiple failed authentications
        +
Multiple distinct usernames
        +
Same source IP
        +
Short time window
        =
Possible password spraying
```

For the observed Kerberos path, the event selector is Event ID 4771.
Document the manual's expected 4625 and the observed 4771 separately.

### Existing custom Wazuh rule --- experimental, not validated

A custom rule file was previously created on WAZUH-SRV:

``` text
/var/ossec/etc/rules/100-password-spraying.xml
```

Its previous content was:

``` xml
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

**Validation warning:** Rule `100500` did not fire during the previous
three-event retest. Do not claim it works or publish it as a validated
detection until the correlation is fixed and demonstrated. An earlier
synthetic JSON input used the generic JSON decoder and did not reproduce
the Windows Event Channel rule chain.

After a deliberate rule change, check and restart:

``` bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
```

Search for a generated alert:

``` bash
sudo grep -R -n '"id":"100500"' /var/ossec/logs/alerts/
```

No matching alert means the rule has not been proven to fire.
Investigate rule loading, parent-rule matching, dynamic field names and
correlation conditions before changing thresholds or claiming success.

------------------------------------------------------------------------

## Sigma rule documentation

Create the Sigma file after confirming the event schema and how
multi-event correlation is represented in the Sigma specification and
chosen backend. A simple Event ID 4771 selection is not equivalent to a
correlation across distinct usernames sharing one source IP.

Starter metadata and event-selection example:

``` yaml
title: Windows Kerberos Password Spraying
id: <GENERATE-A-UNIQUE-UUID>
status: experimental
description: >
  Detects Kerberos pre-authentication failures that may indicate
  password spraying when correlated across distinct target accounts
  from a common source within a short period.
author: <AUTHOR>
date: <YYYY-MM-DD>

logsource:
  product: windows
  service: security

detection:
  selection:
    EventID: 4771
  condition: selection

falsepositives:
  - Legitimate authentication failures from multiple users behind a shared system
  - Misconfigured applications or services
  - Administrative or scripted authentication tests

level: high

tags:
  - attack.credential_access
  - attack.t1110.003
```

This is a starting event selection, **not a validated multi-event
correlation rule**. Complete the correlation using the Sigma correlation
specification and validate it for the intended backend. Confirm field
mappings before publication.

Document Title, Description, Author, Date, Log Source, Detection, False
Positives, Level and MITRE ATT&CK.

------------------------------------------------------------------------

## Kerberoasting test

The domain contains a lab service account `svc_backup` with an SPN.
Verify it on DC-01:

``` powershell
setspn -L svc_backup
```

On Kali, use a valid low-privilege lab domain identity and the lab DC
only. The command pattern from the project manual is:

``` bash
GetUserSPNs.py soclab.local/alice:'<LAB-ACCOUNT-PASSWORD>' -dc-ip 192.168.100.20 -request
```

Do not publish passwords, raw hashes or credential dumps. Prefer a
protected interactive credential method supported by the installed
Impacket version. Keep any service-ticket material inside the isolated
lab.

Investigate Windows Security Event ID **4769** on DC-01. Record
requester, service name, service account, source host/IP, timestamp and
ticket-request fields. The project maps Kerberoasting to MITRE ATT&CK
`T1558.003`; verify current technique information before publication.

------------------------------------------------------------------------

## Experiments and metrics

Maintain `experiments/experiments.csv` with these columns:

``` csv
Experiment ID,Attack,Date,Start Time,End Time,Detection Rule,Attack Attempts,Detections,TTD,False Positive Tests,False Positives Before,False Positives After,Alert Reduction,MITRE Technique,Status,Notes
```

Use actual observations only.

-   **Time to Detect (TTD):** Wazuh alert timestamp minus attack
    execution timestamp. State which start timestamp is used and
    preserve raw timestamps.
-   **True-positive detection rate:** detected attack executions / total
    attack executions × 100.
-   **False-positive rate:** false-positive alerts / total legitimate
    test cases × 100. Define the denominator consistently.
-   **Alert reduction:** `(Before − After) / Before × 100`, only with
    comparable before/after windows and conditions.

Example JSON schema with intentionally unfilled values:

``` json
{
  "experiment_id": "PS-002",
  "attack": "Password Spraying",
  "attack_attempts": null,
  "detections": null,
  "ttd_seconds": null,
  "false_positive_tests": null,
  "false_positives_before": null,
  "false_positives_after": null,
  "alert_reduction_percent": null,
  "mitre_technique": "T1110.003",
  "status": "pending_validation",
  "notes": "Populate only from recorded lab observations."
}
```

Do not use illustrative values as project results.

------------------------------------------------------------------------

## Evidence automation

For each attack, preserve structured evidence:

``` text
evidence/<attack-name>/
├── alerts.json
├── evidence.md
├── metrics.json
├── timeline.json
└── screenshots/
```

Screenshots are supporting evidence, not the only evidence. The intended
Python collector should query the Wazuh API with a dedicated
least-privilege account, filter by agent/rule/time window, export
sanitized JSON, generate Markdown and a timeline, and calculate TTD only
when the relevant timestamps exist.

Example local environment variable names:

``` bash
export WAZUH_API_URL="https://192.168.100.10"
export WAZUH_API_USER="<API-USER>"
export WAZUH_API_PASSWORD="<STORE-LOCALLY-ONLY>"
```

Never hard-code credentials or commit `.env`. Add `.env` to
`.gitignore`. Configure TLS verification appropriately for the lab
certificate; do not silently disable certificate validation in
production integrations.

------------------------------------------------------------------------

## Current project status

### Previously verified

-   VirtualBox `SOC_Lab` network and `192.168.100.0/24` addressing.
-   Wazuh single-node server installed; Manager, Indexer and Dashboard
    previously active.
-   WIN10-END Wazuh Agent registered as ID `001`.
-   DC-01 Wazuh Agent registered as ID `002`.
-   Windows Security event collection configured.
-   Sysmon installed on WIN10-END and DC-01.
-   Sysmon event-channel collection configured on both agents.
-   `soclab.local` Active Directory domain created.
-   Lab users and service accounts created.
-   `svc_backup` SPN configured.
-   WIN10-END joined to the domain.
-   Normal-activity baseline captured.
-   Previous Kerbrute test generated three DC-01 Event ID 4771 events
    from Kali IP `192.168.100.250`.
-   Custom Wazuh Rule ID `100500` created but did not fire in the
    previous retest.

### Remaining work

-   Re-verify VMs and services after the pause.
-   Re-verify agents and Security/Sysmon event ingestion.
-   Run a clean controlled password-spraying experiment.
-   Fix and validate the custom password-spraying correlation.
-   Complete Sigma correlation documentation and validation.
-   Complete retest, false-positive testing and tuning.
-   Measure actual metrics and create the incident timeline.
-   Build Python evidence collection.
-   Perform controlled Kerberoasting and its detection lifecycle.
-   Complete end-to-end checks, sanitize the repository and publish to
    GitHub.
-   Update the resume with demonstrated results only.

Do not claim Rule 100500 fired, TTD was measured, false-positive
reduction was achieved, or automation works until those tests pass.

------------------------------------------------------------------------

## Security and publication checklist

Before pushing to GitHub:

-   [ ] Remove real and lab passwords from files, command captures and
    screenshots.
-   [ ] Remove API tokens, private keys and authentication keys.
-   [ ] Do not publish raw credential dumps or password hashes.
-   [ ] Review alert JSON for sensitive fields.
-   [ ] Remove `.env`, secret configuration and private certificates.
-   [ ] Include only sanitized, relevant evidence.
-   [ ] Label unvalidated rules and incomplete features honestly.
-   [ ] Verify MITRE mappings.
-   [ ] Validate Sigma syntax and correlation semantics.

Suggested `.gitignore`:

``` gitignore
.env
.env.*
*.pem
*.key
*.p12
*.pfx
secrets/
credentials/
*_auth_key*
__pycache__/
*.py[cod]
.venv/
venv/
.DS_Store
Thumbs.db
```

Review this against the actual project. Do not ignore all JSON files
because sanitized evidence JSON belongs in the portfolio.

## MVP completion checklist

-   [ ] Four-VM isolated lab verified.
-   [ ] Active Directory and lab accounts verified.
-   [ ] Windows Security and Sysmon telemetry visible in Wazuh.
-   [ ] Password spraying executed and investigated.
-   [ ] Custom password-spraying Wazuh detection fires on retest.
-   [ ] Sigma rule documented and validated for its intended backend.
-   [ ] Legitimate failed-authentication test produces acceptable
    false-positive behaviour.
-   [ ] Tuning and actual metrics documented.
-   [ ] Kerberoasting executed and investigated using Event ID 4769.
-   [ ] Custom Kerberoasting detection and Sigma rule validated.
-   [ ] MITRE mapping and incident timelines completed.
-   [ ] Python evidence collector produces sanitized JSON and Markdown.
-   [ ] Root README, architecture and screenshots ready.
-   [ ] Repository passes publication security review.
-   [ ] GitHub repository published and linked from the resume.

After MVP completion, later enhancements can include additional attack
scenarios, broader MITRE ATT&CK Navigator coverage, GitHub Actions Sigma
CI, SOAR/Shuffle and a video walkthrough. These should not delay
publication of a validated MVP.

## References

-   [Wazuh documentation](https://documentation.wazuh.com/current/)
-   [Wazuh
    quickstart](https://documentation.wazuh.com/current/quickstart.html)
-   [Wazuh rules
    syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
-   [Wazuh custom
    rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html)
-   [Microsoft Sysmon
    documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
-   [Sigma documentation](https://sigmahq.io/docs/)
-   [MITRE ATT&CK](https://attack.mitre.org/)
-   [Kerbrute](https://github.com/ropnop/kerbrute)
-   [Impacket](https://github.com/fortra/impacket)

------------------------------------------------------------------------

**Project principle:** A strong SOC portfolio is not a list of tools or
attacks. It is evidence that you can observe activity, investigate
telemetry, identify detection gaps, engineer and validate detections,
tune false positives, measure outcomes and communicate the result
clearly.
