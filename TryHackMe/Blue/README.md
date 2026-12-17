# TryHackMe — Blue

## Windows SMB security: guided lab case study

| Field | Details |
| --- | --- |
| Author | Anjorin Olayemi Enitan — [Kingflirckz22](https://github.com/Kingflirckz22) |
| Platform | TryHackMe |
| Room | [Blue][room] |
| Completed | 17 December 2026 |
| Status | Completed |
| Exercise type | Guided Windows penetration testing lab |
| Main focus | SMB enumeration, MS17-010 / EternalBlue, session management, and credential security |

## Executive summary

I completed the Blue room as part of my penetration testing training. The exercise involved identifying an exposed Windows SMB service, investigating MS17-010, obtaining access through the lab's EternalBlue exploitation path, and examining the impact of privileged access.

During the exercise, I obtained a command shell, converted it to a Meterpreter session, verified SYSTEM-level access, completed the password-auditing task, and located the required lab flags. The main security lesson was how a remotely exploitable service can expose both system control and local credentials.

This case study connects the completed activities to their security implications and recommended controls. It documents a guided training exercise and my understanding of its results.

## Documentation and evidence

Screenshots were not retained for every stage of this exercise. This write-up is a retrospective account of my completed session. I reviewed [Jasper Alblas's Blue walkthrough][walkthrough] while preparing the documentation because its results matched my experience. Technical explanations were checked against the primary references linked below.

No original terminal transcript or screenshots are attached to this version. Session-specific addresses, process IDs, session numbers, tool versions, and timings are omitted where no retained record is available. The outcome descriptions reflect my recollection of the lab; the references explain the techniques and are not evidence of my individual execution.

## Scope and objectives

The exercise was limited to the Windows machine assigned within the TryHackMe Blue lab. The [official room][room] provides the sequence of tasks and the intended learning objectives.

My objectives were to:

- Identify reachable services and investigate the SMB exposure.
- Connect vulnerability-detection results to an appropriate lab exploitation method.
- Understand the difference between a command shell, a Meterpreter session, and the privileges associated with a session.
- Examine the effect of privileged access on local password-hash security.
- Navigate the Windows file system to complete the room objectives.
- Explain practical remediation and improve my documentation process.

## Tools and their roles

| Tool or resource | Role in the exercise |
| --- | --- |
| Nmap | Service discovery and investigation of MS17-010 using the relevant NSE check |
| Metasploit Framework | Configuration and execution of the lab's EternalBlue module; session management |
| Meterpreter | Identity and process inspection, process migration, local hash retrieval, and file navigation |
| Windows command shell | Command execution and identity verification with `whoami` |
| John the Ripper | Offline password auditing against the lab account's NT hash |
| RockYou wordlist | Password candidates for the dictionary-based audit |

Command and module names below describe the workflow. They are not a recovered command history.

## Vulnerability background

MS17-010 is a Microsoft security bulletin covering multiple Windows SMB vulnerabilities. Microsoft explains that the most severe issues permit remote code execution through specially crafted requests to an affected SMBv1 server, and rates the security update as Critical. That vendor rating is distinct from a new CVSS assessment of this lab. [Microsoft security bulletin][ms17]

The exploitation path used here was EternalBlue, through Metasploit's `exploit/windows/smb/ms17_010_eternalblue` module. [Module reference][eternalblue]

The bulletin and an individual CVE should not be treated as interchangeable identifiers. For example, Nmap's documented `smb-vuln-ms17-010` output includes CVE-2017-0143, while MS17-010 also covers CVE-2017-0144 and other SMB issues. This report identifies the detection by its script and bulletin, and the exploitation method by its module. [Nmap check][nmap-ms17] · [Microsoft bulletin][ms17]

## Methodology and outcomes

### 1. Reconnaissance and SMB investigation

I used Nmap to identify reachable services and investigated SMB on TCP port 445. The MS17-010 check indicated that the lab host was vulnerable, which directed the next stage of testing.

The relevant NSE script is `smb-vuln-ms17-010`. It evaluates the server's responses for indications that the MS17-010 fixes are missing. A reachable SMB port alone does not establish that a host is vulnerable; the detection result and subsequent lab validation provide the basis for that conclusion. [Nmap documentation][nmap-ms17]

**Outcome:** Identified the SMB exposure and the MS17-010 condition used in the room.

**Lesson:** Service discovery should lead to a specific, supported vulnerability hypothesis before exploitation is attempted.

### 2. Initial access

I selected the EternalBlue module, reviewed its options, and configured it for the assigned lab target. Following the room's exercise, I used a Windows command-shell payload and obtained a shell on the target.

The distinction between the exploit and payload matters: the exploit exercises the vulnerability, while the payload determines the functionality delivered after successful exploitation. The room deliberately includes a command-shell stage before the Meterpreter conversion. [Official task sequence][room] · [EternalBlue module][eternalblue]

**Outcome:** Obtained command execution on the lab host.

**Security implication:** A network service vulnerability provided an entry point to the system without first recovering a user's password.

### 3. Session conversion and privilege verification

I converted the existing shell to Meterpreter using `post/multi/manage/shell_to_meterpreter`, selected the resulting session, and verified that access was running in the `NT AUTHORITY\SYSTEM` context.

Two settings refer to different things:

| Setting | Meaning in this workflow |
| --- | --- |
| `RHOSTS` | The remote lab target configured for the exploitation module |
| `SESSION` | The existing session selected for the shell-conversion module |

The conversion creates a Meterpreter session from existing access. Its success does not, by itself, demonstrate an increase in operating-system privileges. A separate identity check establishes the security context. [Metasploit shell-conversion documentation][upgrade]

I also enumerated processes and completed the process-migration task. Migration moves Meterpreter to another process. In this write-up, it is recorded as a session-management activity; the confirmed SYSTEM identity is the relevant privilege outcome. Rapid7 documents `getsystem` as an attempt to obtain SYSTEM privileges, rather than an identity-checking command. [Meterpreter command reference][meterpreter]

**Outcome:** Established a Meterpreter session, confirmed SYSTEM access, and practiced process inspection and migration.

**Lesson:** Session type, process context, and account privileges are related but distinct concepts.

### 4. Credential security assessment

With privileged access, I retrieved the lab's local account password hashes and completed the offline password-auditing task using John the Ripper and the RockYou wordlist. A password for the lab's non-default account was recovered.

Meterpreter's `hashdump` retrieves local password-hash records from the SAM database; it does not directly display every plaintext password. The subsequent cracking step tests password candidates against the selected hash. [Meterpreter reference][meterpreter] · [John usage examples][john-examples]

For the Windows NT hash used in this workflow, John's `nt` format is relevant in a build that supports it, such as Jumbo. Selecting the correct hash type is part of interpreting the data correctly. [John FAQ][john-faq]

**Outcome:** Demonstrated that the lab account's password was recoverable through offline dictionary testing. The password, hash, and recovery timing are not included in this public report.

**Security implication:** Host compromise can expose material for further credential attacks. This exercise does not establish that credentials were reused on any other system.

### 5. File-system enumeration

I navigated the target's file system and located the required room flags. The task reinforced how privileged access changes which system and user locations can be inspected. The official room uses these flags to introduce significant Windows file locations. [Room objectives][room]

**Outcome:** Completed the file-discovery tasks. Flag values are omitted from the public write-up.

## Findings and security implications

### Finding 1 — Remotely exploitable SMBv1 service

**Affected component:** The Windows SMB service on the assigned Blue machine.

**Basis:** The MS17-010 detection and successful lab exploitation described above. Original tool output is not attached to this version.

**Impact demonstrated:** Remote command execution and SYSTEM-level access on the lab target.

**Remediation priority:** Immediate, as a qualitative judgment for this scenario. The combination of network reachability and privileged code execution warrants prioritizing this issue. No independent CVSS score is assigned here.

**Recommended action:** Apply the relevant security updates, retire SMBv1 where feasible, and limit SMB reachability to required systems. See the remediation plan below.

### Observation 2 — Recoverable local-account password

**Affected component:** A local account used in the lab.

**Basis:** Successful password recovery during the room's offline auditing task.

**Impact demonstrated:** A recoverable credential after access to the account's hash. Obtaining the hash was an effect of privileged host access, rather than a separately demonstrated unauthenticated vulnerability.

**Recommended action:** Use long, unique passwords; prevent password reuse; and replace exposed credentials after addressing the host compromise. Credential reuse elsewhere is a potential consequence, not an outcome tested in this exercise.

## Remediation plan

The following actions are recommendations for a comparable affected environment. This write-up does not contain a remediation retest.

| Priority | Recommended action | Intended result |
| --- | --- | --- |
| Immediate | Apply applicable MS17-010 fixes and maintain current security updates | Address the vulnerable SMB implementation |
| Immediate | Remove or disable SMBv1 after reviewing application dependencies | Retire the legacy protocol where it is no longer required |
| High | Restrict SMB traffic to required hosts and network segments | Reduce the number of systems that can reach the service |
| High | Replace exposed credentials and require long, unique passwords | Reduce the impact of credential disclosure and reuse |
| Ongoing | Monitor suspicious SMB activity and unexpected access to credential material | Improve the chance of detecting exploitation or its effects |
| Validation | Check patch and protocol configuration, review network restrictions, and repeat an authorized vulnerability check | Confirm that the relevant exposure has been addressed |

The patching and SMBv1 recommendations follow Microsoft's bulletin. The network, credential, monitoring, and validation items are my proposed controls based on the observed lab attack path. A negative network scan alone should be interpreted alongside the host configuration and the scanner's ability to reach the service. [Microsoft guidance][ms17]

## Lessons learned and documentation improvements

- **Enumeration supports decisions.** The service and vulnerability results provided a reason to select the EternalBlue path.
- **Access and elevation require precise descriptions.** A more capable session does not automatically mean a more privileged account.
- **Password hashing does not eliminate password risk.** A weak password can still be recovered when an attacker obtains its hash and tests suitable candidates.
- **Remediation should address the entry point and its consequences.** Fixing SMB exposure and responding to credential disclosure are separate actions.
- **Evidence collection belongs within the exercise.** Retaining screenshots and text logs as each phase completes will make future write-ups easier to verify.

For future labs, I will save native tool output, capture a small set of meaningful screenshots, and write brief observations before the session ends. Nmap supports saving readable output with `-oN` and multiple output formats with `-oA`. [Nmap output documentation][nmap-output]

Any original completion or terminal evidence added later will be identified by the stage it supports. The current version remains a written account with the evidence limitations stated above.

## References and acknowledgement

- [TryHackMe — Blue][room]: official lab instructions and objectives.
- [Jasper Alblas — TryHackMe: Blue walkthrough][walkthrough]: reference consulted when preparing this documentation.
- [Microsoft — Security Bulletin MS17-010][ms17]: vulnerability scope, vendor severity, and mitigation guidance.
- [Nmap — smb-vuln-ms17-010][nmap-ms17]: detection purpose and documented output.
- [Rapid7 — EternalBlue module][eternalblue]: exploitation module reference.
- [Metasploit — Upgrading shells to Meterpreter][upgrade]: session conversion and session selection.
- [Rapid7 — Manage Meterpreter and shell sessions][meterpreter]: command behavior and session operations.
- [Openwall — John the Ripper FAQ][john-faq]: NT hash format support.
- [Openwall — John the Ripper usage examples][john-examples]: password-auditing concepts and usage.
- [Nmap — Output options][nmap-output]: retaining scan results for future documentation.

All practical activity described here took place within the authorized TryHackMe training environment.

[room]: https://tryhackme.com/room/blue
[walkthrough]: https://www.jalblas.com/blog/tryhackme-blue-walkthrough/
[ms17]: https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010
[nmap-ms17]: https://nmap.org/nsedoc/scripts/smb-vuln-ms17-010.html
[eternalblue]: https://www.rapid7.com/db/modules/exploit/windows/smb/ms17_010_eternalblue/
[upgrade]: https://docs.metasploit.com/docs/pentesting/metasploit-guide-upgrading-shells-to-meterpreter.html
[meterpreter]: https://docs.rapid7.com/metasploit/manage-meterpreter-and-shell-sessions/
[john-faq]: https://openwall.com/john/doc/FAQ.shtml
[john-examples]: https://www.openwall.com/john/doc/EXAMPLES.shtml
[nmap-output]: https://nmap.org/book/man-output.html
