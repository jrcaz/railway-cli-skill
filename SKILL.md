---
name: railway-cli
description: Deploy and manage applications on Railway using the CLI. Covers auth, project setup, deployment, services, variables, volumes, domains, scaling, SSH, logs, and all subcommands.
version: 1.0.0
---

# Railway CLI Skill

Use this skill whenever you need to deploy, manage, or interact with Railway infrastructure using the `railway` CLI. Covers all commands, flags, subcommands, and common workflows.

## Prerequisites

**Installation** (pick one):
```bash
brew install railway                           # macOS/Homebrew
npm i -g @railway/cli                          # macOS/Linux/Windows (Node 16+)
bash <(curl -fsSL cli.new)                     # macOS/Linux/WSL
scoop install railway                           # Windows/Scoop
```

**Authentication**:
```bash
railway login                     # Browser-based (default)
railway login --browserless       # Headless/SSH (shows pairing code)
```

**Token-based Auth (CI/CD)**:
- `RAILWAY_TOKEN` — Project-level token (scoped to one project)
- `RAILWAY_API_TOKEN` — Account/workspace-level token (full access)
```bash
RAILWAY_TOKEN=xxx railway up      # CI/CD usage
```

**Verify**:
```bash
railway whoami                    # Shows logged-in user
railway --version                 # CLI version
```

## Global Options

| Flag | Short | Description |
|------|-------|-------------|
| `--service` | `-s` | Target service (name or ID) |
| `--environment` | `-e` | Target environment (name or ID) |
| `--json` | — | Output in JSON format |
| `--yes` | `-y` | Skip confirmation prompts |
| `--help` | `-h` | Display help |
| `--version` | `-V` | Display version |

These work across most commands. Example:
```bash
railway logs -s backend -e staging
railway status --json
railway down -y
```

## Common Workflows

### 1. Create & Deploy a New Project
```bash
railway init                          # Interactive: create new project + link
railway init -n "my-app"              # Named project
railway up                            # Deploy current directory
railway up -s my-service              # Deploy to specific service
```

### 2. Link Existing Project & Deploy
```bash
railway link                          # Interactive: pick project + service + env
railway link -p my-project -e staging -s backend
railway up                            # Deploy
```

### 3. Add Services & Databases
```bash
railway add                           # Interactive
railway add --database postgres       # Add PostgreSQL
railway add --database redis          # Add Redis
railway add --database mysql          # Add MySQL
railway add --database mongo          # Add MongoDB
railway add --service my-api         # Empty service
railway add --repo user/repo         # From GitHub repo
railway add --image nginx:latest     # From Docker image
railway add -s api -v "PORT=3000" -v "NODE_ENV=production"
```

### 4. Deploy Templates
```bash
railway deploy -t postgres            # Deploy PostgreSQL template
railway deploy -t postgres -t redis   # Multiple templates
railway deploy -t my-template -v "web.PORT=3000"  # With variables
```

### 5. Manage Environment Variables
```bash
railway variable list                 # List variables
railway variable list -k              # KEY=VALUE format
railway variable set KEY=val          # Set a variable
railway variable set KEY1=val1 KEY2=val2  # Set multiple
echo "secret" | railway variable set KEY --stdin  # From stdin
railway variable delete KEY           # Delete a variable
```

### 6. View Logs
```bash
railway logs                           # Stream live logs
railway logs -s backend                # Service-specific
railway logs -d                        # Deployment logs
railway logs -b                        # Build logs
railway logs -n 100                    # Last 100 lines (non-streaming)
railway logs -S 30m                    # Logs from last 30 min (non-streaming)
railway logs -S 2h -U 1h              # Window: 2h ago to 1h ago
railway logs -f "@level:error"         # Filter: errors only
railway logs -f "database"             # Text filter
railway logs --latest                  # Latest deployment (even if failed)
railway logs --json                    # JSON output
```

Time formats for `--since`/`--until`: relative (`30s`, `5m`, `2h`, `1d`, `1w`) or ISO 8601.

### 7. Run Local Commands with Remote Variables
```bash
railway run npm start                  # Run with Railway env vars injected
railway run npx prisma migrate deploy
railway run -s backend python app.py   # Use backend service's vars
railway shell                          # Interactive shell with Railway vars
```

### 8. SSH into Deployed Container
```bash
railway ssh                            # Shell into container
railway ssh -s backend                 # Specific service
railway ssh --session                  # Using tmux
railway connect                        # Connect to DB shell (requires local client)
```

`connect` requires: TCP Proxy enabled on DB + local client (`psql`, `mysql`, `redis-cli`, or `mongosh`).

### 9. Manage Domains
```bash
railway domain                         # Add Railway-provided domain (random)
railway domain myapp.com               # Add custom domain
railway domain myapp.com -p 3000       # Custom domain with port
railway domain -s backend --json       # JSON output
```

