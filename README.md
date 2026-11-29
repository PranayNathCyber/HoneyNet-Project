# HoneyNet — Cybersecurity Honeypot and Attack Analysis Platform

**University of North Texas (UNT)**  
**CSCE 5585 — Network Security**  
**Group 5 | Fall 2026**

## Project Overview

HoneyNet is a cybersecurity platform designed to simulate, capture, monitor, and analyze suspicious network activity within a controlled laboratory environment.

The platform combines Cowrie, OpenCanary, and Wazuh SIEM to demonstrate proactive threat detection, attack behavior analysis, structured event logging, and centralized security monitoring.

## Project Objectives

- Establish a safe and isolated environment for attack simulation.
- Capture suspicious login attempts and attacker commands.
- Monitor unauthorized network service interactions.
- Centralize security events using Wazuh SIEM.
- Analyze attacker behavior and evaluate threat detection capabilities.
- Demonstrate the practical applications of honeypot technologies in cybersecurity.

## System Architecture

![HoneyNet System Architecture](System%20Architecture%20Design.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Cowrie | SSH and Telnet honeypot |
| OpenCanary | Multi-service honeypot |
| Wazuh SIEM | Centralized threat detection and monitoring |
| Kali Linux | Controlled attack simulation |
| Ubuntu Server | Cowrie honeypot hosting |
| Oracle VirtualBox | Virtualized laboratory environment |
| Tailscale | Private cross-system connectivity |
| Python | Automation and threat intelligence enrichment |

## How the System Works

1. Kali Linux generates controlled attack traffic.
2. Cowrie and OpenCanary capture suspicious interactions.
3. Honeypots record attack activity in structured logs.
4. Wazuh collects and analyzes security events.
5. Security alerts and attack information are displayed through the Wazuh dashboard.

## Team Members and Contributions

| Team Member | Responsibilities |
|---|---|
| Pranay Nath | Cowrie deployment, Ubuntu configuration, Kali attack simulation, log analysis, and system architecture |
| Kailebe Hayes | OpenCanary deployment, service monitoring, event logging, and automated email notifications |
| Michael Garcia | Wazuh SIEM deployment, centralized security monitoring, and alert analysis |

## Individual Contribution — Pranay Nath

My contribution focuses on deploying, configuring, and testing the Cowrie honeypot using Ubuntu Server and Kali Linux.

### Implementation Files

- [Cowrie Implementation Documentation](Cowrie/README.md)
- [Ubuntu and Kali Commands](Cowrie/Ubuntu_Kali_Commands.txt)
- [System Architecture Diagram](System%20Architecture%20Design.png)

### Verified Local Testing Results

- Successful deployment of Cowrie as a systemd service.
- Kali-to-Ubuntu connectivity with 0% packet loss during testing.
- Successful controlled SSH attack simulation.
- Captured login attempts and attacker commands.
- Structured JSON attack event collection.
- Tailscale configuration for private connectivity.

## Problems Addressed

- Safe attack simulation without targeting production systems.
- Collection of structured attack evidence.
- Improved visibility into attacker behavior.
- Isolation of simulated malicious network traffic.
- Repeatable security testing and analysis.
- Centralized security monitoring through SIEM integration.

## Security and Ethical Considerations

All attack simulations were conducted within an authorized and controlled laboratory environment for academic and educational purposes.

Passwords, authentication tokens, private keys, and other sensitive credentials must not be published in this repository.

## Acknowledgments

This project was developed collaboratively by Group 5 as part of CSCE 5585 — Network Security at the University of North Texas.

This repository is forked from the original repository created by Kailebe Hayes. Original contributor attribution and OpenCanary documentation are preserved.

Original repository:
https://github.com/Kay30000/Honeypot_Project_Design-Structure

---

The following section contains the original OpenCanary implementation documentation contributed by Kailebe Hayes.



# OpenCanary Honeypot — Kali Linux
## Project Overview

This project implements OpenCanary on Kali Linux to detect unauthorized network service interactions and send automated email notifications through Gmail SMTP.

OpenCanary simulates network services and records suspicious activity, allowing users to monitor attempted connections and authentication attempts.

## Features

- SSH honeypot monitoring on port 22
- FTP honeypot monitoring on port 21
- Telnet honeypot monitoring on port 23
- MySQL honeypot monitoring on port 3306
- Automated Gmail email notifications
- Local JSON event logging
- Windows-to-Kali connectivity testing
- VirtualBox NAT and Host-only networking

## 1. System Requirements

- Kali Linux installed in VirtualBox
- Python 3, pip, and Python virtual environment
- OpenCanary
- Gmail account with 2-Step Verification enabled
- Google App Password
- Windows host for testing

## 2. Install OpenCanary on Kali Linux

Update Kali Linux and install the required Python packages.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install python3 python3-pip python3-venv -y
```

Create and activate a Python virtual environment.

```bash
cd /home/kali
python3 -m venv env
source env/bin/activate
```

Install OpenCanary.

```bash
pip install opencanary
```

Verify the installation.

```bash
which opencanaryd
pip show opencanary
```

Create the default configuration.

```bash
opencanaryd --copyconfig
```

If needed, create the system configuration directory and copy the generated configuration into it.

```bash
sudo mkdir -p /etc/opencanaryd
sudo cp ~/.opencanary.conf /etc/opencanaryd/opencanary.conf
```

If a working configuration already exists, do not overwrite it.

## 3. Configure OpenCanary Services

Open the configuration file.

```bash
sudo nano /etc/opencanaryd/opencanary.conf
```

Enable the following services within the existing JSON configuration.

```json
"ftp.enabled": true,
"ftp.port": 21,
"ssh.enabled": true,
"ssh.port": 22,
"telnet.enabled": true,
"telnet.port": 23,
"mysql.enabled": true,
"mysql.port": 3306
```

Save using `Ctrl + O`, `Enter`, and `Ctrl + X`.

## 4. Configure Gmail Email Notifications

### Generate a Google App Password

1. Enable 2-Step Verification on your Google account.
2. Visit https://myaccount.google.com/apppasswords.
3. Generate a 16-character App Password for OpenCanary.

### Modify the OpenCanary Logger

Open the configuration file.

```bash
sudo nano /etc/opencanaryd/opencanary.conf
```

Locate the `logger` section and configure its `handlers` object.

```json
"handlers": {
    "console": {
        "class": "logging.StreamHandler",
        "stream": "ext://sys.stdout"
    },
    "file": {
        "class": "logging.FileHandler",
        "filename": "/var/tmp/opencanary.log"
    },
    "SMTP": {
        "class": "logging.handlers.SMTPHandler",
        "mailhost": ["smtp.gmail.com", 587],
        "fromaddr": "YOUR_EMAIL@gmail.com",
        "toaddrs": ["RECIPIENT_EMAIL@example.com"],
        "subject": "OpenCanary Security Alert",
        "credentials": [
            "YOUR_EMAIL@gmail.com",
            "YOUR_GOOGLE_APP_PASSWORD"
        ],
        "secure": []
    }
}
```

Replace the placeholders with your email addresses and Google App Password.

Ensure the existing logger configuration includes `"SMTP"` in its enabled handler list.

**Security:** Never upload a configuration containing your actual App Password to GitHub.

## 5. Validate and Start OpenCanary

Check that the configuration contains valid JSON.

```bash
python3 -m json.tool /etc/opencanaryd/opencanary.conf
```

Start OpenCanary using the Python virtual environment.

```bash
cd /home/kali
source env/bin/activate
sudo /home/kali/env/bin/opencanaryd --dev
```

Verify the listening ports.

```bash
sudo ss -ltnp
```

## 6. Test Email Notifications

From Windows PowerShell, replace `<KALI-IP>` with the Kali VM's Host-only IP address.

```powershell
ssh admin@<KALI-IP>
```

Enter a fake password to generate an authentication attempt.

On Kali, monitor the OpenCanary logs.

```bash
sudo tail -f /var/tmp/opencanary.log
```

When OpenCanary detects the interaction, it records the event and sends an email through the configured Gmail SMTP handler.

The notification subject is:

```text
OpenCanary Security Alert
```

## Project Outcome

OpenCanary was successfully installed on Kali Linux and configured to monitor SSH, FTP, Telnet, and MySQL interactions. Gmail SMTP integration enabled automated security alerts, while local logging provided a record of detected activity.

This setup provides a foundation for future integration with web honeypots and security monitoring tools.
