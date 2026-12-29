# Wazuh SIEM Home Lab — Agent, File Integrity Monitoring and Threat Hunting

A hands-on **Wazuh 5.0.0** security monitoring lab built in **VMware**, with a
**Kali Linux** endpoint monitored by a Wazuh agent. The lab covers starting
the Wazuh services, deploying and verifying the agent, testing agent
disconnect detection, **File Integrity Monitoring (FIM)**, **Threat Hunting**
event review, and detecting repeated **failed SSH authentication** attempts
for a fake user. **Part 2** (26 December 2026) is **Lesson 7: Find weak
software and weak settings** from my "Learn Wazuh 5.0: Beginner to Advanced"
study guide: endpoint patching plus **Configuration Assessment** remediation,
fixing a failed CIS benchmark check and verifying it passes in the dashboard.
**Part 3** (26 December 2026) is **Lesson 8: Search like a detective**:
searching and filtering Threat Hunting findings to isolate one user's events
from hundreds of routine ones, then reading the full event document.
**Part 4** (28 December 2026) is **Lesson 9: MITRE ATT&CK**: reading the
MITRE dashboard, findings and Intelligence pages to name lab activity in
standard tactic/technique language — and learning that a routine service
event mapped to a technique is not automatically an attack.
**Part 5** (28 December 2026), the final part of this lab series, is
**Lesson 10: Decoders, rules and integrations**: how raw logs are parsed by
decoders, matched by rules, grouped into integrations, and tested safely
with Log test.

Screenshots are from the actual lab build on 24–28 December 2026. Lab series complete: Parts 1–5, Lessons 1–10. Only my own
screenshots are used, and the SSH host-key fingerprint and long IPS block
URLs are hidden before publishing.

By Muhammad Arslan — IT Trainee, Akhuwat University, Kasur

## What was built

| Item | Details |
|---|---|
| SIEM platform | Wazuh OVA, version **5.0.0** |
| Host software | VMware (virtual machines) |
| Wazuh VM | `wazu` — `192.168.38.137/24` on `eth0` (dynamic address) |
| Wazuh components | `wazuh-indexer`, `wazuh-manager`, `wazuh-dashboard` — all verified **active** |
| Monitored endpoint | Kali GNU/Linux **2026.3** VM |
| Agent | `kali-lab`, ID **001**, group `default`, version **5.0.0** |
| Agent address | `192.168.38.136` |
| Agent registration | 25 December 2026, 11:37:33 (as shown in the dashboard) |
| Tests performed | Agent active/disconnected state, file created/modified/deleted (FIM), threat hunting review, fake-user SSH login failures |

## Lab topology

![Lab topology](screenshots/00-lab-topology.svg)

The Kali VM is the monitored endpoint. Its Wazuh agent sends security events
to the Wazuh manager, the indexer stores them, and the dashboard is used to
search, hunt and review the findings — the same basic flow used in a SOC,
built inside one PC.

## Lab steps

### 1. Start the Wazuh OVA and check its network address

Power on the Wazuh OVA virtual machine in VMware. The console shows
"Welcome to the Wazuh OVA version 5.0.0". Checking the interfaces confirms
the lab address:

```bash
ip -4 a
```

`eth0` received `192.168.38.137/24` as a dynamic address on the VMware lab
network.

![Wazuh OVA 5.0.0 console showing the lab IP address](screenshots/01-wazuh-ova-console.png)

### 2. Prepare the Kali Linux endpoint

The monitored endpoint is a Kali Linux 2026.3 virtual machine on the same
lab network. It later receives the Wazuh agent and is also used to generate
the test activity (file changes and failed SSH logins).

![Kali Linux virtual machine desktop](screenshots/02-kali-linux-vm.png)

### 3. Access the Wazuh server over SSH and check the dashboard service

From Kali, connect to the Wazuh server over SSH as `wazuh-user` and check
the dashboard service:

```bash
sudo systemctl status wazuh-dashboard --no-pager
```

The service was `active (running)`. At this first check the dashboard logs
still showed health-check warnings because the manager side was not fully up
yet, which is handled in the next step.

