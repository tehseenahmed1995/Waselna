# Waselna - AWS Free Tier Demo Deployment Guide (no Terraform)

This guide deploys the Waselna platform to AWS **for a demonstration only**,
using **AWS web console clicks only** — no Terraform, no ECS, no GitHub
Actions, and no AWS CLI required. The only commands you run are on your own
machine (`docker`, `ssh`, `scp`) and on the EC2 instance itself. A short
appendix at the end explains how to configure the AWS CLI too, in case you
later prefer commands over clicks; it is optional.

It exists for the case "I need a public demo URL for a few days, at (almost)
zero cost". For the real, pipeline-driven production topology on ECS Fargate,
use `docs/deployment/CICD.md` instead.

---

## 1. What this deployment looks like

```
                     Browser
                        |
                    HTTP :80
                        |
             +----------------------+
             |  nginx proxy         |   docker/demo/nginx.conf
             |  (docker/demo)       |
             +----------+-----------+
                        |
        path routing inside one nginx container:
          /api/*          -> backend  container (:8000, php-fpm + nginx)
          /app/*           -> reverb  container (:8080, websockets)
          everything else -> frontend container (:80, SPA static bundle)
                        |
   all on ONE EC2 t3.micro (free tier):
   backend | queue worker | reverb | frontend | redis container
                        |
                +-------v--------+
                | RDS PostgreSQL |   db.t3.micro (free tier),
                | + PostGIS      |   the only managed piece
                +----------------+
```

Differences from the ECS topology in `docs/deployment/CICD.md`:

- One **EC2 t3.micro** runs the whole stack with Docker Compose, using the
  same production images (`docker/backend-prod/`, `docker/frontend-prod/`).
- The **nginx proxy** replaces the Application Load Balancer: one public port
  (80), one origin in the browser, and websocket upgrade handling for Reverb.
- **Redis** runs as a plain container on the box instead of ElastiCache.
- **RDS db.t3.micro** keeps PostgreSQL (and the PostGIS extension) managed and
  still inside the free tier.

### Cost reality on a new AWS account (12-month free tier)

| Resource | Free tier allowance | This deployment |
| --- | --- | --- |
| EC2 t3.micro | 750 hours/month (enough to run 24/7) | inside |
| EBS gp3/gp2 storage | 30 GB/month | 8 GB root volume, inside |
| RDS db.t3.micro + storage | 750 hours/month, 20 GB | inside |
| Elastic IP | free while attached to a running instance | inside |
| Data transfer out | 100 GB/month | a demo stays far below |
| ALB, NAT gateway, ElastiCache, ECS Fargate | **not free** | **not used here** |

So the bill for a demo kept running is approximately **$0** while the free
tier lasts, plus cents for EBS/ECR overhead. After the free tier expires the
same stack costs roughly $20/month; tear it down when the demo is over
(section 11).

### Safety limits accepted on purpose

- One instance, one container of each role: no high availability, no rolling
  deploys. Restart policy is `unless-stopped`, so a reboot recovers the stack.
- Plain HTTP only. HTTPS needs a domain and a certificate; that is the
  production guide's territory. Browsers allow unencrypted websockets only on
  unencrypted pages, which is exactly what this proxy serves, so realtime
  tracking still works.
- Secrets live in one `chmod 600 demo.env` file on the instance. Never reuse
  those credentials anywhere real.

---

## 2. Prerequisites and region choice

- A new-ish AWS account with the 12-month free tier still active, and sign-in
  access to the AWS web console.
- Docker locally to build the two images.
- `ssh` and `scp` access from your machine to AWS.
- No AWS CLI, no Terraform, no pipeline credentials are needed anywhere in
  this guide.

### Region: `me-south-1` (Bahrain)

Everything below assumes the **Middle East (Bahrain)** region. It is the AWS
region closest to Saudi Arabia — the lowest-latency choice for viewers there —
and it offers the free-tier sizes this guide uses (`t3.micro` for EC2,
`db.t3.micro` for RDS). The alternative is `me-central-1` (UAE), one hop
farther but equally capable; use it only if Bahrain lacks capacity.

Do this once, in the console, before any other step:

1. Sign in, open the region selector at the top right of the console, and set
   **Middle East (Bahrain) / me-south-1**. Every console page you open
   afterwards creates its resources in that region; switching regions mid-way
   is the classic way to "lose" a resource in the console.
