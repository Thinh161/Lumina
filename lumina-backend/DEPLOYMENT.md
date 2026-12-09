# Lumina deployment

This project uses Railway for the Express API and MySQL database, and Vercel
for the Expo web export.

## 1. Prepare MySQL

Create a MySQL database in Railway and import `mysql/du_lieu_app_doc_truyen.sql`
once into a new, empty database. The SQL file no longer drops the database, but
its table and sample-data statements are intended for initial setup, not repeated
migrations. Back up any existing database before changing its schema.

Do not run the SQL file against a database containing data you need to keep.

## 2. Deploy the API to Railway

1. Create an empty Railway project, then add a MySQL service.
2. Add an empty service for the API. In its Settings, set the Root Directory to
   `/lumina-backend` and the Railway Config File path to
   `/lumina-backend/railway.json`. Connect the service to the `Thinh161/Lumina`
   GitHub repository and select the branch you want to deploy.
3. Import `mysql/du_lieu_app_doc_truyen.sql` into the Railway database once.
   One private option is to install the Railway CLI (`npm install -g
   @railway/cli`), run `railway login` and `railway link` from a local clone,
   then run `railway connect <MySQL-service-name> --tunnel-only`. While that
   tunnel is open, connect a MySQL client such as MySQL Workbench to the local
   host and port printed by the CLI, and run the SQL file. The database user
   must be allowed to create `AppDocTruyen`. Do not enable public database
   access just to import the schema.
4. Configure these variables on the API service using Railway reference
   variables from the MySQL service:
   - `DB_HOST` = `${{MySQL.MYSQLHOST}}`
   - `DB_PORT` = `${{MySQL.MYSQLPORT}}`
   - `DB_USER` = `${{MySQL.MYSQLUSER}}`
   - `DB_PASSWORD` = `${{MySQL.MYSQLPASSWORD}}`
   - `DB_NAME` = `AppDocTruyen` (the SQL file creates/uses this database)
   - `CORS_ORIGINS` = the Vercel website origin, for example
     `https://your-lumina-site.vercel.app` (no trailing slash)
5. Review and deploy the staged changes. Railway runs `npm start` and checks
   `/health`.
6. In the API service's Settings → Networking, generate a public domain. The
   base API URL ends in `/api`.

The backend listens on Railway's injected `PORT`. Never commit real database
credentials or put them in frontend environment variables.

## 3. Deploy the web app to Vercel

1. Import the same GitHub repository into Vercel.
2. Set the project Root Directory to `lumina-frontend`.
3. Set the environment variable `EXPO_PUBLIC_API_URL` to the Railway API URL,
   including `/api`, for example `https://your-api.up.railway.app/api`.
4. Deploy. The Vercel configuration builds the Expo web export into `dist`.

Because Expo embeds `EXPO_PUBLIC_*` variables in the browser bundle, this value
must be a public HTTPS API URL, not a secret.

## Local development

Copy `lumina-backend/.env.example` to `lumina-backend/.env` and set the local
MySQL password. Copy `lumina-frontend/.env.example` to
`lumina-frontend/.env`. For a physical phone, set `EXPO_PUBLIC_API_URL` to the
development computer's LAN address instead of `localhost`.

Run the API from `lumina-backend` with `npm start`. Run the app from
`lumina-frontend` with `npm run web`; create a production web export with
`npm run build:web`.