![Checking the wazuh-dashboard service over SSH](screenshots/03-wazuh-dashboard-service-ssh.png)

### 4. Open the dashboard for the first time

Browse to the Wazuh dashboard at the server address:

```text
https://192.168.38.137
```

On first open, the Overview page loaded but reported that no server API was
selected yet — a sign that the manager service still needed to be started
and connected.

![Wazuh dashboard first open, no server API selected](screenshots/04-dashboard-first-open.png)

### 5. Start the manager and verify all three Wazuh services

Start the manager, then verify the indexer, manager and dashboard together:

```bash
sudo systemctl start wazuh-manager
sudo systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
```

All three services returned `active`.

![Wazuh indexer, manager and dashboard all active](screenshots/05-wazuh-services-active.png)

### 6. Explore the dashboard before adding an agent

With the services healthy, the Overview page now works properly. It correctly
reports that no agents are registered yet and offers **Deploy new agent**.
Findings for the last 24 hours are all zero at this stage.

![Dashboard overview with no agents registered](screenshots/06-dashboard-overview-no-agents.png)

The rest of the Overview page was reviewed section by section:

- **MITRE ATT&CK top tactics** — nothing observed yet.
- **Endpoint Security** — Configuration Assessment, File Integrity
  Monitoring and Malware Detection (0 IOC matches; the IOC feed itself
  already lists 80,972 domain, 28,632 URL and 396 SHA-256 indicators).
- **Threat Intelligence** — MITRE ATT&CK, Threat Hunting and Vulnerability
  Detection, all at zero before any endpoint is monitored.
- **Intelligence Feed** — ruleset already loaded: 135 integrations,
  511 decoders, 49 KVDBs, 31 detectors and 635 rules, with a threat catalog
  of 110,000 IOCs.
- **Security Operations** — IT Hygiene, Incident Response and Regulatory
  Compliance (PCI DSS, GDPR, HIPAA, NIST 800-53 and others).
- **Cloud Security** — Docker, AWS, Google Cloud, GitHub, Office 365 and
  Microsoft Graph API integrations available.

<details>
<summary>Dashboard tour screenshots (before agent deployment)</summary>

![MITRE ATT&CK overview section](screenshots/07-dashboard-mitre-overview.png)

![Endpoint Security section](screenshots/08-dashboard-endpoint-security.png)

![Threat Intelligence section](screenshots/09-dashboard-threat-intelligence.png)

![Intelligence Feed and ruleset counts](screenshots/10-dashboard-intelligence-feed.png)

![Security Operations section](screenshots/11-dashboard-security-operations.png)

![Operating systems and network services inventory](screenshots/12-dashboard-inventory.png)

![Cloud Security integrations](screenshots/13-dashboard-cloud-security.png)

</details>

### 7. Deploy the Wazuh agent on Kali

Deploy the agent to the Kali endpoint from the dashboard's agent deployment
flow. The agent registered successfully:

- **Name:** `kali-lab`
- **ID:** `001`
- **IP address:** `192.168.38.136`
- **Group:** `default`
- **Operating system:** Kali GNU/Linux 2026.3
- **Version:** 5.0.0
- **Status:** **active**

![Agent kali-lab registered and active](screenshots/14-agent-kali-lab-active.png)

The Agents summary confirms the fleet state: **Active (1)**,
Disconnected (0), Pending (0), Never connected (0), with `kali` as the top
operating system and `default` as the top group.

![Agents by status showing one active agent](screenshots/15-agents-by-status-active.png)

### 8. Test agent disconnect detection

To verify that Wazuh notices when an endpoint goes silent, stop the agent
service on Kali:

```bash
sudo systemctl stop wazuh-agent
```

![Stopping the Wazuh agent on Kali](screenshots/16-stop-wazuh-agent.png)

The dashboard then showed **0 of 1 agents active** with **Disconnected 1** —
the disconnect was detected and reported. By this point the endpoint data
was also flowing in: Configuration Assessment results (74 passed, 98 failed,
18 N/A), File Integrity Monitoring activity, and MITRE ATT&CK tactics
(Impact, Persistence and Privilege Escalation) appearing on the Overview.

