# Elastic Agent Policies

## Overview
Fleet makes managing Elastic Agents easy. We use policies to define what integrations run on our hosts and VMs. 

## Host Monitoring Policy
- **Integration**: System
- **Metrics**: CPU, Memory, Disk I/O, Network Activity
- **Settings**: Collect system logs (`/var/log/syslog` on Linux) and host metrics every 10s.

## Deploying Elastic Agent via Fleet
```bash
elastic-agent install --url=https://<FLEET-SERVER>:8220 --enrollment-token=<ENROLLMENT-TOKEN>
```
Once enrolled, the System/Host policy will automatically collect OS-level telemetry.
