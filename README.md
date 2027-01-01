# QuickOps Request Queue

QuickOps is a request triage app built with Next.js, TypeScript, and SQLite. Use it to review incoming requests, add new work, and assign requests based on priority, skills, and available capacity.

## Setup

You need Node.js 24 or later. The app uses Node's built-in `node:sqlite` module.

```bash
npm install
npm run dev
```

Then open `http://localhost:3000` in your browser.

## Commands

Run these commands from the project folder:

```bash
npm run dev
npm run build
npm start
npm test
npm run lint
```

## API

- `GET /api/queue` returns the agents and requests.
- `POST /api/requests` creates a request. Provide `title`, `priority`, `skill`, and `effortPoints` as JSON.
- `POST /api/assign` runs assignment and returns `assignedCount` and `unassignedIds`.

For example, create a request with:

```bash
curl -X POST http://localhost:3000/api/requests -H "Content-Type: application/json" -d "{\"title\":\"Investigate slow endpoint\",\"priority\":2,\"skill\":\"api\",\"effortPoints\":2}"
```

## Data and assignment

On first launch, the app reads its initial agents and requests from `seed.json` in the project root. It loads the seed only once; later edits to that file won't overwrite database records. The SQLite database is stored at `data/ops-queue.db`, so requests and assignments remain available after a restart.

Existing assignments are preserved and count toward each agent's capacity. Each run considers only unassigned requests and recalculates their unassigned reasons, so a request may be assigned later if capacity or agent availability changes.

Requests are processed by priority, then `createdAt`, then ID. Among agents with the required skill and enough capacity, the app chooses the one with the most capacity left. If agents are tied, the lowest agent ID wins.

## Screenshot

- Screenshot: [queue-screenshot.png](queue-screenshot.png)

## Project status

Time spent: About 10 minutes on implementation, testing, and packaging.

Not included: authentication, a live deployment, a database migration framework, or end-to-end browser tests.
