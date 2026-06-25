# Paperclip Deploy — OpenClaw Integration Runbook

## Overview
Paperclip (https://paperclip.ing/) is deployed on this machine and integrated with the OpenClaw agent workforce. OpenClaw agents appear as employees in Paperclip's org chart.

## Quick Start

Paperclip runs as a systemd service (`paperclip.service`) and starts automatically on boot. PostgreSQL is also enabled.

```bash
# Status / logs
systemctl status paperclip
journalctl -u paperclip -f

# Manual start / stop / restart
sudo systemctl start paperclip
sudo systemctl stop paperclip
sudo systemctl restart paperclip

# Disable auto-start (rare — usually you want it on)
sudo systemctl disable paperclip
```

Paperclip UI: http://192.168.41.9:3100 (LAN) or http://localhost:3100 (on this host)

### Update Paperclip
```bash
# Stop the service
sudo systemctl stop paperclip

# Update global package
npm install -g paperclipai@latest

# Restart
sudo systemctl start paperclip
```

### Configuration
- Config: `~/.paperclip/instances/default/config.json`
- Database: PostgreSQL at localhost:5432 (database: paperclip)
- Logs: `~/.paperclip/instances/default/logs/` (also `journalctl -u paperclip`)
- Service unit: `/etc/systemd/system/paperclip.service`

## Architecture

### Org Chart
```
Vasu (Owner/Human)
  └── Main (CEO)
        ├── Planner
        ├── Developer
        ├── BizResearcher
        ├── Accountant
        └── Tester
```

### How OpenClaw Agents Integrate
OpenClaw agents send heartbeats to Paperclip. Paperclip acts as the "company" — the control plane for the agent workforce.

## Adding a New OpenClaw Agent

1. Open Paperclip UI → Agents → Add Agent
2. Name the agent, set title and role
3. Set reporting line (who the agent reports to)
4. Choose HTTP adapter
5. Configure the OpenClaw agent to send heartbeats to Paperclip

## Monitoring
- Dashboard: http://localhost:3100
- Agents page: see all registered agents and their status
- Activity log: track all work done by agents
- Budget: set token/cost budgets per agent

