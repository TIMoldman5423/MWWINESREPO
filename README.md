# MW Auction Search — hosted version

Same server as the Langton's one, with its own web address, its own users, and its own section of the shared database.

## What it does
- Invitation-only sign-in, terms acceptance, admin page at `/admin`, counts of catalogue loads (name and lot count only).
- Serves the page from `app/index.html`. To update the app for everyone: replace that file and push.

## What it never does
It does not contain, receive, store or serve any catalogue. The page ships with no lot data. Each person captures the catalogue in their own browser and loads the file themselves. Keep it that way.

## Files you may edit
- `app/index.html` the app
- `terms.html` and `terms-intro.txt` the terms people must accept (changing either makes everyone accept again)
- `invite.txt` the closing paragraphs of the invitation email

## Deploy on Railway (same project as the Langton's app)
1. New GitHub repo from this folder (files at the top level).
2. In the existing Railway project: **+ New > GitHub Repo** and pick the new repo. Do not add another database.
3. Variables on this new service:
   - `DATABASE_URL` = reference to the existing Postgres service's `DATABASE_URL`
   - `DB_SCHEMA` = `mw`  (this keeps its users separate from the other app)
   - `SESSION_SECRET` = a different long random string
   - `ADMIN_EMAIL`, `ADMIN_PASSWORD`
   - `NODE_ENV` = `production`
   - `APP_NAME` = a name for the page, e.g. `Auction Search`
4. Settings > Networking > Generate Domain, then add `PUBLIC_URL` = that https address.
5. Sign in, accept the terms, open `/admin`, invite people.

## Tests
`npm install && npm test`
