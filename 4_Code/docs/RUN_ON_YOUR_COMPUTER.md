# Run CarePulse on your computer

CarePulse is a research prototype. Do not enter real patient information.

Use Google Chrome. No email account is needed: verification codes are printed in the terminal.

## Option A: Docker (fewest installs)

> This route has not been test-run yet. If a step fails, use Option B.

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) and Git.

```bash
git clone https://github.com/monish8805/carepulse.git
cd carepulse
cp .env.example .env
```

Open `.env` and replace the values of `JWT_SECRET` and `ML_API_KEY` with two different long random strings. Then:

```bash
docker compose up --build        # first run takes several minutes; leave it running
```

In a second terminal, in the same folder, create the owner account:

```bash
docker compose exec -e OWNER_EMAIL=owner@example.com -e OWNER_PASSWORD='DemoOwner#2026' backend node dist/scripts/seedOwner.js
```

Read verification codes with `docker compose logs backend | grep OTP`.

To load demo patients (after you have a doctor account, see the user manual):

```bash
docker compose cp ml-service backend:/app/ml-service
docker compose exec backend node dist/scripts/seedSepsisDemo.js doctor@example.com
```

## Option B: without Docker (macOS or Linux)

You need Git, Node.js 22 or newer, [MongoDB](https://www.mongodb.com/docs/manual/installation/) running locally, and [uv](https://docs.astral.sh/uv/).

One-time setup:

```bash
git clone https://github.com/monish8805/carepulse.git
cd carepulse
npm install
(cd backend && npm install && cp .env.example .env)
for app in patient hospital owner; do cp $app-frontend/.env.local.example $app-frontend/.env.local; done
(cd ml-service && uv venv --python 3.11 .venv && uv pip install --python .venv/bin/python -r requirements.txt)
```

In `backend/.env`, set `BREVO_API_KEY=` (empty), `OWNER_EMAIL=owner@example.com` and `OWNER_PASSWORD=DemoOwner#2026`. Then create the owner account:

```bash
(cd backend && npm run seed:owner)
```

Start each of these in its own terminal:

```bash
cd ml-service && ./start.sh
cd backend && npm run dev                 # verification codes appear here
cd patient-frontend && npm run dev
cd hospital-frontend && npm run dev
cd owner-frontend && npm run dev
```

To load demo patients (after you have a doctor account):

```bash
cd backend && npm run seed:sepsis-demo -- doctor@example.com
```

## Addresses

| Portal | Address |
|---|---|
| Patient | http://localhost:3001 |
| Hospital | http://localhost:3002 |
| Owner | http://localhost:3003 |

Next: follow the [user manual](USER_MANUAL.md).