2. Add a safety net so a mistake pages you instead of billing you:
   **Billing & Cost Management -> Budgets -> Create budget** (left menu under
   Billing, in the console home region view). Create a **Zero spend budget**
   or a monthly cost budget of, say, **1 USD**, with your email as the alert
   recipient. The free-tier resources in this guide keep it at zero, so any
   alert means something was created outside the intended shape.

---

## 3. Reserve a stable public address (Elastic IP)

A t3.micro gets a new public DNS name on every stop/start, and the frontend
image bakes that host into its bundle (section 6). Reserve the address once.

Console path:

1. **EC2 -> Elastic IPs** (left menu under Network & Security).
2. **Allocate Elastic IP address**, leave the pool as **Amazon's pool of
   IPv4 addresses**, confirm.
3. The new address appears in the list. Click its **Allocation ID**, then the
   linked instance column later (section 5 associates it).

Record two things from the row/detail view: the **Public IP** and the
**Reverse DNS / public DNS name** AWS derives for it (visible in the address's
detail page, of the form `ec2-<dashes>-<region>.compute.amazonaws.com`).
Every `REPLACE_ME_PUBLIC_HOST` below is that DNS name (or the raw IP). The
address bills nothing while it stays attached to a running instance.

---

## 4. Create the RDS PostgreSQL database (free tier)

Console path:

1. **RDS -> Create database**.
2. Choose **Standard create**, engine **PostgreSQL**, edition
   **PostgreSQL**, version the latest 16.x.
3. Templates: **Free tier** (this pins `db.t3.micro` and 20 GB gp2 storage).
4. DB instance identifier: `waselna-demo` (**`TODO(you)`**).
5. Master username `waselna`; master password: generate and store one
   (**`TODO(you)`**, this is the `DB_PASSWORD` of `demo.env`).
6. Connectivity: **Public access: yes** (single-box demo; the EC2 security
   group below is the only peer allowed in), and create a new security group
   named `waselna-demo-db`.
7. Additional configuration: initial database name `waselna`
   (**`TODO(you)`** keep this value), disable automated backups and storage
   autoscaling for a zero-cost demo.
8. Create, wait ~5 minutes, and copy the **writer endpoint**.

PostGIS needs no manual step: the `2024_01_07` migration runs
`CREATE EXTENSION IF NOT EXISTS postgis`, and the RDS master user is allowed
to install it.

One security-group rule is still required, and it is created **after**
section 5 launches the instance, because its source is that instance's
security group: open **EC2 -> Security Groups -> `waselna-demo-db` -> Inbound
rules -> Edit inbound rules -> Add rule** with type **PostgreSQL**, port
**5432**, source **Custom**, and pick `waselna-demo-app` from the dropdown.
Save. Until this rule exists, the backend container cannot reach the
database and `/api/v1/health` will report the database unreachable.

Record: endpoint (**`TODO(you)`**, the `DB_HOST` of `demo.env`), password,
database name, username.

---

## 5. Launch the EC2 instance (free tier)

Console path:

1. **EC2 -> Launch instance**, name `waselna-demo`.
2. AMI: **Ubuntu Server 24.04 LTS**.
3. Instance type: **t3.micro** (the free-tier eligible size; t2.micro also
   works where t3.micro is not free-tier listed).
4. Key pair: create `waselna-demo-key` and download the `.pem`
   (**`TODO(you)`**; `chmod 400` it locally).
5. Network settings: create a security group `waselna-demo-app` allowing
   - SSH (22) from **My IP** only,
   - HTTP (80) from anywhere `0.0.0.0/0` (that is the demo URL).
6. Storage: 8 GB gp3 (well inside the 30 GB allowance).
7. Advanced -> User data: paste the bootstrap below so Docker is present on
   first boot.

```bash
#!/bin/bash
set -euo pipefail
apt-get update
apt-get install -y ca-certificates curl
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
```

8. Launch, then associate the Elastic IP from section 3: **EC2 -> Elastic
   IPs -> select the address -> Actions -> Associate Elastic IP address**,
   choose the `waselna-demo` instance, associate.

9. Wait for the instance state **Running** and status check **2/2 passed**,
   then connect: **select the instance -> Connect** shows the exact
   `ssh -i ... ubuntu@<host>` line; run it from your machine.

Add 1 GB of swap so the 1 GiB box survives image loading and PHP spikes,
then verify Docker over that SSH session:

```bash
sudo fallocate -l 1G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
docker version && docker compose version
```

---

## 6. Build the two images on your laptop

Do this in the repository root. The API base can stay relative (`/api/v1`)
because the proxy keeps the SPA and the API on one origin; the websocket host
is baked into the bundle, so it must already be the Elastic IP's DNS name.

