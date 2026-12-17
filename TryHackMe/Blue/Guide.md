### Command reference — setup, discovery, and observation

These are suggested commands for a new lab run. They are not a reconstructed transcript of my original completion.

This reference covers preparation, service discovery, read-only observations, and documentation. Follow the [official Blue room](https://tryhackme.com/room/blue) for its exploitation, session-conversion, process-migration, and credential-auditing tasks.

#### Before the room — prepare an evidence folder

**Run in:** Your Kali or AttackBox terminal.

```bash
BLUE_RUN_DIR="$HOME/thm-blue-evidence/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BLUE_RUN_DIR/screenshots"
cd "$BLUE_RUN_DIR"
date -Is | tee run-start.txt
uname -sr | tee local-os.txt
nmap --version | tee nmap-version.txt
```

This creates a folder named for the current run and records:

- The run's start time.
- The local Linux kernel information.
- The installed Nmap version.

Keep using this directory for the Linux commands below.

To inspect your local network configuration:

```bash
ip -brief address
ip route
```

These commands display your own machine's network interfaces and routing. They do not, by themselves, confirm that the Blue target is reachable.

#### Task 1 — record a basic service inventory

**Run in:** Your Kali or AttackBox terminal, after starting your assigned Blue machine and connecting to the lab network.

Replace `LAB_TARGET_IP` with the current address displayed for your own room instance.

```bash
nmap -Pn -sV -oN services.txt LAB_TARGET_IP
```

| Part | Purpose |
| --- | --- |
| `-Pn` | Skip the host-discovery stage and attempt the scan against the specified target. |
| `-sV` | Probe discovered services to identify service and version information. |
| `-oN services.txt` | Save readable results in the current evidence folder. |

Blue does not respond to ICMP ping, according to the room instructions. Skipping host discovery does not fix an incorrect address or disconnected VPN.

This basic service scan does not establish whether MS17-010 is present. Use the official task for its vulnerability-assessment exercise.

Review your saved inventory locally:

```bash
less services.txt
```

Press `q` to leave the viewer.

In your notes, record:

- Which ports were reported as open.
- Which services were identified.
- What information the scan provided.
- What remains uncertain or untested.

References:

- [Nmap host discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap service detection](https://nmap.org/book/man-version-detection.html)
- [Nmap output options](https://nmap.org/book/man-output.html)

#### Task 2 — initial-access exercise

Complete the interactive instructions under **Task 2: Gain Access** in the [official Blue room](https://tryhackme.com/room/blue).

For your notes, record:

- Whether the exercise produced an interactive session.
- The type of session obtained.
- The evidence you captured.
- The security implication of that access.

The commands in the next section apply once the lab has already provided access to a Windows command shell.

#### Task 3 — observe identity and system state

**Run in:** An existing Windows CMD session on your assigned lab machine.

These are Windows CMD commands. The Kali terminal and Meterpreter prompt have different command sets.

```cmd
whoami
ver
tasklist
```

| Command | What it shows |
| --- | --- |
| `whoami` | The account identity under which the current command shell runs. |
| `ver` | The Windows version reported by the command interpreter. |
| `tasklist` | A list of running processes. |

Record the identity actually displayed.

These commands observe existing access and do not elevate privileges. Process listing is distinct from the room's process-migration exercise.

Capture the relevant output or copy it into your local notes.

**Evidence location:** Redirection entered inside Windows CMD writes on the Windows machine. Use your local notes or screenshots when collecting evidence on Kali or your host computer.

References:

- [Microsoft whoami documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Microsoft tasklist documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist)

#### Task 4 — credential-security exercise

Use **Task 4: Cracking** in the [official Blue room](https://tryhackme.com/room/blue) for the interactive exercise.

In your public notes, explain:

- The type of credential material studied.
- The difference between a password hash and a plaintext password.
- The purpose of offline password auditing.
- The outcome of the exercise.
- The recommended defensive controls.

Keep recovered credentials and raw password hashes out of the published write-up.

#### Task 5 — basic Windows directory navigation

**Run in:** Your existing Windows CMD session.

Display your current directory and list its contents:

```cmd
cd
dir
```

| Command | Purpose |
| --- | --- |
| `cd` | Display the current directory when used without arguments. |
| `dir` | List the current directory's visible files and folders. |

To move to the parent directory:

```cmd
cd ..
```

Use the room's hints for its file-location tasks.

Record your observations and the purpose of each location without publishing the flag answers.

References:

- [Microsoft cd documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd)
- [Microsoft dir documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir)

#### Finish — write your observations locally

**Run in:** Your original Kali or AttackBox terminal, in the evidence folder created earlier.

```bash
nano notes.md
```

Use this structure for each stage:

```text
Stage:
Run date:
Terminal/environment:
Purpose:
Observed result:
Evidence filename:
Interpretation:
Recommended remediation:
```

Save and close Nano:

1. Press `Ctrl+O`.
2. Press Enter to confirm the filename.
3. Press `Ctrl+X`.

Copy your evidence to your own computer before a temporary AttackBox session ends. Review the public copies before uploading them to GitHub.

If you collect screenshots during a later repeat of the room, label them with that run's date.