Custom domains: CLI shows required CNAME + TXT records. Both required. DNS propagation up to 72h. One Railway domain per service; multiple custom domains allowed.

### 10. Scale Services
```bash
railway scale --us-west4=2 --europe-west4=1  # Multi-region scaling
railway scale -s backend --us-east4=3
```

Service auto-redeploys after scaling. Use `railway service status -a` to see all services.

### 11. Redeploy vs Restart
```bash
railway redeploy                       # New build from same source
railway restart                        # Restart existing container (no rebuild)
```

**Key difference**: `redeploy` triggers new build; `restart` reuses existing image. Use `redeploy` for env var changes; use `restart` for crashed services.

### 12. Manage Volumes
```bash
railway volume add -m /data            # Add volume with mount path
railway volume list                    # List volumes
railway volume update -v VOL_ID -m /new-path  # Update mount path
railway volume attach -v VOL_ID        # Attach to service
railway volume detach -v VOL_ID        # Detach from service
railway volume delete -v VOL_ID        # Delete volume
```

### 13. Manage Environments
```bash
railway environment new staging        # Create environment
railway environment new staging --copy production  # Duplicate
railway environment delete staging -y  # Delete
railway environment edit -s backend start.command "npm start"  # Edit service config
railway environment config             # Show environment config
```

### 14. Storage Buckets (S3-Compatible)
```bash
railway bucket create -r ams          # Create bucket in Amsterdam region
railway bucket list                    # List buckets
railway bucket info                    # Bucket details
railway bucket credentials             # Show S3 credentials
railway bucket credentials --reset     # Reset credentials
railway bucket rename -n new-name     # Rename
railway bucket delete -y              # Delete
```

Regions: `sjc` (US West), `iad` (US East), `ams` (EU West), `sin` (Asia Pacific)

### 15. Serverless Functions
```bash
railway functions new -n my-fn -p ./fn.js   # Create function
railway functions new -n cron-fn -c "0 * * * *"  # Cron schedule
railway functions new -n api-fn --http      # HTTP endpoint
railway functions push -p ./fn.js -w       # Deploy with watch mode
railway functions list                     # List functions
railway functions delete -f my-fn          # Delete function
```

## Full Command Reference

### `railway add`
Add a new service (database, GitHub repo, Docker image, or empty service).

| Flag | Description |
|------|-------------|
| `-d, --database <TYPE>` | Add DB (postgres, mysql, redis, mongo) |
| `-s, --service [NAME]` | Create empty service (optionally named) |
| `-r, --repo <REPO>` | From GitHub repo |
| `-i, --image <IMAGE>` | From Docker image |
| `-v, --variables <KEY=VALUE>` | Set env vars |
| `--verbose` | Verbose logging |

Services auto-link to current directory. Databases auto-deploy.

### `railway agent`
AI-powered natural language interaction with Railway.

| Flag | Description |
|------|-------------|
| `-p, --prompt <MSG>` | Single prompt (non-interactive) |
| `--json` | JSON output |
| `--thread-id <ID>` | Continue existing thread |
| `-s, --service` | Scope to service |
| `-e, --environment` | Scope to environment |

Requires `railway login`. Project tokens not supported.

### `railway bucket`
Manage S3-compatible storage buckets.

Subcommands: `list`/`ls`, `create`/`add`/`new`, `delete`/`remove`/`rm`, `info`, `credentials`, `rename`

Global: `-e, --environment`, `-b, --bucket`

| Subcommand | Key Options |
|-----------|-------------|
| `create` | `-r, --region`, `--json` |
| `delete` | `-y, --yes`, `--2fa-code`, `--json` |
| `info` | `--json` |
| `credentials` | `--reset`, `-y`, `--2fa-code`, `--json` |
| `rename` | `-n, --name`, `--json` |

### `railway completion <SHELL>`
Generate shell completions. Shells: bash, zsh, fish, powershell, elvish.

### `railway connect`
Connect to database shell. Auto-detects DB type, requires local client installed.

### `railway delete`
Permanently delete a project. ⚠️ Cannot be undone.

| Flag | Description |
|------|-------------|
| `-p, --project` | Project to delete |
| `-y, --yes` | Skip confirmation |
| `--2fa-code` | 2FA verification |

### `railway deploy`
Deploy a pre-built template (NOT your own code — use `railway up` for that).

| Flag | Description |
|------|-------------|
| `-t, --template <CODE>` | Template code |
| `-v, --variable <KEY=VALUE>` | Template variables |

### `railway deployment`
List and manage deployments.

Subcommands: `list`/`ls`, `up`, `redeploy`

| Flag (for list) | Description |
|------|-------------|
| `-s, --service` | Filter by service |
| `-e, --environment` | Filter by environment |
| `--limit <N>` | Max results (default 20, max 1000) |

