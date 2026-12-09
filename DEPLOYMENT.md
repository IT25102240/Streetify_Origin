# Streetify portfolio demo deployment

This guide deploys the current React/Vite frontend, Spring Boot API, and
Microsoft SQL Server database as a public portfolio demo:

- Frontend: Cloudflare Pages (`*.pages.dev`)
- API: Render free Web Service (`*.onrender.com`)
- Database: Azure SQL Database free tier

These free services have usage limits, may pause or sleep, and do not provide a
production uptime guarantee. Do not use this deployment for real rides,
payments, identity documents, or personal data.

## 1. Before creating cloud resources

- Use the prepared GitHub branch and synthetic demo data only.
- Confirm the repository has no production credentials or real user data.
- The frontend reads `VITE_API_BASE_URL` when it is built. Keep the local default
  for development; set the deployed API URL in Cloudflare Pages.
- The checked-in backend `application.properties` still contains development
  database credentials and a fixed JWT signing key. Render environment
  variables can override these at runtime, but that does **not** remove them
  from the repository or its history. Replace them with required environment
  placeholders and rotate any values that were real or exposed before making
  the repository or demo public. Do not put replacement secrets in this file,
  this guide, or GitHub.
- The frontend contains demo-account fallback behavior and the repository
  documents demo credentials. Only use accounts and data that are safe to make
  public; do not connect this demo to real customer or payment data.

## 2. Create and prepare Azure SQL Database

1. Sign in to Azure and open the Azure SQL Hub. Create a **new** Azure SQL
   Database and choose **Start free**.
2. Confirm that the subscription is eligible. Azure Students Starter
   subscriptions are not supported by this offer. Microsoft's current free tier
   documents up to 10 databases per subscription, each with a monthly allowance
   of 100,000 vCore-seconds, 32 GB of data, and 32 GB of backup storage. Select
   the option to pause at the free limit; do not allow paid overages. The offer
   has no SLA and can pause when its free allowance is used.
3. Save the logical server name, database name, SQL login, and password in a
   password manager. Never send these values in chat or commit them to GitHub.
4. Configure the Azure SQL firewall for the application. Prefer allowing the
   outbound IP ranges shown for the Render service, if available for the
   selected plan/region. Avoid enabling broad access for all Azure services
   unless you understand and accept that exposure. Add your own current IP
   separately if you need to run schema scripts from your computer.
5. Connect directly to the new database using SSMS or another SQL Server tool.
   The existing `database/01_schema_ddl.sql` begins by creating a database and
   switching databases with `USE`; Azure SQL Database requires you to create
   the database in Azure and connect to it directly. Run only the schema body
   after that preamble, and only against a fresh database: the script drops
   existing tables. Then run `database/02_seed_data.sql`.
6. Confirm the expected tables and synthetic seed records are present before
   deploying the API. Review the SQL scripts before execution; do not run the
   schema script against a database containing data you need.

## 3. Deploy the Spring Boot API to Render

1. In Render, create a **Web Service** from the Streetify GitHub repository.
2. Select the Docker runtime, set **Root Directory** to `streetify-backend`,
   and use `Dockerfile` as the Dockerfile path. Choose the **Free** instance
   for a portfolio demo and a region reasonably close to the Azure database.
3. Add the following environment variables in the Render service settings.
   Use your own Azure values; values in angle brackets are placeholders:

   | Variable | Value |
   | --- | --- |
   | `SPRING_DATASOURCE_URL` | `jdbc:sqlserver://<server>.database.windows.net:1433;databaseName=<database>;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30` |
   | `SPRING_DATASOURCE_USERNAME` | Your Azure SQL login |
   | `SPRING_DATASOURCE_PASSWORD` | Your Azure SQL password |
   | `STREETIFY_JWT_SECRET` | A new, unique 32-byte random key, generated locally |
   | `STREETIFY_CORS_ALLOWEDORIGINS` | `https://<your-pages-project>.pages.dev` |
   | `SPRING_JPA_HIBERNATE_DDL_AUTO` | `validate` |

   Generate a JWT key locally in PowerShell; do not paste it into chat or
   source control:

   ```powershell
   $bytes = New-Object byte[] 32
   $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
   $rng.GetBytes($bytes)
   [Convert]::ToBase64String($bytes)
   ```

   Store that output directly in Render's `STREETIFY_JWT_SECRET` setting. Set
   `SPRING_JPA_HIBERNATE_DDL_AUTO=validate` only after the schema is installed;
   this prevents Hibernate from silently altering the deployed schema.
4. The Dockerfile builds with Java 17 and binds Spring Boot to Render's `PORT`.
   Deploy and inspect the Render logs. Check `https://<service>.onrender.com/api-docs`
   for the OpenAPI JSON before moving to the frontend.
5. Free Render services have 512 MB RAM, sleep after 15 minutes without traffic,
   can take about a minute to wake, and have an ephemeral filesystem. Uploaded
   driver documents are stored on that filesystem and may disappear after a
   restart, sleep, or deploy. Do not use uploads for durable demo data; add
   object storage in a separate change if document uploads must persist.

## 4. Deploy the Vite frontend to Cloudflare Pages

1. In Cloudflare, create a Pages project and connect the Streetify GitHub
   repository. Choose the production branch prepared for this deployment.
2. Set these build options:

   - Root directory: `streetify-frontend`
   - Build command: `npm run build`
   - Build output directory: `dist`

3. Add this Pages **production** environment variable, replacing the host with
   the Render service URL:

   ```text
   VITE_API_BASE_URL=https://<service>.onrender.com/api
   ```

   Keep `/api` at the end and do not add a trailing slash. Vite embeds this
   value at build time, so trigger a new Pages deployment after adding or
   changing it. The setting is a public API URL, not a secret.
4. Wait for the deployment and note the public Pages URL. Use that exact origin
   (without a trailing slash) as the value of
   `STREETIFY_CORS_ALLOWEDORIGINS` in Render, then redeploy the API if needed.
   The frontend currently has no separate WebSocket URL setting; do not add a
   `ws://` connection to the HTTPS site. Any future browser WebSocket
   connection must use `wss://`.

## 5. Verify the shareable demo

1. Open the Pages URL in a private/incognito browser window.
2. In browser developer tools, confirm frontend requests go to
   `https://<service>.onrender.com/api/...`, not `localhost` or plain HTTP.
   Confirm there are no CORS errors.
3. Test sign-in using only the synthetic seeded demo accounts, then try the
   core passenger, driver, and admin screens. Test document uploads only if
   you accept that uploaded files are temporary.
4. Check `https://<service>.onrender.com/api-docs` and Render logs if API calls
   fail. If the first request after a quiet period is slow, wait for the free
   service to wake and retry.
5. Confirm the Azure database is still within its free allowance and is set to
   pause rather than incur overage charges. Do not promise production uptime.
6. Share the Cloudflare Pages URL as the demo link. It is already public and
   HTTPS-enabled; a custom domain is optional and usually costs money.

## Free-tier notes checked on 8 December 2026

- [Azure SQL Database free tier](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier?view=azuresql)
- [Render free services and limitations](https://render.com/docs/free)
- [Render pricing](https://render.com/pricing)
- [Cloudflare Pages Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/)
