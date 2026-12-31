# Linux hardening · Review listening services

**Guided exercise** · Ubuntu lab VM · No results claimed

Which services need to accept connections from other machines?

1. Take a VM snapshot. Record how you access the VM and which services the lab needs, including Wazuh communication.
2. Run `sudo ss -lntup` and `sudo ufw status verbose`. Record the local address, port and process. A wildcard bind alone does not establish internet exposure.
3. Compare each listener with the VM network mode, firewall policy and intended clients. Check the owning service with `systemctl status UNIT`, substituting its actual unit name.
4. Choose one unnecessary exposure. Document a proposed restriction and rollback before making changes. Preserve console access.
5. After an approved change, repeat the checks. Verify intended connectivity and confirm that the Wazuh agent still reports.

| Service | Bind address | Intended clients | Proposed change | Validation | Rollback |
| --- | --- | --- | --- | --- | --- |
| … | … | … | … | … | … |

[Portfolio](../../README.md)