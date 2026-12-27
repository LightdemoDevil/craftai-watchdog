# CraftAI Watchdog

Lightweight GitHub Actions watchdog that checks the CraftAI Discord bot on the BMH NAT VPS every 30 minutes (`*/30 * * * *`) via SSH (`LC_ALL=C /workspace/bot watchdog`) and automatically restarts/recovers it if the container rebooted or the bot went offline.

- **Runner:** `ubuntu-slim` (1 vCPU, well within GitHub Free tier)
- **Manual run:** **Actions → CraftAI Watchdog → Run workflow**
- **Required repository secrets:** `VPS_SSH_KEY`, `VPS_HOST`, `VPS_USER`, `VPS_KNOWN_HOSTS`