### `railway dev`
Run services locally with Docker Compose. **Experimental.**

Subcommands: `up` (default), `down`, `clean`, `configure`

| Flag (for up) | Description |
|------|-------------|
| `-e, --environment` | Environment |
| `-o, --output <PATH>` | Output docker-compose.yml path |
| `--dry-run` | Generate compose file without starting |
| `--no-https` | Disable HTTPS |
| `-v, --verbose` | Verbose domain info |
| `--no-tui` | Stream logs to stdout |

Requires: Docker + Docker Compose, mkcert (optional for HTTPS).

### `railway docs`
Open Railway docs in browser.

### `railway domain <DOMAIN>`
Add a domain to a service.

| Flag | Description |
|------|-------------|
| `-p, --port <PORT>` | Port to connect |
| `-s, --service` | Target service |

### `railway down`
Delete the most recent successful deployment. Service itself is NOT deleted.

### `railway environment` (alias: `env`)
Manage environments.

Subcommands: `link`, `new`, `delete`, `edit`, `config`

| Subcommand | Key Options |
|-----------|-------------|
| `new` | `-d, --duplicate` (alias `--copy`), `--json` |
| `delete` | `-y`, `--2fa-code`, `--json` |
| `edit` | `-s, --service-config <SERVICE> <PATH> <VALUE>`, `-m, --message`, `--stage`, `--json` |
| `config` | `-e, --environment`, `--json` |

### `railway functions` (aliases: `function`, `func`, `fn`, `funcs`, `fns`)
Manage serverless functions.

Subcommands: `list`/`ls`, `new`/`create`, `delete`/`remove`/`rm`, `push`/`up`, `pull`, `link`

| Flag (for new) | Description |
|------|-------------|
| `-p, --path` | Function file path |
| `-n, --name` | Function name |
| `-c, --cron` | Cron schedule |
| `--http` | Generate HTTP domain |
| `-s, --serverless` | Enable sleeping mode |
| `-w, --watch` | Watch and deploy on save |

### `railway init` (alias: `new`)
Create a new project and link to current directory.

| Flag | Description |
|------|-------------|
| `-n, --name` | Project name |
| `-w, --workspace` | Workspace (ID or name) |

### `railway link`
Link existing project to current directory. Creates `.railway/` (add to `.gitignore`).

| Flag | Description |
|------|-------------|
| `-p, --project` | Project (ID or name) |
| `-e, --environment` | Environment |
| `-s, --service` | Service |
| `-w, --workspace` | Workspace |

### `railway list`
List all projects across all workspaces. Linked project highlighted.

### `railway login`
| Flag | Description |
|------|-------------|
| `-b, --browserless` | Pairing code for headless |

Auto-uses `RAILWAY_TOKEN` or `RAILWAY_API_TOKEN` if set.

### `railway logout`
Clear stored credentials.

### `railway logs`
View build/deploy logs.

| Flag | Description |
|------|-------------|
| `-s, --service` | Service filter |
| `-e, --environment` | Environment filter |
| `-d, --deployment` | Deployment logs |
| `-b, --build` | Build logs |
| `-n, --lines <N>` | Fetch N lines (disables streaming) |
| `-f, --filter <QUERY>` | Filter with query syntax |
| `--latest` | Latest deployment (even if failed) |
| `-S, --since <TIME>` | Since time (disables streaming) |
| `-U, --until <TIME>` | Until time (disables streaming) |

Filter syntax: text search (`"error"`), attributes (`@level:error`), operators (`AND`, `OR`, `-`)

### `railway open`
Open Railway dashboard in browser. `-p, --print` to print URL instead.

### `railway project`
Manage projects. Subcommands: `list`/`ls`, `link`, `delete`/`rm`/`remove`

### `railway redeploy`
Redeploy most recent deployment (triggers new build).

Use for: applying env var changes, restarting crashed service, fresh build.

### `railway restart`
Restart most recent deployment (NO rebuild — reuses image).

Faster than redeploy. Use when only a process restart is needed.

### `railway run` (alias: `local`)
Execute a command locally with Railway environment variables injected.

| Flag | Description |
|------|-------------|
| `-s, --service` | Service for variables |
| `-e, --environment` | Environment |
| `-p, --project` | Project ID |
| `--no-local` | Skip local develop overrides |

Exit code matches the executed command.

### `railway scale`
Scale service across regions. Dynamic flags: `--<REGION>=<N>`.

```bash
railway scale --us-west4=2 --europe-west4=1
```

Common regions: `us-west4`, `us-east4`, `europe-west4`, `asia-southeast1`

### `railway service`
Manage a specific service.

Subcommands: `link`, `status`, `logs`, `redeploy`, `restart`, `scale`

