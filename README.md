# SSH Honeypot and Brute-Force Detection with Wazuh SIEM

A lab-based cybersecurity project integrating a lightweight SSH honeypot with Wazuh SIEM to collect suspicious SSH login activity, decode honeypot events, and generate alerts for repeated login attempts from the same source IP.

> **Project scope:** This is an isolated educational lab and portfolio demonstration. It demonstrates event collection, custom decoding, rule-based detection, and alert visibility. It is not an internet-facing production honeypot or an automated attack-blocking system.

## 1. Project Objectives

- Deploy a lightweight SSH honeypot on an Ubuntu VM.
- Generate controlled SSH connection and login-attempt activity from a Kali Linux VM.
- Forward Ubuntu system logs to a Wazuh manager through the Wazuh agent and journald.
- Create custom Wazuh decoders for honeypot login attempts and incomplete SSH identification events.
- Create custom Wazuh rules, including a same-source-IP correlation rule for repeated login attempts.
- Prevent submitted passwords from being recorded in honeypot logs by modifying the logging statement to emit `[REDACTED]`.
- Validate detection using `wazuh-logtest` and verify alerts in the Wazuh Dashboard.

## 2. Lab Architecture

```mermaid
flowchart TB
    subgraph LAB["Isolated VirtualBox Host-Only Network"]
        K["Kali Linux VM<br/>Attacker / Test Client<br/>192.168.56.102"]
        H["Ubuntu VM<br/>Tiny SSH Honeypot<br/>192.168.56.101:2222"]
        K -->|"SSH login attempts<br/>TCP 2222"| H
    end

    H -->|"Syslog events"| J["Ubuntu journald<br/>Passwords redacted"]

    subgraph WAZUH["Wazuh SIEM — Docker on Ubuntu"]
        A["Wazuh Agent<br/>Journald log collection"]
        M["Wazuh Manager<br/>Event analysis"]
        D["Custom Decoders<br/>Login and scan parsing"]
        R["Custom Detection Rules"]
        R1["Rule 100010<br/>SSH login attempt"]
        R2["Rule 100011<br/>Missing SSH identification"]
        R3["Rule 100012<br/>5 login events from same IP<br/>within 60 seconds"]

        A --> M
        M --> D
        D --> R
        R --> R1
        R --> R2
        R --> R3
    end

    J --> A

    R1 --> AL["Generated Security Alerts"]
    R2 --> AL
    R3 --> AL

    AL --> I["Wazuh Indexer"]
    I --> DASH["Wazuh Dashboard<br/>Windows Host Browser<br/>https://localhost"]

    classDef attacker fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef honeypot fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef detection fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef dashboard fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class K attacker
    class H,J honeypot
    class D,R,R1,R2,R3,AL detection
    class DASH,I dashboard
```

### Lab Network

| System | Role | Host-only IP / endpoint |
|---|---|---|
| Ubuntu VM | Honeypot host and Wazuh agent | `192.168.56.101` |
| Kali VM | Controlled test client | `192.168.56.102` |
| Tiny SSH Honeypot | SSH listener | `192.168.56.101:2222` |
| Wazuh Dashboard | Alert review | `https://localhost` on Windows host |

The lab uses a VirtualBox host-only network for communication between the VMs. Keep the honeypot isolated; do not expose port `2222` to the public internet.

## 3. Technology Stack

- Ubuntu Linux
- Kali Linux
- Oracle VirtualBox
- Tiny SSH Honeypot
- CMake and a C compiler
- Wazuh 4.12.0
- Wazuh Agent, Manager, Indexer and Dashboard
- Docker
- Custom Wazuh XML decoders and rules
- SSH, `journalctl`, `systemctl`, `ss` and `wazuh-logtest`

## 4. Detection Workflow

1. A test client on Kali connects to the honeypot at `192.168.56.101:2222`.
2. The honeypot records connection and login-attempt events in the Ubuntu system journal.
3. The Wazuh agent collects journald events and sends them to the Wazuh manager.
4. A custom parent decoder identifies the `tiny-ssh-honeypot` program name.
5. Child decoders extract fields from login-attempt and missing-identification-string events.
6. Custom rules classify individual events and correlate repeated login attempts from the same source IP.
7. Alerts become searchable in the Wazuh Dashboard.

## 5. Custom Wazuh Decoders

Configuration: `configs/wazuh/decoders/tiny_ssh_honeypot_decoders.xml`

| Decoder | Purpose | Fields extracted |
|---|---|---|
| `tiny-ssh-honeypot` | Identifies honeypot log events by program name | Parent decoder |
| `tiny-ssh-honeypot-login` | Parses SSH login-attempt events | `srcip`, `srcport`, `dstip`, `dstport`, `srcuser` |
| `tiny-ssh-honeypot-scan` | Parses events where an SSH identification string was not received | `srcip`, `srcport`, `dstip`, `dstport` |

The login decoder does not extract the password field.

## 6. Custom Wazuh Rules

Configuration: `configs/wazuh/rules/tiny_ssh_honeypot_rules.xml`

| Rule ID | Level | Detection |
|---|---:|---|
| `100010` | 7 | Individual SSH honeypot login attempt |
| `100011` | 5 | SSH connection did not provide an identification string |
| `100012` | 10 | Possible brute-force activity: five matching login events from the same source IP within 60 seconds |

