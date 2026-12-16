# tmpl-javascript-pnpm-express

KubeRocketCI template for a TypeScript web service built with Express 5 and pnpm.

It is a minimal HTTP service with one route, Vitest and Supertest tests, ESLint and Prettier.

## Stack

| Component       | Version                                       |
| --------------- | --------------------------------------------- |
| Node.js         | 26 (Dockerfile base `node:26.2.0-alpine3.23`) |
| Express         | 5                                             |
| TypeScript      | 6                                             |
| Package manager | pnpm                                          |
| Tests           | Vitest, Supertest, V8 coverage                |

## Scripts

```bash
pnpm install --frozen-lockfile            # install dependencies
pnpm run dev       # start with auto-reload on http://localhost:8080
pnpm run build     # compile TypeScript to dist/
pnpm start               # run the compiled service
pnpm run test      # run the tests
pnpm run test:coverage   # tests with coverage (text and lcov in coverage/)
pnpm run lint      # ESLint
pnpm run format:check    # Prettier
```

The port comes from `PORT` (default `8080`). `.env` is read if it exists, see `.env.example`.

## Docker

The Dockerfile copies `dist/` and `node_modules/`, so install and build first:

```bash
pnpm install --frozen-lockfile && pnpm run build
docker build -t tmpl-javascript-pnpm-express .
docker run --rm -p 8080:8080 tmpl-javascript-pnpm-express
```

## Layout

```
src/app.ts         the Express app (importable for tests)
src/index.ts       starts the server
src/app.test.ts    tests
vitest.config.ts   test and coverage settings
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