![Dashboard showing the agent disconnected](screenshots/17-agent-disconnected.png)

### 9. File Integrity Monitoring test

With the agent running again, a test file on Kali was created, modified and
then deleted. File Integrity Monitoring recorded all three actions for agent
`kali-lab`:

| Event | Rule level |
|---|---|
| File created | low |
| File modified | medium |
| File deleted | medium |

Three FIM hits in total, each with its timestamp, agent and file path —
proof that file changes on the endpoint are detected and reported to the
manager.

![File Integrity Monitoring events for created, modified and deleted file](screenshots/18-file-integrity-monitoring.png)

### 10. Threat Hunting review

In **Threat Hunting**, the collected events for `kali-lab` were reviewed —
20 hits in the selected period, including:

- System service started / stopped events (informational)
- The FIM file created / modified / deleted events (low / medium)
- Sudo command executed events (low)

Each event shows its timestamp, agent, integration, rule title and rule
level, which is the starting point for investigating activity on an endpoint.

![Threat Hunting event list for kali-lab](screenshots/19-threat-hunting-events.png)

The agent summary page gives the full endpoint picture in one place: agent
`kali-lab (001)` active, version 5.0.0, Kali GNU/Linux 2026.3, 4 cores,
3.8 GB memory, Intel Core i7-10700 CPU, registration and last keep-alive
times, findings evolution, MITRE ATT&CK top tactics (Privilege Escalation,
Impact, Persistence, Stealth) and PCI DSS compliance mapping.

![Agent summary for kali-lab](screenshots/20-agent-summary-kali-lab.png)

### 11. Failed SSH login detection (fake user)

Finally, a login attack was simulated against the monitored endpoint itself
by repeatedly trying to SSH in as a user that does not exist:

```bash
ssh fakeuser@127.0.0.1
```

Each password attempt was refused with `Permission denied`, ending in
`Permission denied (publickey,password)`.

![Fake user SSH attempts refused with permission denied](screenshots/22-fake-user-ssh-permission-denied.png)

Wazuh detected the attempts. Threat Hunting for `kali-lab` showed 5 hits,
including repeated **Failed authentication attempt** events and the SSH
connection closing, all at low rule level with exact timestamps — the same
pattern a SOC analyst would use to spot password-guessing against a server.

![Failed SSH authentication events detected in Threat Hunting](screenshots/21-failed-ssh-authentication-events.png)

## Part 2 — Lesson 7: Find weak software and weak settings (26 December 2026)

This part follows Lesson 7 of my Wazuh study guide. Weak software is fixed
by updating it (Vulnerability Detection compares installed software against
known problems/CVEs), and weak settings are found with Configuration
Assessment (SCA), where each check passes or fails. The lesson practice is:
pick one failed check, fix it on the lab computer, and wait for the next
scan. Below is exactly that, done on the Kali endpoint.

### 12. Patch the Kali endpoint

Keeping the monitored endpoint patched is the first line of vulnerability
management. Refresh the package lists and start a full upgrade:

```bash
sudo apt update
sudo apt full-upgrade
```

`apt update` fetched 78.0 MB of package lists and reported **1,483 packages
can be upgraded**, so the full upgrade was started.

![apt update showing 1,483 upgradable packages, full-upgrade started](screenshots/23-apt-update-full-upgrade.png)

The upgrade downloaded **2,854 MB**, but some archives could not be fetched:
the network IPS blocked several Kali security-tool packages with
`403 Forbidden`, so apt finished with "Unable to fetch some archives". This
is a useful real-world lesson — a security gateway can block legitimate
patching traffic for offensive-security tools, and the failure must be
noticed and handled instead of assuming the endpoint is fully patched.
(Long IPS block URLs are hidden in the screenshot.)

![Full upgrade fetched 2,854 MB but some archives were blocked with 403 Forbidden](screenshots/24-apt-full-upgrade-blocked-archives.png)

