# Hanging Piece backend

## Stack

- **Runtime**: Node.js
- **Language**: TypeScript
- **Server Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: Better Auth
- **Validation**: Zod

## Setup

This project uses [pnpm](https://pnpm.io/) as the package manager.

1. Install pnpm if you haven't already:

   ```bash
   npm install -g pnpm
   ```

2. Install dependencies:

   ```bash
   pnpm install
   ```

3. Initialize db for auth:
   ```bash
   pnpm run auth-db-generate
   ```

## Scripts

Available pnpm scripts for development and deployment:

- `pnpm run build` - Compiles TypeScript source files to JavaScript in the `dist` directory
- `pnpm run start` - Runs the compiled application from `dist/index.js`
- `pnpm run build-n-start` - Builds the project and then starts the application
- `pnpm run dev` - Runs the application in development mode with file watching using `tsx`

## Running with PM2

Run the following from the backend directory on the server after installing
dependencies and configuring `.env`:

```bash
pnpm run pm2-start
pm2 save
```

PM2 writes logs to its default log directory (`~/.pm2/logs`). The ecosystem
file sets the working directory to the backend directory. This
matters because the application loads `.env`, `init.sql`, and, by default,
the SQLite database using relative paths. It runs one process in fork mode.
For normal code deployments, use `pnpm run pm2-restart` after updating the
checkout. It builds before restarting the process.

If `pm2 list` shows this app in cluster mode, or its saved configuration is
otherwise out of date, first build successfully, then replace only this app's
PM2 entry and save the resulting process list:

```bash
pnpm run build
pm2 delete hanging-piece-backend
pm2 start ecosystem.config.cjs --only hanging-piece-backend
pm2 save
pm2 describe hanging-piece-backend
```

Replacing the entry causes a brief outage. `pm2 save` saves the entire current
PM2 process list, including other applications. Configure PM2 startup for the
server's service user if it has not already been configured; see the command
printed by `pm2 startup` and then run `pm2 save`.

If the app keeps restarting, inspect the error before replacing the entry:

```bash
pm2 describe hanging-piece-backend
pm2 logs hanging-piece-backend --lines 200 --nostream
```

Also check the PM2 daemon logs and system journal for an out-of-memory kill
or a full disk (`tail -n 200 ~/.pm2/pm2.log`,
`journalctl -k --since '2 days ago'`, and `df -h`). Avoid sharing secrets
from logs or environment settings. PM2 stops retrying after 10 consecutive
starts that fail within 10 seconds, so a persistent startup error needs to be
fixed before restarting the app. The process list alone cannot identify the
cause of a crash.

An `ENOENT` error in the PM2 daemon log for an old checkout's log path means
the saved PM2 entry still points there. Verify the current checkout's `.env`
and SQLite database path before replacing the entry, especially if the default
relative database path was used. PM2's saved script, working directory, and
log paths do not automatically follow a moved checkout.

## Path Aliases

This project uses the `#src` alias for clean import paths throughout the codebase.

### Configuration

**Development (TypeScript compilation):**

- `tsconfig.json` maps `"#src/*": ["./src/*.js"]` in `compilerOptions.paths`
- Enables TypeScript to resolve imports like `import { env } from "#src/config/env"`

**Runtime (Node.js):**

- `package.json` maps `"#src/*": "./dist/*.js"` in the `imports` field
- Allows the compiled JavaScript to resolve paths to the built `dist` directory

### Usage Example

```typescript
// Instead of: import { env } from "../../config/env"
// Use: import { env } from "#src/config/env"
import { env } from "#src/config/env";
```

This setup provides clean, consistent imports while supporting both development and production environments.
