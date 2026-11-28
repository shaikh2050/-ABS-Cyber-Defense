# ABS Cyber Defense website

A Django 5.2 LTS website for managed cybersecurity, web and software development, WordPress, e-commerce and digital marketing services. The project is split into `core`, `services`, `pricing`, `contact` and `blog` apps. Service categories, services, prices, packages, FAQs, legal-page copy and blog posts are editable in the Django admin.

## Project structure

```text
cyberagency/                  Settings, root URLs, WSGI/ASGI
core/                         Shared pages, FAQs, legal pages, sitemap and context
services/                     Service categories, services and seed command
pricing/                      Cybersecurity packages and pricing views
contact/                      Quote form, rate limiting, email notification
blog/                         SEO-friendly posts
templates/                    Shared layout and page templates
static/css/site.css           Responsive visual system and motion
static/js/site.js             Navigation and reveal motion
```

## Run locally on Windows

From the project directory in PowerShell:

```powershell
python -m venv .venv
Copy-Item .env.example .env
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py seed_site
python manage.py createsuperuser
python manage.py runserver
```

The local `.env` file is ignored by Git. This workspace has already been initialized with `.venv`, dependencies, and a development `.env`.

- Website: <http://127.0.0.1:8000/>
- Admin: <http://127.0.0.1:8000/secure-control/>

To select another Python in VS Code, choose `.venv\Scripts\python.exe` as the workspace interpreter.

For Bengali GitHub push steps, see [GITHUB_PUSH_GUIDE_BN.md](./GITHUB_PUSH_GUIDE_BN.md).

## Content and pricing

Run `python manage.py seed_site` once to add the starter database content. The command creates missing records only; rerunning it will not overwrite edits made in the admin.

Sign in at the configured admin URL to:

- edit site-wide brand name, logo, contact details, Telegram profile link, homepage hero, About-page story/mission, footer copy and global font scale (100–130%) under **Core → Site configuration**;
- edit service categories, descriptions, Bangladesh-market USD prices, international USD prices and averages;
- manage Bangladesh and international MDR packages, monthly and yearly USD prices, features and featured-plan badges;
- review quote requests and mark follow-up status;
- publish FAQs and blog posts; and
- replace the starter Privacy Policy and Terms of Service text.

Public plan and service pages show plan details and included capabilities, but do not publish prices. Prospective clients are invited to contact the team for a scope review and tailored quote. Price fields remain private and editable in the admin for internal reference.

The MQL5 Expert Advisor development listing is a one-time project. Discuss strategy-based implementation, agreed historical/Strategy Tester checks and delivery with the team; testing is not a guarantee of live trading performance or profit.

## Configuration and placeholders

Copy `.env.example` to `.env` and set values for your deployment:

| Setting | Replace with |
| --- | --- |
| Admin → Core → Site configuration | Edit the public brand name, logo, tagline, contact details, homepage headline/description, About story/mission and footer text |
| `TELEGRAM_URL` | Optional direct Telegram profile link; if blank, the WhatsApp phone number is used to form a Telegram phone link |
| `BRAND_NAME`, `CONTACT_EMAIL`, etc. | Optional initial values used when the starter settings row is seeded |
| `DJANGO_SECRET_KEY` | A new, private random Django secret |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated production hostnames |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Full HTTPS origins, e.g. `https://example.com` |
| `SITE_URL` | Canonical public HTTPS base URL |
| SMTP values | Your transactional email provider's host, port and credentials |
| Legal pages | Replace both starter texts with reviewed, jurisdiction-appropriate policies |
| Logo | Upload your logo from **Core → Site configuration**. Images are limited to 2 MB and stored under `media/brand/`. |

`BRAND_TAGLINE` is a single setting in `cyberagency/settings.py`. Contact fields and brand name are environment-backed settings there. Do not commit `.env` or real credentials.

## Tests and checks

```powershell
python manage.py check
python manage.py test
```

Test coverage includes public pages, seeded pricing, the sitemap, quote saving and email notification, invalid submissions, honeypot handling and rate limiting.

## Deploy to Ubuntu with PostgreSQL, Gunicorn, Nginx and HTTPS

These are deployment steps, not commands to run on the Windows development machine.

1. **Provision the server and database.** Install a supported Python 3.11+ runtime, `python3-venv`, `python3-dev`, `build-essential`, `libpq-dev`, PostgreSQL and Nginx. Create a PostgreSQL database and a restricted database user. Point your DNS A/AAAA record at the VPS.