### 13. Find a failed CIS check in Configuration Assessment

In the dashboard's **Configuration Assessment** for agent `kali-lab (001)`,
the **CIS Distribution Independent Linux Benchmark v2.0.0** policy showed a
failed check:

- **Check ID:** 36062
- **Check:** Ensure Avahi Server is not enabled
- **Result:** **Failed**

Avahi is a zero-configuration networking service (mDNS/DNS-SD). The CIS
benchmark recommends it not be enabled on systems that do not need it,
because every unnecessary running service increases the attack surface.

![CIS check 36062 Ensure Avahi Server is not enabled showing Failed](screenshots/25-cis-avahi-check-failed.png)

### 14. Remediate: stop and mask the Avahi service

On Kali, stop the Avahi socket and service, then mask them so they cannot
be started again accidentally or by another service:

```bash
sudo systemctl stop avahi-daemon.socket avahi-daemon.service
sudo systemctl mask avahi-daemon.socket avahi-daemon.service
systemctl show avahi-daemon.socket avahi-daemon.service -p LoadState -p ActiveState
sudo systemctl restart wazuh-agent
```

Verification showed both units as `LoadState=masked` and
`ActiveState=inactive`. The Wazuh agent was then restarted so a fresh
Configuration Assessment scan would run and report the new state.

![Stopping and masking avahi-daemon, verified masked and inactive](screenshots/26-mask-avahi-daemon.png)

### 15. Verify the check now passes

Back in Configuration Assessment, the same check for `kali-lab` now shows:

- **Check ID:** 36062
- **Check:** Ensure Avahi Server is not enabled
- **Result:** **Passed**

The "Checks by result" chart turned fully green for this check — the
remediation was detected and confirmed by Wazuh, closing the loop from
finding → fix → verified pass.

![CIS check 36062 now showing Passed after masking Avahi](screenshots/27-cis-avahi-check-passed.png)

### 16. Review the compliance mapping of the check

Opening the check details shows how this single CIS check maps to multiple
compliance frameworks, including CMMC, FedRAMP (SI-4), GDPR, HIPAA,
ISO 27001, NIS2, NIST 800-171, NIST 800-53 (SI-4), PCI DSS and TSC. One
hardening action therefore supports evidence for several audits at once.

![Check details showing compliance framework mappings](screenshots/28-cis-check-compliance-details.png)

## Part 3 — Lesson 8: Search like a detective (26 December 2026)

A SOC analyst rarely reads every event. The skill is searching and filtering
hundreds of routine findings down to the few that matter, then opening the
full event document to answer: who, from where, when, and what happened.
This part does that for the `fakeuser` SSH attempts from Part 1.

### 17. Start from the Overview and Threat Hunting dashboard

The Overview showed findings for the last 24 hours: 0 critical, 0 high,
0 medium, 7 low and 143 informational. Opening **Threat Hunting** for agent
`kali-lab (001)` over the last 7 days gave the bigger picture:

| Level | Count |
|---|---|
| Critical | 0 |
| High | 0 |
| Medium | 2 |
| Low | 23 |
| Informational | 184 |

The "Findings evolution by action" chart showed the activity is mostly
routine: service-started, service-stopped and sudo events, with a small
number of authentication-failure and connection-closed events — the
interesting ones hidden in the noise.

![Overview findings summary for the last 24 hours](screenshots/29-overview-findings-summary.png)

![Threat Hunting dashboard for kali-lab, last 7 days](screenshots/30-threat-hunting-dashboard.png)

### 18. Look at all findings before filtering

The **Findings** tab listed **209 hits** for the last 7 days (19–26 December
2026), with 2,369 available fields per event. Scrolling the unfiltered list
shows page after page of informational "System service started/stopped"
events from `kali-lab` — 14 pages of results. Reading all of them by eye is
not realistic; a search is needed.

![Threat Hunting findings before filtering, 209 hits](screenshots/31-threat-hunting-findings-before-filter.png)

![Findings list before applying a filter](screenshots/32-findings-before-filter.png)

