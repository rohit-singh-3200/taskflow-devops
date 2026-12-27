# TaskFlow · Flask deployments with GitHub Actions

TaskFlow is a Flask task manager backed by MySQL. I use it to follow a change from a Git commit to a running container on EC2. The deployment job depends on the image build and publish job.

```mermaid
flowchart TD
    A[Push to main] --> B[Install Python dependencies]
    B --> C[Build Docker image]
    C --> D[Push latest to Docker Hub]
    D -->|Successful build job| E[SSH to EC2]
    E --> F[Docker Compose pull and up]
    F --> G[Flask on port 5000]
    G --> H[MySQL 8 and persistent volume]
```

## Run on a development machine

Install Docker with Compose v2. From the project root, create an untracked `.env` with `DB_HOST=mysql`, `DB_USER=root`, `DB_NAME=taskflow`, a unique `DB_PASSWORD` and a random `SECRET_KEY`. The [local Compose file](docker-compose.yml) maps `DB_PASSWORD` to the initial MySQL root password. Use this configuration only for an isolated local test.

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail 30 mysql taskflow
```

Open [TaskFlow](http://localhost:5000/), register a test user, create a task and mark it complete. If the first request fails, wait for MySQL to finish initialising and retry. The local file orders startup without a readiness check. Use `docker compose down` to stop the stack while retaining its database volume.

## Deploy an independent copy

1. Read [the workflow](.github/workflows/ci.yml) and [production Compose file](docker-compose.prod.yml). Replace the published image name in both with your own Docker Hub repository. The current workflow publishes the mutable `latest` tag.
2. On the EC2 host, install Docker and Compose, prepare the `taskflow-devops` directory in the SSH user's home and place the production Compose file and `mysql/init.sql` there. The workflow updates images only. Sync changes to host configuration separately.
3. Create a host-only `.env` with the variables above, a dedicated non-root `DB_USER`, its password and a separate `MYSQL_ROOT_PASSWORD`. Production Compose waits for the MySQL health check.
4. Configure `DOCKER_USERNAME`, `DOCKER_TOKEN`, `EC2_HOST`, `EC2_USER` and `EC2_SSH_KEY` in Actions. Review the target before pushing to `main`. Keep the Flask debug server isolated from public traffic.
5. After a run, check `docker compose -f docker-compose.prod.yml ps` on the host and repeat the task test. A green build alone does not verify the web application.

**Data safety.** [The initialisation script](mysql/init.sql) drops and creates tables. Use it only for a fresh database. Never rerun it against data you need. Back up persistent data before changing the stack.

See [LICENSE](LICENSE).
