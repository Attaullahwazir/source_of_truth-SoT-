# access-guard
Access Hygiene & JML Automation (Joiner-Mover-Leaver)

Implements:
- Source of Truth (CSV-based access matrix)
- Collectors for GitHub, Cloudflare, Mongo
- Diff engine to compare SoT vs Actuals
- MFA tracker
- Slack digest (nightly)
- One-click offboarding workflow
- SOPs for Joiner/Mover/Leaver

## Quick start
1. Clone repo
2. Install Node.js v20+
3. Run `npm install`
4. Add environment variables (.env) or GitHub Secrets