![Unfiltered rows are mostly informational service events](screenshots/33-findings-rows-before-filter.png)

### 19. Search for one user: fakeuser

Typing `fakeuser` into the Threat Hunting search (DQL) and refreshing cut
the results from **209 hits to 5 hits** — exactly the events from the
Part 1 SSH test on 25 December 2026 at 13:57–13:58:

- 4 × **Failed authentication attempt** (low)
- 1 × **SSH connection closed before authentication** (low)

All five are `system-auth` integration events from `kali-lab`, clustered in
one minute — the clear pattern of a password-guessing attempt, now isolated
from the routine noise in seconds.

![Searching fakeuser reduced 209 hits to 5 hits](screenshots/34-search-fakeuser-5-hits.png)

![The 5 fakeuser results: failed authentication and connection closed](screenshots/35-fakeuser-results-list.png)

### 20. Open the full event document

Opening one result shows the complete **Document Details** — every field
Wazuh extracted from the original log line. The key evidence:

- `event.original`: `Dec 25 08:58:03 kali sshd-session[751270]: Connection closed by invalid user fakeuser 127.0.0.1 port 49372 [preauth]`
- `event.action`: connection-closed · `event.outcome`: failure
- `user.name` / `related.user`: fakeuser
- `source.ip`: 127.0.0.1 · `source.port`: 49372
- `process.name`: sshd-session · `host.hostname`: kali
- Agent: `kali-lab (001)`, v5.0.0, Kali GNU/Linux 2026.3, group default
- Decoders: core-wazuh-message, syslog, system-auth
- Rule level: low · MITRE ATT&CK: **TA0007 Discovery**,
  **T1046 Network Service Discovery**
- Rule title: "SSH connection closed before authentication - 127.0.0.1"

This is the detective work in one screen: the raw log, the parsed fields,
the agent that reported it, the rule that matched, and the MITRE technique
it maps to.

![Document Details: event fields and original log line](screenshots/36-document-details-event.png)

![Document Details: source, user and process fields](screenshots/37-document-details-source-user.png)

![Document Details: agent, decoder and rule fields](screenshots/38-document-details-agent-rule.png)

![Document Details: MITRE ATT&CK tactic and technique mapping](screenshots/39-document-details-mitre.png)

## Part 4 — Lesson 9: MITRE ATT&CK (28 December 2026)

MITRE ATT&CK gives every attacker action a standard name. A **tactic** is
*why* the attacker did it (for example Persistence or Discovery); a
**technique** is *how* they did it (for example T1543 Create or Modify
System Process). Wazuh maps its rules to these tactics and techniques, so an
alert can be explained in standard words instead of only a rule ID.

### 21. Open MITRE ATT&CK and read the dashboard

From the menu, **Threat intelligence → MITRE ATT&CK** opens the module with
Dashboard, Intelligence, Framework and Findings tabs.

![Opening MITRE ATT&CK from Threat intelligence menu](screenshots/40-open-mitre-attack-menu.png)

The Dashboard (last 24 hours) showed the top techniques in this lab:

- **Create or Modify System Process** and **Service Stop** — the two big
  slices, about 56 events each
- **Abuse Elevation Control Mechanism** — only a small number

Top tactics by agent (`kali-lab`) were **Privilege Escalation**, **Impact**
and **Persistence**, again about 56 each, matching the technique counts.
These numbers come from routine systemd service start/stop events on Kali,
which Wazuh maps to persistence/impact techniques — context matters before
calling anything an attack.

![MITRE ATT&CK dashboard: top techniques and tactics by agent](screenshots/41-mitre-dashboard-top-techniques.png)

### 22. Review MITRE Findings

The **Findings** tab filters to events that have a MITRE technique
(`wazuh.rule.mitre.technique.id: exists`). For the last 24 hours it showed
**113 hits**, with columns for timestamp, agent, rule title, rule level,
MITRE tactic and MITRE technique. The newest rows were informational
"System service started/stopped" events from `kali-lab`, mapped to
Persistence / Privilege Escalation (Create or Modify System Process) and
Impact (Service Stop).

