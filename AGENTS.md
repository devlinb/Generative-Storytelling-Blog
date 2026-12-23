# AGENTS.md

Guidance for coding agents working in `Generative-Storytelling-Blog`.

## Server Infrastructure & Deployment

Server configuration for this blog is managed declaratively via Ansible in `~/code/server-infra` (targeting `www.generativestorytelling.ai`).

### Production Layout
- **Site type**: Static Hugo site (`hugo.toml`, `baseURL = 'https://www.generativestorytelling.ai/blog/'`, theme submodule `themes/terminal`)
- **Server directory**: `/var/www/blog/public/`
- **Public route (Nginx)**:
  - `https://generativestorytelling.ai/blog/` and `https://www.generativestorytelling.ai/blog/` -> `alias /var/www/blog/public/` (fallback `/blog/index.html`, CORS headers for web fonts)
- **No systemd service or runtime secrets**: Pure static files served directly by Nginx.
- **Legacy note**: The old unauthenticated `/var/www/blog-webhook` endpoint is blocked in Nginx and replaced by GitHub Actions deployment.

### Automated Deployment (GitHub Actions)
- Workflow: `.github/workflows/deploy.yml` (triggers on push to `master` and `workflow_dispatch`).
- Checks out the repo with `submodules: recursive` (required for `themes/terminal`).
- Builds the site with Hugo Extended (`hugo --minify`).
- Syncs `./public/` via `rsync -az --delete` to `deploy@${DEPLOY_HOST}:/var/www/blog/public/` (no service restart required).
- Required GitHub repo secrets: `DEPLOY_HOST` (`www.generativestorytelling.ai`) and `DEPLOY_SSH_KEY` (private key matching `/home/deploy/.ssh/authorized_keys`).
- Ensure `/var/www/blog/public` is owned by `deploy:deploy` on the server so rsync can write to it.

### Related Infra Files
- `~/code/server-infra/roles/nginx/templates/generativestorytelling.ai.conf.j2` (`/blog/` location block)
- `~/code/server-infra/roles/base/tasks/main.yml` (`deploy` user setup)