```bash
DEMO_HOST=REPLACE_ME_PUBLIC_HOST          # TODO(you): from section 3

docker build -f docker/backend-prod/Dockerfile \
  -t waselna/backend:demo .

docker build -f docker/frontend-prod/Dockerfile \
  --build-arg VITE_API_BASE_URL=/api/v1 \
  --build-arg VITE_REVERB_APP_KEY=waselna-demo-key \
  --build-arg VITE_REVERB_HOST="$DEMO_HOST" \
  --build-arg VITE_REVERB_PORT=80 \
  --build-arg VITE_REVERB_SCHEME=ws \
  -t waselna/frontend:demo .
```

Notes:

- `REVERB_APP_KEY` in `demo.env` (section 8) must equal the
  `VITE_REVERB_APP_KEY` build arg, otherwise the browser's websocket handshake
  is rejected.
- Rebuild the frontend image if the public host ever changes (new Elastic IP).

---

## 7. Ship the images to the instance

The pipeline pushes to ECR; for a demo, streaming the images over SSH avoids
ECR storage billing entirely. From the repository root:

```bash
ssh -i waselna-demo-key.pem ubuntu@$DEMO_HOST mkdir -p ~/waselna/docker/demo
scp -i waselna-demo-key.pem \
  docker/demo/docker-compose.yml docker/demo/nginx.conf \
  docker/demo/php-fpm-demo.conf docker/demo/php-demo.ini \
  docker/demo/demo.env.example \
  ubuntu@$DEMO_HOST:~/waselna/docker/demo/

docker save waselna/backend:demo waselna/frontend:demo \
  | gzip | ssh -i waselna-demo-key.pem ubuntu@$DEMO_HOST \
    'gunzip | docker load'
```

Transfer takes a few minutes for a few hundred MB. (Alternative: push to ECR
and `docker login` on the instance; ECR offers 500 MB-month of private storage
free, which these two images may exceed.)

---

## 8. Configure the runtime environment on the instance

SSH in and finish the env file; it feeds the backend, worker, and reverb
containers exactly the way the ECS task definition feeds them on the real
topology:

```bash
cd ~/waselna/docker/demo
cp demo.env.example demo.env
chmod 600 demo.env
nano demo.env    # or vim
```

Fill every `TODO(you)`:

| Placeholder | Value from |
| --- | --- |
| `REPLACE_ME_PUBLIC_HOST` (APP_URL, REVERB_HOST, WEB_CLIENT_ORIGINS) | Elastic IP DNS name (section 3) |
| `REPLACE_ME_RDS_ENDPOINT` | RDS writer endpoint (section 4) |
| `REPLACE_ME_DB_PASSWORD` | RDS master password (section 4) |
| `REPLACE_ME_REVERB_SECRET` | any random string, e.g. `openssl rand -hex 24` |
| `REPLACE_ME_DEMO_PASSWORD` | demo admin login; throwaway value only |

Then generate the application key with the very image that will use it, and
paste the printed `base64:...` line into `APP_KEY=`:

```bash
docker compose --env-file demo.env run --rm backend php artisan key:generate --show
```

The trailing command overrides the service's `serve-http` command, so the
container prints the key and exits instead of serving traffic.

---

## 9. Start the stack, migrate, seed, verify

```bash
cd ~/waselna/docker/demo
docker compose --env-file demo.env up -d          # starts proxy/frontend/backend/worker/reverb/redis
docker compose --env-file demo.env ps            # all six must be Up/running

# Migrate and seed once, through the image's one-off migration path.
docker compose --env-file demo.env run --rm \
  -e RUN_MIGRATIONS=true -e RUN_SEED=true backend

docker compose --env-file demo.env up -d         # recreate anything the one-off run disturbed
```

Then verify, from your laptop:

```bash
curl -i "http://$DEMO_HOST/api/v1/health"        # expect HTTP 200 and the health JSON envelope
```

Open `http://$DEMO_HOST/` in a browser, sign in as the seeded admin using the
`SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` from `demo.env`, place an order, and
watch the rider tracking page: the websocket badge confirms the
`/app/` proxy path to Reverb works. Useful diagnostics on the instance:

```bash
docker compose --env-file demo.env logs -f backend
docker compose --env-file demo.env logs -f worker reverb proxy
```

The same `/api/v1/health` endpoint is the pipeline's smoke test in the ECS
topology, so a 200 here means the platform's own probe passes: PostgreSQL,
Redis-backed Cache_Store, and the queue connection are all reachable.

---

## 10. Day-to-day demo operations