2. **Install the project in a dedicated account.**

   ```bash
   sudo adduser --system --group --home /srv/agency agency
   sudo mkdir -p /srv/agency/app
   sudo chown -R agency:agency /srv/agency
   # Copy or deploy this project into /srv/agency/app, then:
   sudo -u agency python3 -m venv /srv/agency/app/.venv
   sudo -u agency /srv/agency/app/.venv/bin/pip install -r /srv/agency/app/requirements.txt
   ```

3. **Create a private production environment file** at `/etc/agency/website.env` (permissions `0600`, owned by root). Set at least:

   ```dotenv
   DJANGO_SECRET_KEY=<generate-a-unique-secret>
   DJANGO_DEBUG=False
   DJANGO_ALLOWED_HOSTS=example.com,www.example.com
   DJANGO_CSRF_TRUSTED_ORIGINS=https://example.com,https://www.example.com
   SITE_URL=https://example.com
   DATABASE_URL=postgresql://agency_user:URL_ENCODED_PASSWORD@127.0.0.1:5432/agency_db
   DJANGO_ADMIN_PATH=<a-private-random-path>/
   BRAND_NAME=Your Brand
   CONTACT_EMAIL=hello@example.com
   QUOTE_NOTIFICATION_EMAIL=hello@example.com
   EMAIL_HOST=smtp.example.com
   EMAIL_PORT=587
   EMAIL_HOST_USER=<smtp-user>
   EMAIL_HOST_PASSWORD=<smtp-password>
   EMAIL_USE_TLS=True
   ```

   Generate `DJANGO_SECRET_KEY` with `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` inside the project virtual environment. URL-encode special characters in the PostgreSQL password. Keep this environment file and backups private.

4. **Migrate, seed and collect static files.** Use a transient systemd command so the root-readable environment file is loaded without putting secrets in shell history. For each command below, substitute the final command (for example `migrate`) in this invocation:

   ```bash
   sudo systemd-run --wait --pipe --collect \
     --uid=agency --gid=www-data \
     --working-directory=/srv/agency/app \
     --property=EnvironmentFile=/etc/agency/website.env \
     /srv/agency/app/.venv/bin/python manage.py check --deploy
   ```

   Repeat the same `systemd-run` invocation with the final arguments `manage.py migrate`, `manage.py createcachetable`, `manage.py seed_site` and `manage.py collectstatic --noinput`. Run `createsuperuser` interactively using `systemd-run --pty` with the same account, working-directory and environment-file options.

   The production quote-form throttle uses Django's database cache, so `createcachetable` is required. The development environment uses local-memory cache and does not need this table. Keep uploaded logos in persistent storage and configure Nginx to serve the media directory. Example location: `location /media/ { alias /srv/agency/app/media/; }`.

5. **Configure Gunicorn with systemd.** Create `/etc/systemd/system/agency.service`:

   ```ini
   [Unit]
   Description=Agency Django website
   After=network.target postgresql.service

   [Service]
   User=agency
   Group=www-data
   WorkingDirectory=/srv/agency/app
   EnvironmentFile=/etc/agency/website.env
   ExecStart=/srv/agency/app/.venv/bin/gunicorn cyberagency.wsgi:application --bind 127.0.0.1:8001 --workers 3 --access-logfile -
   Restart=on-failure
   PrivateTmp=true

   [Install]
   WantedBy=multi-user.target
   ```

   Enable it with `sudo systemctl daemon-reload && sudo systemctl enable --now agency` and inspect `sudo systemctl status agency`.

6. **Proxy through Nginx.** Create a server block for your domain and proxy application requests to `http://127.0.0.1:8001`. Pass `Host`, `X-Real-IP`, `X-Forwarded-For` and `X-Forwarded-Proto` headers; Django trusts the HTTPS proto header for secure redirects. Serve `/static/` from `/srv/agency/app/staticfiles/` with an appropriate cache policy. Run `sudo nginx -t` and reload Nginx.

7. **Enable HTTPS.** Use Certbot with its Nginx plugin: `sudo certbot --nginx -d example.com -d www.example.com`. Confirm renewal with `sudo certbot renew --dry-run`. The app redirects HTTP to HTTPS and enables secure cookies and HSTS whenever `DJANGO_DEBUG=False`.

### Production checklist

- `DJANGO_DEBUG=False`, a unique secret, correct allowed hosts and HTTPS CSRF origins.
- PostgreSQL backup/restore process; private environment file and database credentials.
- `createcachetable` completed; SMTP tested; quote notification recipient verified.
- `collectstatic` rerun after frontend asset changes.
- `python manage.py check --deploy` is clean; admin path is customized and admin accounts use strong passwords/MFA at the identity layer.
- Legal text reviewed; contact and WhatsApp placeholders replaced; privacy notice matches actual data practices.
- Add an external error-monitoring provider and alerting appropriate to your operational needs.
