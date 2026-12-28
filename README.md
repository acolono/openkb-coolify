# openkb-coolify

[OpenKB](https://github.com/openkb-app/openkb) as a Coolify service template.
`templates/compose/openkb.yaml` is upstream's `docker-compose.yml`, changed only
where Coolify needs it (format of `coollabsio/coolify`, logo in
`svgs/openkb.svg`). Pinned to `1.0.0-rc1`, a pre-release that upstream marks as
a security release.

**Status:** this `rc1` template passes a Symfony YAML parse, but has not been
deployed as a pasted template yet.

| Service | Container port | Domain |
|---|---|---|
| `frontend` (Nuxt) | 3000 | `SERVICE_URL_FRONTEND`, the knowledge base |
| `drupal` (admin, API, OAuth) | 8080 | `SERVICE_URL_DRUPAL` |
| `cron`, `mariadb`, `opensearch`, `valkey` | internal | none |

## Deploy

1. Coolify → Project → **New Resource** → **Docker Compose Empty** → paste
   `templates/compose/openkb.yaml`.
2. **Domains**: keep the generated ones or set your own, both under one parent
   domain, for example `kb.example.com` (`frontend`, port 3000) and
   `admin.kb.example.com` (`drupal`, port 8080). Check that both are set.
3. **Environment variables**: set `SESSION_COOKIE_DOMAIN` to that parent domain
   with a leading dot (`.kb.example.com`). Optional: `AI_OPENAI_API_KEY`,
   `MAILER_DSN`, `MAIL_FROM`.
4. **Deploy.** The first boot installs Drupal (a few minutes, 503 meanwhile).
5. Sign in on the **frontend** domain at `/user/login` as `admin` with
   `SERVICE_PASSWORD_ADMIN` (shown in the environment variables). The password
   is only read at install. Then change the account's placeholder email.

OpenSearch uses mmap as upstream does (`OPENSEARCH_ALLOW_MMAP=true`), which
wants `vm.max_map_count=262144` on the host (persist in `/etc/sysctl.d/`).
Without that sysctl, set `OPENSEARCH_ALLOW_MMAP=false`. Plan for about 4 GB RAM.

AI chat and semantic search need `AI_OPENAI_API_KEY`. If you add it after the
install, run in the `drupal` container:
`drush search-api:reset-tracker kb_chunks -y && drush search-api:index kb_chunks -y`

## Mail

`MAILER_DSN=smtp://USER:PASSWORD@smtp.example.com:587` and `MAIL_FROM`.
URL-encode special characters in the user and password. With Postmark, use an
SMTP token of the message stream, so that no stream header is needed.

## Operating

* **Backups**: the template has none. Back up `openkb-drupal-files`,
  `openkb-collab-store` and `openkb-mariadb-data` together.
  `openkb-opensearch-data` is rebuilt by reindexing.
* **Upgrades**: back up first. Compare with upstream's `docker-compose.yml` of
  the new release (a release can add a service), bump the image tags, redeploy.
  Updates do not run by themselves: the site holds itself until an administrator
  has run `/update.php` on the drupal domain, or `drush updatedb` in the
  `drupal` container.
* **From the `1.0.0-beta2` template**: volume names are unchanged. Replace the
  whole compose file (`valkey` is new), then upgrade as above. `OPENAI_API_KEY`
  is now `AI_OPENAI_API_KEY`.
* The template is not in Coolify's catalog: Coolify asks for 1,000 GitHub stars
  upstream and has paused outside template contributions.
* The Cloudron package of this app lives in `acolono/openkb-cloudron`.