![MITRE Findings: 113 hits with tactic and technique columns](screenshots/42-mitre-findings-113-hits.png)

### 23. Open one finding and read its MITRE fields

Opening the newest finding shows the full Document Details. The event is
routine:

- `event.original`: `Dec 28 04:09:02 kali systemd[1]: Finished phpsessionclean.service - Clean php session files.`
- `event.action`: service-started · `event.outcome`: success
- `process.name`: systemd · `service.name`: phpsessionclean
- Agent: `kali-lab (001)`, v5.0.0, Kali GNU/Linux 2026.3, group default
- Rule level: **informational**
- `wazuh.rule.mitre.tactic.id`: **TA0003, TA0004** (Persistence, Privilege Escalation)
- `wazuh.rule.mitre.technique.id`: **T1543**
- `wazuh.rule.mitre.technique.name`: Create or Modify System Process

Lesson learned: Wazuh maps *behaviour patterns* to ATT&CK. A normal systemd
service starting matches the same pattern an attacker would use for
persistence, so the mapping alone does not prove an attack — the rule level
(informational), the known service name and the success outcome are what
make this event routine.

![Document Details: routine phpsessionclean service-started event](screenshots/43-document-details-service-started.png)

![Document Details: agent kali-lab fields](screenshots/44-document-details-agent.png)

![Document Details: MITRE tactic TA0003/TA0004 and technique T1543 fields](screenshots/45-document-details-mitre-t1543.png)

### 24. Read the technique in Intelligence

Clicking **T1543** opens the technique page in Intelligence: "Create or
Modify System Process" (version 1.2). Adversaries may create or modify
system-level processes to repeatedly execute malicious payloads as part of
persistence — on Windows and Linux these are services; a service created
with administrator privileges but run as root/SYSTEM can also escalate
privileges.