| Subcommand | Key Options |
|-----------|-------------|
| `status` | `-a, --all` (all services), `--json` |
| `logs` | Same as `railway logs` |
| `redeploy`/`restart` | `-y`, `--json` |
| `scale` | Same as `railway scale` |

### `railway shell`
Open interactive shell with Railway env vars. Sets `IN_RAILWAY_SHELL=true`.

### `railway ssh`
Shell into deployed Railway container (WebSocket-based, not standard SSH).

| Flag | Description |
|------|-------------|
| `-p, --project` | Project |
| `-s, --service` | Service |
| `-e, --environment` | Environment |
| `-d, --deployment-instance` | Specific instance |
| `--session` | Use tmux session |

⚠️ No SCP/SFTP, no port forwarding, no IDE integration.

### `railway starship`
Output project metadata as JSON for Starship prompt.

### `railway status`
Display linked project, environment, service info. `--json` for JSON.

### `railway unlink`
Remove link between directory and Railway project/service.

| Flag | Description |
|------|-------------|
| `-s, --service` | Unlink only service (keep project link) |
| `-y, --yes` | Skip confirmation |

### `railway up`
Upload and deploy local code.

| Flag | Description |
|------|-------------|
| `-d, --detach` | Don't attach to logs |
| `-c, --ci` | Build logs only, exit after build |
| `-s, --service` | Target service |
| `-e, --environment` | Target environment |
| `-p, --project` | Target project |
| `--no-gitignore` | Include .gitignored files |
| `--path-as-root` | Path argument = archive root |
| `--verbose` | Verbose output |
| `--json` | JSON logs (implies CI mode) |

Respects `.gitignore`, `.railwayignore`. Ignores `.git` and `node_modules`.

Deploy specific path: `railway up ./backend`

Exit codes: 0 (success), 1 (failed/crashed)

### `railway upgrade`
Upgrade CLI to latest version. `--check` to show install method only.

### `railway variable` (aliases: `variables`, `vars`, `var`)
Manage environment variables.

Subcommands: `list`/`ls`, `set`, `delete`/`rm`/`remove`

| Subcommand | Key Options |
|-----------|-------------|
| `list` | `-k, --kv` (KEY=VALUE format), `--json` |
| `set` | `--stdin`, `--skip-deploys`, `--json` |
| `delete` | `--json` |

### `railway volume`
Manage persistent storage volumes.

Subcommands: `list`/`ls`, `add`/`create`, `delete`/`remove`/`rm`, `update`/`edit`, `detach`, `attach`

| Subcommand | Key Options |
|-----------|-------------|
| `add` | `-m, --mount-path <PATH>` (must start with `/`) |
| `delete` | `-v, --volume`, `-y`, `--2fa-code` |
| `update` | `-v, --volume`, `-m, --mount-path`, `-n, --name` |
| `detach` | `-v, --volume`, `-y` |
| `attach` | `-v, --volume`, `-y` |

### `railway whoami`
Show current logged-in user info. `--json` for JSON.

## Key Pitfalls & Gotchas

1. **`railway up` vs `railway deploy`**: `up` deploys YOUR code; `deploy` deploys pre-built TEMPLATES only.
2. **`redeploy` vs `restart`**: `redeploy` = new build; `restart` = reuse image (no build).
3. **`shell` vs `run`**: `shell` = interactive session; `run` = single command + exit.
4. **`ssh` limitations**: WebSocket-based, NOT standard SSH. No SCP/SFTP, no tunneling.
5. **`.railway/` directory**: Created by `railway link`. Add to `.gitignore`.
6. **CI/CD**: Use `RAILWAY_TOKEN` for project-scoped, `RAILWAY_API_TOKEN` for account-scoped.
7. **Browserless login**: Use `railway login --browserless` in SSH/headless environments.
8. **Logs default**: If latest deployment failed, build logs shown first by default.
9. **Volumes**: Mount path must start with `/`. Deleting a volume is permanent.
10. **Custom domains**: Both CNAME and TXT records are required (shown by CLI).
11. **Scaling**: Auto-triggers redeploy. Use dynamic `--<REGION>=<N>` flags.
12. **`connect`**: Requires TCP Proxy enabled on database + local client installed.
13. **2FA**: Some destructive operations require `--2fa-code <CODE>`.
14. **Global `-s` and `-e`**: Target service and environment across most commands.
15. **JSON output**: Add `--json` to most commands for machine-readable output.

## Telemetry Opt-Out

```bash
export DO_NOT_TRACK=1           # Standard
export RAILWAY_NO_TELEMETRY=1  # Railway-specific
```

## Deployment Status Values

`SUCCESS`, `FAILED`, `CRASHED`, `BUILDING`, `DEPLOYING`, `INITIALIZING`, `WAITING`, `QUEUED`, `REMOVED`, `REMOVING`