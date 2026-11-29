# Cowrie Honeypot Implementation

## Project Information

- Project: Cybersecurity Honeypot and Attack Analysis Platform (HoneyNet)
- Course: CSCE 5585 - Network Security
- University: University of North Texas
- Group: 5
- Contributor: Pranay Nath

## Overview

This component of HoneyNet focuses on deploying a Cowrie honeypot to capture suspicious SSH and Telnet activity within a controlled virtual network environment.

Kali Linux is used as the attacker machine, while Ubuntu Server hosts the Cowrie honeypot.

## Technologies Used

- Ubuntu Server
- Kali Linux
- Cowrie Honeypot
- Oracle VirtualBox
- Python 3
- Tailscale
- Wazuh SIEM
- Nmap
- SSH and Telnet

## Network Configuration

| Component | Configuration |
|---|---|
| Attacker Machine | Kali Linux |
| Honeypot Server | Ubuntu Server |
| Kali IP | 192.168.10.20 |
| Cowrie IP | 192.168.10.10 |
| Cowrie SSH Port | 2222 |
| Virtualization | VirtualBox |

## Implementation

1. Configured Ubuntu Server and Kali Linux virtual machines.
2. Established an isolated virtual network.
3. Installed and configured Cowrie.
4. Configured Cowrie as a systemd service.
5. Verified connectivity between Kali and Ubuntu.
6. Performed controlled SSH attack simulations.
7. Monitored and analyzed Cowrie JSON logs.
8. Configured Tailscale for cross-system communication.

## Testing and Verification

### Ubuntu Server - Cowrie Status

```bash
sudo systemctl status cowrie --no-pager
```

### Kali Linux - Network Connectivity

```bash
ping -c 4 192.168.10.10
```

Result: Four successful replies with 0% packet loss.

### Kali Linux - SSH Simulation

```bash
ssh -p 2222 root@192.168.10.10
```

Commands executed within the simulated Cowrie shell:

```bash
whoami
pwd
uname -a
```

### Ubuntu Server - Log Analysis

```bash
sudo tail -n 20 /home/cowrie/cowrie/var/log/cowrie/cowrie.json
```

Recorded events include:

- cowrie.session.connect
- cowrie.client.version
- cowrie.login.success
- cowrie.command.input

### Tailscale Verification

```bash
tailscale status
tailscale ip -4
```

## Individual Contributions

- Cowrie honeypot deployment and configuration.
- Kali Linux attacker environment setup.
- Virtual network configuration.
- Controlled attack simulation.
- Attack log collection and analysis.
- Tailscale configuration.
- Contribution to the overall HoneyNet system architecture.

## Security Considerations

All attack simulations were conducted within an authorized and controlled laboratory environment for educational purposes.

## Conclusion

The Cowrie implementation successfully demonstrated controlled attack simulation, network connectivity, and structured attack evidence collection. This component supports the broader HoneyNet architecture alongside OpenCanary and Wazuh SIEM.