The page also lists mitigations, including **M1018 User Account
Management** (least privilege, strong password policies, account lockout,
MFA for high-risk accounts), example software that uses the technique, and
the two tactics it belongs to: **TA0004 Privilege Escalation** ("the
adversary is trying to gain higher-level permissions") and **TA0003
Persistence** ("the adversary is trying to maintain their foothold").

![Technique T1543 details and description](screenshots/46-technique-t1543-details.png)

![Technique T1543 mitigations including M1018 User Account Management](screenshots/47-technique-t1543-mitigations.png)

![Technique T1543 tactics: Privilege Escalation and Persistence](screenshots/48-technique-t1543-tactics.png)

Finally, the Intelligence **Tactics** list shows all **15 tactics** with
their descriptions — Collection (TA0009), Command and Control (TA0011),
Credential Access (TA0006), Defense Impairment (TA0112), Discovery
(TA0007) and the rest. This is the map used to name activity in the lab:
for example the Part 3 fakeuser SSH finding was Discovery (TA0007) /
T1046 Network Service Discovery, while today's service events are
Persistence (TA0003) / T1543.

![Intelligence Tactics list showing all 15 tactics](screenshots/49-intelligence-tactics-list.png)

## Part 5 — Lesson 10: Decoders, rules and integrations (28 December 2026)

Every finding in Parts 1–4 passed through three layers. A **decoder** parses
a raw log line into normalized fields (user, source IP, outcome). A **rule**
defines the conditions on those fields that generate a security finding. An
**integration** groups the decoders and rules for one product or log source
(for example `system-auth`, `linux` or `aws`). This final part opens
**Ruleset Management** and reads each layer, then tests a sample log.

### 25. Decoders: how raw logs are parsed

**Ruleset management → Decoders** (Normalization) lists the decoders in the
**Standard** space: **511 enabled, 0 disabled**. The page definition says it
plainly: "A decoder defines how a raw log event is parsed and mapped to
normalized fields. Each decoder belongs to an integration."

![Opening Decoders under Ruleset management](screenshots/50-ruleset-management-decoders-menu.png)

![Decoders in Standard space: 511 enabled](screenshots/51-decoders-standard-space-511.png)

Searching `ssh` narrowed the list to 5 decoders, including
`decoder/zeek-ssh/0` (Zeek SSH logs decoder, integration `zeek`), plus
macOS, Prisma Cloud and Suricata decoders. The SSH authentication events
from this lab are handled by the `system-auth` integration, proven in the
Log test below.

![Searching ssh decoders: 5 results including zeek-ssh](screenshots/52-search-ssh-decoders.png)

### 26. Rules: how findings are generated

**Detection → Rules** lists **635 enabled rules, 0 disabled** in the
Standard space: "A rule defines the conditions under which the Wazuh engine
generates a security finding, evaluated on the fields the decoders already
normalized."

![Rules in Standard space: 635 enabled](screenshots/53-rules-635-enabled.png)

Searching `ssh` gave 9 rules across integrations, for example:

- **AWS GuardDuty brute force attack detected** — High, integration `aws`
- **SSH authorized_keys modified** — High, integration `linux`
- **SSH connection closed before authentication** — Low, integration `linux`
  (the same rule title seen on the Part 3 fakeuser finding)
- **SSH key authentication** — Informational, integration
  `normalized-authentication`

![Searching ssh rules: 9 results across integrations](screenshots/54-search-ssh-rules.png)

### 27. Read one rule in full: AWS GuardDuty brute force

Opening **AWS GuardDuty brute force attack detected** shows how much
knowledge one rule carries:

- **Level:** High · **Status:** Enabled, stable · **Space:** standard
- **Integration:** aws · **Author:** Wazuh, Inc.
- **Description:** detects GuardDuty findings indicating a brute force
  attack against AWS resources, such as SSH brute force against EC2
  instances or password spraying against IAM users, using the BruteForce
  pattern in the GuardDuty finding type name.
- **Detection condition:** `cloud.service.name: guardduty`,
  `event.kind: alert`, `rule.name|contains: BruteForce`
- **MITRE ATT&CK:** TA0006 Credential Access, **T1110 Brute Force** — the
  standard name for the same behaviour simulated with `fakeuser` in Part 1
- **Compliance:** 28 mappings (PCI DSS, HIPAA, GDPR, NIST 800-53/171, CMMC,
  NIS2, TSC, FedRAMP)
- **Tags:** attack.credential-access, attack.t1110
- **False positive case:** security scanning or penetration testing activity

![Rule details: AWS GuardDuty brute force attack detected, High](screenshots/55-rule-aws-guardduty-brute-force.png)

![Rule MITRE mapping TA0006/T1110 and compliance mappings](screenshots/56-rule-mitre-t1110-compliance.png)

![Rule tags, false positive case and references](screenshots/57-rule-tags-false-positives.png)

### 28. Log test: parse a sample SSH failure

**Log test** runs a sample event through the content loaded in a space, so
parsing and matching can be confirmed without touching the live agent. The
test used:

- **Location:** `/var/log/auth.log`
- **Integration:** `system-auth`
- **Sample log:** `Dec 26 12:00:00 kali sshd[1234]: Failed password for invalid user fakeuser from 127.0.0.1 port 50000 ssh2`

![Log test page before entering a sample](screenshots/58-log-test-empty.png)

![Log test with system-auth integration and fakeuser sample log](screenshots/59-log-test-fakeuser-sample.png)

The result: **"Parsed into 28 fields, no rules matched."** Normalization
worked — the raw line became structured fields including
`event.outcome: failure`, `event.action: authentication-failure`,
`event.category: authentication`, `event.dataset: system-auth`,
`event.reason: Failed password`, `source.ip: 127.0.0.1` and
`source.port: 50000`. The decoder chain was
`decoder/core-wazuh-message/0` → `decoder/syslog/0` →
`decoder/system-auth/0`, in the Standard space.

![Log test result: parsed into 28 fields, authentication-failure](screenshots/60-log-test-parsed-28-fields.png)

![Log test decoder chain: core-wazuh-message, syslog, system-auth](screenshots/61-log-test-decoder-chain.png)

The **Asset Traces** show the full journey: core-wazuh-message, syslog and
system-auth decoders **Success**, other decoders (dashboard, sysmon-linux,
linux-kernel, linux-systemd) **Failed** as expected for this log type, and
IOC/Geo enrichment not matching. Honest result: parsing succeeded but no
rule matched this single sample in the test, so the next troubleshooting
step is checking the Detection tab and the exact rule/detector conditions
instead of assuming a finding will fire. That distinction — parsed is not
the same as detected — is the main lesson of this part.

![Asset Traces: decoder successes and expected failures](screenshots/62-log-test-asset-traces.png)

## Results

| Check | Result |
|---|---|
| Wazuh OVA 5.0.0 running in VMware | ✅ `192.168.38.137` |
| Indexer, manager and dashboard services | ✅ all `active` |
| Agent deployed on Kali (`kali-lab`, ID 001) | ✅ registered, `active` |
| Agent disconnect detected | ✅ dashboard showed 0 of 1 active, Disconnected 1 |
| File Integrity Monitoring | ✅ create / modify / delete all detected |
| Threat Hunting | ✅ 20 events reviewed with rule titles and levels |
| Failed SSH login detection | ✅ repeated fake-user failures detected |
| MITRE ATT&CK mapping | ✅ tactics shown on Overview and agent summary |
| Endpoint patching (Part 2) | ⚠️ 1,483 upgradable packages found; 2,854 MB fetched, some archives blocked 403 by network IPS |
| CIS Configuration Assessment (Part 2) | ✅ check 36062 (Avahi not enabled) remediated Failed → **Passed** |
| Threat Hunting search (Part 3) | ✅ `fakeuser` search cut 209 hits → 5 hits; full event document read with MITRE T1046 mapping |
| MITRE ATT&CK (Part 4) | ✅ dashboard/findings/Intelligence read; T1543 mapped event explained as routine informational service activity, not an attack |
| Decoders, rules and integrations (Part 5) | ✅ 511 decoders / 635 rules explored; GuardDuty T1110 rule read in full; Log test parsed sample into 28 fields, ⚠️ no rules matched (next troubleshooting step) |

## What I learned

- How the Wazuh components fit together: agent → manager → indexer →
  dashboard, and why the dashboard complains when the manager API is not
  reachable.
- Verifying services with `systemctl` before troubleshooting the web UI.
- Deploying and confirming an agent, and reading agent status (active vs
  disconnected) as a health signal.
- Using File Integrity Monitoring to catch file creation, modification and
  deletion on an endpoint.
- Hunting through events by rule title and level, and recognising the
  failed-authentication pattern of an SSH password-guessing attempt.
- How findings map to MITRE ATT&CK tactics and compliance frameworks such
  as PCI DSS.
- The full remediation loop: find a failed CIS check in Configuration
  Assessment, fix it on the endpoint (stop + mask the service), restart the
  agent, and verify the check passes in the dashboard.
- Patching is not automatic: a network IPS can block package downloads, so
  upgrade output must be checked instead of assumed successful.
- Searching like a detective: filter hundreds of routine findings down to
  one user's events, then read the full document — original log, parsed
  fields, source, process, decoder, rule and MITRE mapping — to explain
  exactly what happened.
- MITRE ATT&CK language: tactic is why, technique is how. A technique
  mapping (for example T1543 on a routine systemd service) describes a
  behaviour pattern, not proof of an attack — rule level and context decide.
- Decoders parse, rules detect, integrations group them. Parsed is not the
  same as detected: a log can normalize into 28 fields and still match no
  rule, and Log test Asset Traces show exactly which decoders succeeded.

## Next steps

- Troubleshoot the Log test "no rules matched" result: check the Detection
  tab and the exact rule/detector conditions for SSH authentication failure.
- Add a Windows endpoint agent and compare its events with Kali.
- Create custom rules and alerts for repeated failed logins.
- Work through more failed CIS Configuration Assessment checks on the Kali
  endpoint, one remediation at a time, and review Vulnerability Detection
  findings for installed packages.
- Forward Sophos Firewall logs into Wazuh to correlate network and endpoint
  events in one dashboard.
