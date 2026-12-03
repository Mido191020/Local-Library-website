# Local Library

A server-rendered library catalog built with Express, Mongoose, and Pug. The application provides catalog pages and CRUD routes for books, authors, genres, and book instances.

## Requirements

- Node.js and npm.
- A reachable MongoDB database.

## Configure

The application reads `config.env` from the repository root. Create this file locally with:

```env
DATABASE=mongodb://127.0.0.1:27017/local_library
SESSION_SECRET=replace-with-a-long-random-secret
PORT=3000
```

Use your own MongoDB connection string as needed. Keep `config.env` out of version control. `SESSION_SECRET` is required at startup; production sessions use secure cookies and therefore require HTTPS.

## Run locally

```sh
npm install
npm run serverstart
```

Open `http://localhost:3000`. To run without auto-restart, use `npm start`.

## Project structure

- `routes/` — catalog routes.
- `controllers/` — request handling.
- `models/` — Mongoose schemas.
- `views/` — Pug templates.
- `public/` — static assets.

There is no test script in `package.json`. The application writes Winston logs to `combined.log` and `error.log` at runtime.
