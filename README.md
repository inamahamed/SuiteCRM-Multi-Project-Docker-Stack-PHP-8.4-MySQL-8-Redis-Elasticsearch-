# SuiteCRM Multi-Project Docker Stack (PHP 8.4, MySQL 8, Redis, Elasticsearch)

Production-friendly, copy/pasteable setup for running many SuiteCRM 7.14 projects on a single host (or multiple hosts) with:
- One shared infra stack (MySQL persistent & replication-ready; Redis/ES ephemeral)
- One Dockerized web stack per project (PHP 8.4 + Nginx), configs/logs persisted on host
- Same image across dev/UAT/prod; switch DB endpoints via `.env`

---

## 0) One-time host prep
```bash
sudo mkdir -p /var/www/{mysql,mysql-logs}
sudo mkdir -p /var/www/p-template/{html,php,nginx,logs,php-logs}
sudo mkdir -p /var/www/db/mysql/conf.d
sudo chown -R $USER:$USER /var/www
docker network create suitecrm_net
```

## 1) Start shared infra (MySQL + Redis + Elasticsearch)
Edit `var/www/.env-db` to set a strong `MYSQL_ROOT_PASSWORD`.

```bash
cd /mnt/data/suitecrm-stack/var/www
docker compose --env-file .env-db -f docker-compose-db.yml up -d
```

- MySQL data: `/var/www/mysql`
- MySQL logs: `/var/www/mysql-logs`
- Config overlay: `/var/www/db/mysql/conf.d/my.cnf`
- MySQL exposed on host port `3308` by default.

## 2) Project template (copy for p1, p2, ...)
Copy the template and adjust `.env`:

```bash
cd /mnt/data/suitecrm-stack/var/www
cp -r p-template p1
cd p1
# Edit .env: COMPOSE_PROJECT_NAME, IMAGE_NAME/TAG, PROJECT_HTTP_PORT, DB_* creds
sed -i 's/pX/p1/g' .env
```

Place your SuiteCRM source in `/var/www/p1/html` (on the host).
Start the project:
```bash
docker compose --env-file .env up -d
```

## 3) Host Nginx (reverse proxy)
Add a vhost on the host (outside Docker). Example in `host-nginx/p1.conf`.
Update `proxy_pass` port to match your project's `PROJECT_HTTP_PORT`.
Reload Nginx:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 4) Create project DB and user
Connect to MySQL (port 3308 unless you changed it):
```sql
CREATE DATABASE suitecrm_p1 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'p1_app'@'%' IDENTIFIED BY 'ChangeMe!';
GRANT ALL PRIVILEGES ON suitecrm_p1.* TO 'p1_app'@'%';
FLUSH PRIVILEGES;
```
Put these values in `/var/www/p1/.env` and restart the project container.

## 5) SuiteCRM Scheduler (cron)
From host crontab (one line per project):
```
* * * * * docker exec -u www-data p1-web php -f /var/www/html/cron.php > /var/www/p1/logs/cron.log 2>&1
```

## 6) Dev/UAT vs Prod
- **Dev/UAT**: Keep `./html` mounted for live edits.
- **Prod**: Prefer running the baked image (remove the `./html` volume), same compose file works; only `.env` changes (image tag).
- All environments share the same container image for parity.

## 7) Replication (self-managed MySQL)
- Ensure unique `server_id` per MySQL host (`var/www/.env-db` and `my.cnf`).
- On the replica host, run another MySQL container with a different `server_id`.
- Use `CHANGE REPLICATION SOURCE TO` (MySQL 8+ terminology) to point to the primary.
- Keep binlogs for at least 7 days (`binlog_expire_logs_seconds=604800`).

## 8) Security and Ops
- Do NOT expose Redis/ES publicly.
- Restrict MySQL host port to trusted IPs/VPN via security groups/firewall.
- Rotate logs in `/var/www/*/logs` and `/var/www/mysql-logs` (use logrotate).
- Set container resource limits if projects multiply.
- In prod, reduce PHP deprecation noise in `php/php.ini`:
  `error_reporting = E_ALL & ~E_DEPRECATED & ~E_NOTICE`

## 9) Common commands
```bash
# Restart a single project
cd /var/www/p1 && docker compose restart

# Tail Nginx logs for a project
tail -f /var/www/p1/logs/error.log

# Update code (dev/UAT with mounted html)
cd /var/www/p1/html && git pull && cd .. && docker compose restart

# Restart shared DB/Redis/ES
cd /var/www && docker compose --env-file .env-db -f docker-compose-db.yml restart
```

---
**Notes**
- This repo is environment-agnostic. Switching DB from on-box MySQL → RDS is just `.env` changes and a container restart.
- Elasticsearch is ephemeral by design here—reindex after deployments if needed.
