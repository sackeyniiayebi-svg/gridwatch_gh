# GridWatch GH — PostgreSQL + pgAdmin + Render

This project is a full-stack prototype for a Community Power Outage Log & Backup Planner.

## Technologies
- HTML, CSS and browser JavaScript
- Node.js and Express
- PostgreSQL database
- pgAdmin 4 for database administration
- Render for deployment
- `pg` Node.js driver
- PostgreSQL-backed Express sessions

## Part A — Install the software
1. Install Node.js LTS from https://nodejs.org/
2. Install PostgreSQL and pgAdmin 4 from https://www.postgresql.org/download/ (the Windows installer includes an option to install pgAdmin).
3. During PostgreSQL installation, remember the password you create for the `postgres` database user.
4. Open pgAdmin and connect to your local PostgreSQL server.

## Part B — Create the local database in pgAdmin
1. In pgAdmin, expand Servers, then your PostgreSQL server.
2. Right-click Databases → Create → Database.
3. Enter `gridwatch_gh` as the database name and save.
4. Select the `gridwatch_gh` database.
5. Open Tools → Query Tool.
6. Open `schema.sql` in VS Code, copy all its SQL, paste it into Query Tool and click Execute (▶).
7. Refresh Schemas → public → Tables. You should see users, outages, confirmations, tips and advisories.

The application also runs the schema automatically on startup, so executing `schema.sql` in pgAdmin is useful for learning and checking the database structure but is not strictly required.

## Part C — Run the website locally
1. Extract this ZIP.
2. Open the `gridwatch-gh-postgresql` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run `npm install`.
5. Copy `.env.example` to a file named `.env`.
6. Edit `DATABASE_URL` to use your local PostgreSQL password. Example:
   `postgresql://postgres:YOUR_PASSWORD@localhost:5432/gridwatch_gh`
7. Change `SESSION_SECRET` to a long random secret.
8. Set a strong `ADMIN_PASSWORD`.
9. Run `npm run dev`.
10. Open http://localhost:3000.

Do not put angle brackets around the password. If your password contains URL-special characters such as @, :, /, # or %, URL-encode them in DATABASE_URL.

## Part D — Test the system
- Register a normal user account.
- Log in and edit the profile.
- Submit an outage report.
- Log in using ADMIN_EMAIL and ADMIN_PASSWORD from `.env`.
- Approve or reject the submitted report.
- Check the public outage feed.
- Confirm or flag a report using a normal user account.
- Publish, edit and delete an advisory as admin.
- Refresh pgAdmin tables to see the stored data.

## Part E — Deploy on Render
Create the PostgreSQL database and web service separately so the connection can be configured clearly.

1. Create a GitHub account if you do not already have one.
2. Create a new GitHub repository named `gridwatch-gh`.
3. Upload the contents of this project folder to the repository. Do not upload `.env`, passwords, or database files.
4. Sign in to https://render.com/ and connect your GitHub account.
5. In Render, create a PostgreSQL database. Name it `gridwatch-gh-db`.
6. After it is created, copy its **Internal Database URL** from the database's Connect details. Use the internal URL for a web service on Render. Put the web service and database in the same Render region.
7. In Render, choose New → Web Service and select your GitHub repository.
8. Set Runtime to Node.
9. Set Build Command to `npm install`.
10. Set Start Command to `npm start`.
11. Add these environment variables in the web service:
    - `NODE_ENV` = `production`
    - `DATABASE_URL` = the Render PostgreSQL Internal Database URL
    - `SESSION_SECRET` = a long, unique random secret
    - `ADMIN_EMAIL` = your chosen administrator email
    - `ADMIN_PASSWORD` = a strong unique administrator password
12. Deploy the service.
13. Open the Render-provided website URL and test registration and reporting.


## Connecting pgAdmin to the Render database
1. In Render, open your PostgreSQL database's Connect details.
2. For pgAdmin running on your computer, use the **External Database URL** details, not the Internal URL.
3. In pgAdmin, right-click Servers → Register → Server.
4. General tab: enter a name such as `GridWatch Render DB`.
5. Connection tab: enter the Render external hostname, port, database name, username and password.
6. Enable SSL in the connection settings as required by the current Render database instructions (typically SSL mode `require`).
7. Save and connect.

Never share the external connection string or database password. Keep credentials private.

## Included functionality
- Registration, login, logout and profile editing
- Neighbourhood and preferred backup preference
- Outage reports with power status, voltage, estimated duration, notes and timestamps
- Admin approval/rejection before reports appear publicly
- Filter reports by area, status and recency
- Confirm or flag community reports
- Backup power, energy-saving and safety tips
- Official advisories
- Admin metrics and advisory create/edit/delete
- PostgreSQL-backed session storage

## Important prototype limitations
- This is a community reporting prototype; it does not automatically detect ECG or NEDCo outages and is not an official utility feed.
- The area list is a starter list. Update `areas` in `server.js` and `areaOptions` in `public/app.js` to add more neighbourhoods.
- Tips are starter content seeded by the server; user-submitted tips are not implemented.
- Before a real public launch, add CSRF protection, email verification, password reset, audit logging, stronger validation, backup/restore procedures, monitoring and a production security review.
- Render free services and database availability, retention and pricing can change. Check the current plan details in Render before deploying.
- Never commit `.env` or share database credentials.


### Alternative: pgAdmin hosted by Render
Render's PostgreSQL dashboard may also offer an Apps section with a pgAdmin deployment option. If available, you can deploy it there and use its generated login details. Review any service charges shown before deploying. This hosted pgAdmin option is separate from the local pgAdmin 4 desktop app.