| Purpose | Command (in `~/waselna/docker/demo`) |
| --- | --- |
| Follow logs | `docker compose --env-file demo.env logs -f backend` |
| Restart everything | `docker compose --env-file demo.env restart` |
| Stop (instance keeps billing) | `docker compose --env-file demo.env down` |
| Re-seed demo data | `docker compose --env-file demo.env run --rm -e RUN_MIGRATIONS=true backend` |
| Re-run migrations only | same command without `RUN_SEED` |
| New backend/worker/reverb after code changes | rebuild `waselna/backend:demo` locally, `docker save ... | gzip | ssh ... docker load`, then `docker compose --env-file demo.env up -d` |

An EC2 **stop/start** keeps the stack (Docker restarts it) but changes the
public DNS name unless the Elastic IP is associated; it stays associated, so
the address survives. Deleting the Elastic IP allocation is what changes it.

---

## 11. Tear everything down when the demo ends

Do these in order so nothing keeps billing:

1. **EC2 -> Instances** terminate `waselna-demo` (also deletes its 8 GB volume
   with "Delete on termination", which is the default).
2. **EC2 -> Elastic IPs** release the address (an unattached Elastic IP bills
   hourly; an attached one never does).
3. **RDS -> Databases** delete `waselna-demo`, and choose **not** to take a
   final snapshot (a retained snapshot bills storage).
4. Delete the `waselna-demo-app` and `waselna-demo-db` security groups.
5. Locally, delete the key pair if you will not demo again
   (**EC2 -> Key pairs**).

---

## 12. Optional: configuring the AWS CLI

Everything above is doable from the web console alone; read this section only
if you want command-line control later (batch teardown, scripting, or
inspecting resources from your machine instead of hunting console pages).

### 12.1 Create a programmatic user (in the console)

1. **IAM -> Users -> Create user**, name `waselna-demo-cli`.
2. On the permissions page, **Attach policies directly** and add
   **AdministratorAccess**. This is acceptable only for a throwaway demo
   account; on any shared account, attach a narrower policy scoped to EC2,
   RDS, and the resources this guide touches.
3. Finish creation, open the user, **Security credentials -> Create access
   key**, choose the **Command Line Interface (CLI)** use case, confirm the
   recommendation warning, and **download the .csv** (or copy the Access key
   ID and Secret access key immediately — the secret is shown only once).
4. Treat the secret like the RDS password: it is a long-lived credential.
   Delete the access key (**IAM -> Users -> waselna-demo-cli -> Security
   credentials**) when the demo is over.

### 12.2 Install and configure the CLI (on your machine)

Install AWS CLI v2 (package managers carry it as `awscli`; the official
bundled installer is at `https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html`),
then run:

```bash
aws configure
```

Answer the prompts; the region line is what keeps the CLI pointed at the same
region the console used:

| Prompt | Value |
| --- | --- |
| AWS Access Key ID | from the CSV in 12.1 |
| AWS Secret Access Key | from the CSV in 12.1 |
| Default region name | `me-south-1` |
| Default output format | `json` |

That writes `~/.aws/credentials` and `~/.aws/config`; on a shared machine,
`chmod 600 ~/.aws/credentials`. Verify:

```bash
aws sts get-caller-identity      # must print the waselna-demo-cli ARN and the account id
aws ec2 describe-regions --region me-south-1 >/dev/null && echo "region reachable"
```

### 12.3 What the CLI is convenient for here

| Console step in this guide | CLI equivalent |
| --- | --- |
| Section 3, allocate the address | `aws ec2 allocate-address --domain vpc` |
| Section 4, RDS security-group rule | `aws ec2 authorize-security-group-ingress --group-id <db-sg-id> --protocol tcp --port 5432 --source-group <app-sg-id>` |
| Section 11, teardown | `aws ec2 terminate-instances --instance-ids <id>`, then release the Elastic IP and delete the DB instance |

Note for the CLI users among these commands: RDS is addressed as
`aws rds delete-db-instance --db-instance-identifier waselna-demo
--skip-final-snapshot`, and the security-group IDs come from
`aws ec2 describe-security-groups --group-names waselna-demo-app waselna-demo-db`.

---

## 13. Related documents

- `docs/deployment/CICD.md` - the production ECS/Terraform pipeline. Move to
  it when the demo graduates to something with uptime expectations, HTTPS, and
  a managed Redis.
- `docs/LOCAL-DEVELOPMENT.md` and `docs/architecture/local.md` - local Docker
  Compose development; the same env-variable contract documented there applies
  to `demo.env`.
