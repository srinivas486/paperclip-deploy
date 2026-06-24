# Paperclip Deploy — OpenClaw Integration Runbook

## Overview
Paperclip (https://paperclip.ing/) is deployed on this machine and integrated with the OpenClaw agent workforce. OpenClaw agents appear as employees in Paperclip's org chart.

## Quick Start

### Start Paperclip
```bash
npx paperclipai run
```
Paperclip UI: http://localhost:3100

### Stop Paperclip
```bash
# Find PID:
ps aux | grep paperclipai
# Kill:
kill <PID>
```

### Update Paperclip
```bash
npx paperclipai update
```

### Configuration
- Config: `~/.paperclip/instances/default/config.json`
- Database: PostgreSQL at localhost:5432 (database: paperclip)
- Logs: `~/.paperclip/instances/default/logs/`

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

