# Home SIEM Lab: Wazuh on Proxmox

A self-hosted security monitoring lab. A Wazuh server runs in a VM on an
isolated Lab VLAN behind an OPNsense firewall, and a Windows endpoint reports
its security events to it. This project builds on my
[home network monitoring project](../README.md) (VLANs, firewall policy,
Proxmox host).

## What it shows

Windows endpoint `aero-win` (agent 001) forwarding events to the Wazuh server:

![Threat Hunting events for aero-win](docs/wazuh-events.png)

*Threat Hunting > Events: 502 events from the endpoint in 24 hours, including
logon/logoff activity (rules 67022, 67023, 67028) and a "User account changed"
alert (rule 60110, level 8).*

![Wazuh dashboard for aero-win](docs/wazuh-dashboard.png)

*Dashboard for the same agent: 502 total alerts, 0 at level 12 or above,
2 authentication failures. The largest rule groups are Security Configuration
Assessment (`sca`, CIS Microsoft Windows benchmark checks), `windows`, `WEF`
and `windows_security`. Events are also tagged against PCI DSS requirements
(2.2, 10.2.4, 10.2.5, 10.2.6, 10.6.1).*

## Architecture

```
 Windows endpoint (Trusted VLAN 10)
   Wazuh agent  ──── 1514/1515 ────►  Wazuh server VM (Lab VLAN 30, 10.10.30.10)
                                        manager + indexer + dashboard
                                              ▲
 Browser (Trusted VLAN) ── HTTPS 443 ─────────┘

 OPNsense (VM on Proxmox) routes and firewalls VLANs 10 / 20 / 30
```

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE on a Ryzen 5 5500U laptop, 12 GB RAM |
| Wazuh VM | Ubuntu Server 26.04 LTS, 4 vCPU, 6 GB RAM, 60 GB disk |
| Network | VLAN-aware bridge, VLAN tag 30, static IP 10.10.30.10 |
| Wazuh version | 4.14.11, single-node install (manager, indexer, dashboard, Filebeat) |
| Agent | Wazuh agent on a Windows 11 laptop |

The Trusted VLAN can reach the Lab VLAN. The Lab VLAN is blocked from other
private ranges by the firewall policy, so the SIEM can't be used to pivot
into the rest of the network.

## Skills demonstrated

- Deploying and administering a SIEM (Wazuh manager, indexer, dashboard)
- Endpoint monitoring: agent enrolment and Windows event collection
- Reading alerts and rule data: rule IDs, severity levels, rule groups
- Compliance-oriented monitoring: SCA (CIS benchmark) results and PCI DSS tagging
- Linux administration: LVM, systemd, netplan, package and dependency recovery
- Network segmentation with VLANs and firewall policy
- Troubleshooting with logs rather than guesswork

## Setup summary

1. Create the VM on the Lab VLAN bridge (tag 30), install Ubuntu Server.
2. Give it a static IP with netplan (`10.10.30.10/24`, gateway and DNS
   `10.10.30.1`) and disable cloud-init network config.
3. Extend the root logical volume to use the full disk
   (`lvextend -r -l +100%FREE`).
4. Install Wazuh with the all-in-one assistant:
   `curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash wazuh-install.sh -a`
5. Change the default credentials with `wazuh-passwords-tool.sh`, then restart
   Filebeat and the dashboard.
6. In the dashboard, open **Agents > Deploy new agent**, run the generated
   command on the endpoint, and start the `WazuhSvc` service.

Credentials and the install archive (`wazuh-install-files.tar`, which holds
certificates and keys) are kept out of this repository.

## Lessons learned

- **Unsupported OS, and it still worked.** Ubuntu 26.04 is not on Wazuh's
  supported list (it lists 16.04 to 24.04). The installer warns about it, and
  the install succeeded once the real problems below were fixed. A supported
  LTS would be the safer choice for a long-lived deployment.
- **The first install failed at the dashboard step and rolled back.** The log
  showed `No space left on device`: Ubuntu's installer had allocated only half
  the disk to the root volume. Extending the logical volume fixed it.
- **A failed rollback left a half-removed package.** The manager package was
  stuck in a purge-failed state, and leftover processes held ports 1515 and
  55000. Clearing them required stopping the processes, removing the broken
  post-removal script and purging the package before reinstalling.
- **Piping the installer through `tee` stopped it.** The `apt-get` child
  process was suspended by the terminal. Running the installer without the
  pipe, and inside `tmux`, avoids losing a long install to a dropped SSH
  session.
- **A DHCP reservation did not match.** The Ubuntu client identified itself
  with a DUID instead of its MAC address, so the Kea reservation never
  applied. A static IP in netplan was the reliable fix for a server.
- **Changing the admin password broke the dashboard.** The dashboard returned
  HTTP 500 with `Authentication Exception` because its stored service-account
  password no longer matched the indexer. Re-syncing the `kibanaserver`
  password with the password tool and restarting the dashboard fixed it.

## Current limits

- One monitored endpoint, a daily-use laptop, so no attack simulation yet.
- 12 GB of RAM on the hypervisor limits how many VMs run at once.
- Single-node deployment with no high availability.
- Dashboard uses a self-signed certificate.

## Roadmap

- Enable File Integrity Monitoring on a Downloads folder and alert on new files
- Test antivirus detection events with the harmless EICAR test file
- Add Sysmon on a disposable Windows VM for process-level telemetry
- Run Atomic Red Team tests there and map the alerts to MITRE ATT&CK
- Write custom detection rules and document each one
- Add a Linux agent and review SSH brute-force detection
- Forward high-severity alerts to Discord or email

## License

MIT