Rule `100012` uses rule `100010` as its matching event, `frequency="5"`, `timeframe="60"` and `<same_srcip />` correlation.

The alert indicates possible brute-force activity; it does not prove the source's intent.

## 7. Security Improvement: Password Redaction

The upstream honeypot's original login logging statement included the submitted password in the log message.

For this lab, the logging statement was modified so that it writes the literal text `[REDACTED]` instead of the supplied password. The password is no longer passed as a formatting argument to that `syslog()` call.

The change is preserved as a patch:

`patches/password-redaction.patch`

To apply the patch to a compatible checkout of the upstream source, run from the root of that checkout:

```bash
git apply /path/to/password-redaction.patch
```

After applying the patch, rebuild the honeypot and verify that newly generated logs contain `password: [REDACTED]`.

Do not use real or reused passwords in honeypot testing. This change protects this log message; it is not a substitute for reviewing all logging paths and handling collected logs securely.

## 8. Repository Structure

```text
.
├── architecture/
├── configs/
│   └── wazuh/
│       ├── decoders/
│       └── rules/
├── docs/
├── licenses/
├── patches/
└── screenshots/
```

## 9. Evidence Screenshots

The `screenshots/` directory contains evidence from the lab, including:

- Ubuntu and Kali network configuration
- VirtualBox lab environment
- Honeypot listening on port `2222`
- Kali SSH connection to the honeypot
- Honeypot logs with password redaction
- Wazuh agent status
- Custom Wazuh decoders and rules
- Brute-force correlation test output (two screenshots showing the full output)
- Wazuh Dashboard login-attempt and brute-force alerts

## 10. Reproducing the Lab

The following is a high-level reproduction outline. Adapt package installation and Wazuh deployment steps to the target Ubuntu release and your own lab environment.

### Step 1: Prepare the isolated VM network

Create Ubuntu and Kali VMs in VirtualBox and attach both to the same host-only network.

In this documented lab:

- Ubuntu: `192.168.56.101`
- Kali: `192.168.56.102`

Confirm connectivity before testing.

### Step 2: Build the honeypot

Clone the upstream project and build it with CMake:

```bash
git clone https://github.com/sjinks/tiny-ssh-honeypot.git
cd tiny-ssh-honeypot
cmake -S . -B build
cmake --build build -j2
```

Apply the password-redaction patch before building if starting from an unmodified compatible checkout.

### Step 3: Run the honeypot on Ubuntu

```bash
sudo ./build/tiny-ssh-honeypot -b 192.168.56.101 -p 2222
```

Keep the honeypot bound to the isolated lab interface. Confirm the listener with:

```bash
sudo ss -lntp | grep ':2222'
```

### Step 4: Configure Wazuh log collection and detection

Install and connect the Wazuh agent to your Wazuh manager, and configure journald collection on the Ubuntu agent.

Deploy the decoder and rule files from `configs/wazuh/` to the corresponding Wazuh manager directories. Validate the configuration and restart the manager as required by the Wazuh version and deployment method.

### Step 5: Generate controlled test events

From Kali, connect to the honeypot using a dummy username and dummy password only:

```bash
ssh -p 2222 admin@192.168.56.101
```

Use repeated controlled attempts to test the correlation rule. Do not enter real credentials.

### Step 6: Validate and investigate alerts

Use Wazuh's `wazuh-logtest` utility to validate decoder and rule matching. Then inspect the Wazuh Dashboard for rule IDs `100010` and `100012`.

The included screenshots show the successful lab validation performed for this project.

## 11. Validation Results

- The honeypot listener was verified on TCP port `2222`.
- Honeypot login-attempt events were decoded by the custom login decoder.
- Missing SSH identification-string events were handled by the custom scan decoder.
- Rule `100012` was validated with five matching events from the same source IP within the configured 60-second window.
- A live Level 10 brute-force alert was observed in the Wazuh manager alert output and Wazuh Dashboard during the lab test.
- Honeypot log output showed the submitted password field as `[REDACTED]`.

## 12. Limitations and Safe-Use Notes

- This is a controlled educational lab, not a production deployment or a guarantee of attack prevention.
- The honeypot is intended for an isolated test network. Do not expose it publicly without a separate security, legal and operational review.
- Use dummy credentials only. Never collect, publish or commit real passwords, API keys, tokens, private keys or other secrets.
- Source IP addresses in a lab indicate the observed connection source; they do not independently establish a person's identity.
- Rule `100012` is a heuristic alert based on event frequency and source IP. Legitimate repeated connections can also match it.
- The screenshots document one lab environment. IP addresses, paths and deployment details may need adjustment in another environment.

## 13. Credits and Licensing

The SSH honeypot component is based on [tiny-ssh-honeypot](https://github.com/sjinks/tiny-ssh-honeypot) by Volodymyr Kolesnykov.

The upstream project includes an MIT License; its original license notice is retained in:

`licenses/tiny-ssh-honeypot-MIT-LICENSE.txt`

The custom Wazuh decoder and rule files, password-redaction patch, lab configuration and documentation are project-specific additions. The upstream MIT license should not be interpreted as automatically licensing every separately authored project asset. Add an explicit license for your own contributions if you choose to publish them under one.
