# Déploiement — Faucon API (`faucon-api`)

**Tout push sur `main` est déployé automatiquement en production** par
`.github/workflows/deploy-production.yml`.

- Production : <https://faucon.77.216.226.166.sslip.io:8443/api> (`/api/health`)
- Workflow : GitHub Actions → SSH (`faucon@77.216.226.166`) →
  `/home/faucon/scripts/deploy-api.sh` → `git reset --hard origin/main`,
  `npm ci`, `npx prisma migrate deploy`, `npm run build`,
  `pm2 reload faucon-api`, puis smoke check `/api/health`.
- Secrets requis : `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`.
- Logs : `pm2 logs faucon-api` et `/home/faucon/deploy-api.log` sur le VPS.
- Services sur le VPS : PostgreSQL 16 (base `faucon`), Mosquitto (port 1883,
  auth), API port 3000, TCP traceurs port 5000, Nginx TLS.

Variables de production (fichier `/home/faucon/faucon-api/.env`, non
versionné) : `NODE_ENV=production`, `PORT=3000`, `DATABASE_URL` PostgreSQL
local, `CORS_ORIGIN=https://faucon.77.216.226.166.sslip.io:8443`, plus les secrets
JWT, provisioning, SMTP et MQTT.

Rollback : `git revert <sha>` + push sur `main` (les migrations ne sont pas
annulées automatiquement). La documentation complète est dans
`../DEPLOIEMENT.md` du dossier projet.
