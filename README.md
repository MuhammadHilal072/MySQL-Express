# MySQL Express

A practice web app that connects Express to a MySQL database and lets you view users and edit their usernames through server-rendered EJS pages.

## Overview

This project was built while learning how to use a relational database from Node.js. It connects to a local MySQL database (`delta_app`) with the `mysql2` driver, reads user records with SQL queries, and renders them with EJS. Fake user data for practice was generated with Faker. The database password is kept out of the code and loaded from a `.env` file with `dotenv`.

## Features

- Home page (`GET /`) showing the total number of users in the database (`SELECT COUNT(*)`)
- User list page (`GET /user`) showing every user's id, username, and email in a table
- Edit page (`GET /user/:id/edit`) and update route (`PATCH /user/:id`, sent from the form via `method-override`) that changes a username after checking the user's current password
- MySQL connection with `mysql2`; password supplied through the `DB_PASSWORD` environment variable (`dotenv`)
- A `getRandomUser()` helper using `@faker-js/faker` to generate fake users (uuid, username, email, password) — see Notes & Limitations for how seeding currently works
- Server-side rendering with EJS (`views/home.ejs`, `views/showuser.ejs`, `views/edit.ejs`)
- Database schema provided in `schema.sql`

## Tech Stack

| Technology | Used for |
| --- | --- |
| Node.js | Runtime |
| Express | Web server and routing |
| MySQL | Relational database (`delta_app`) |
| mysql2 | MySQL driver for Node.js |
| EJS | Server-side templates |
| method-override | PATCH request from an HTML form |
| dotenv | Loading `DB_PASSWORD` from `.env` |
| @faker-js/faker | Generating fake user data for practice |

## Project Structure

```text
MySQL-Express/
├── index.js        # Express app, MySQL connection, and routes (port 8080)
├── schema.sql      # CREATE TABLE statement for the user table
├── views/
│   ├── home.ejs      # Home page with total user count
│   ├── showuser.ejs  # Table of all users
│   └── edit.ejs      # Edit-username form
├── .env.example    # Template for the required environment variable
├── package.json
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [MySQL](https://dev.mysql.com/downloads/mysql/) installed and running locally

The app connects to MySQL on `localhost` as user `root`, to a database named `delta_app`. These values are written in `index.js` — change them there if your MySQL setup is different. Only the password comes from the environment.

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

   (Install with dev dependencies included — `@faker-js/faker` is listed under `devDependencies` but is loaded by `index.js` at startup.)

2. Create the database and table in MySQL:

   ```sql
   CREATE DATABASE delta_app;
   USE delta_app;
   ```

   Then run the SQL in `schema.sql` (it creates the `user` table with `id`, `username`, `email`, and `password` columns).

3. Create a `.env` file in the project folder with your MySQL password (see `.env.example`):

   ```env
   DB_PASSWORD=your-mysql-password
   ```

   Never commit your real `.env` file — it is already listed in `.gitignore`.

4. Add some users. The app itself has no sign-up/create route, so insert rows manually in MySQL, for example:

   ```sql
   INSERT INTO user (id, username, email, password)
   VALUES ('user-1', 'hilal', 'hilal@example.com', 'example-password');
   ```

   (The commented-out code in `index.js` shows how 100 fake users were generated with Faker and inserted in bulk during practice.)

5. Start the server:

   ```bash
   npm start
   ```

   This runs `node index.js`. The server listens on port **8080**.

6. Open <http://localhost:8080> for the home page, and <http://localhost:8080/user> to see the user list and edit usernames.

## Environment Variables

| Variable | Description |
| --- | --- |
| `DB_PASSWORD` | Password for the MySQL `root` user (placeholder shown in `.env.example`) |

## Notes & Limitations

- This is a **practice/learning project**, not a production application. Do not use it as-is for real users.
- A **local MySQL server is required**, with the `delta_app` database and `user` table created from `schema.sql` before starting the app.
- There are currently **no create or delete routes** in the running app: users are added directly in MySQL (or with the commented-out Faker bulk-insert code in `index.js`), and the web UI only lists users and edits usernames. The Faker seeding code in `index.js` is commented out, so it does not run on startup.
- Passwords are stored and compared as **plain text**, and some queries build SQL with string interpolation instead of parameterized placeholders. Both are unsafe for real applications and are left as-is here to reflect the learning stage of the project.
- Host, MySQL user, database name, and port (8080) are hardcoded in `index.js`; only the password is configurable via `.env`.
- The `uuid` package is listed in `package.json` but is not imported by the current code (Faker's `faker.string.uuid()` is used instead).

## Future Improvements

- Use parameterized queries (`?` placeholders) everywhere to prevent SQL injection
- Hash passwords (e.g. with bcrypt) instead of storing and comparing plain text
- Add create-user and delete-user routes to complete the CRUD cycle in the UI
- Move the Faker seeding code into a separate `seed.js` script
- Move host, user, database, and port into environment variables alongside `DB_PASSWORD`
- Add input validation and proper error pages, plus basic tests

## Author

**Muhammad Hilal**

- GitHub: [github.com/MuhammadHilal072](https://github.com/MuhammadHilal072)
- LinkedIn: [linkedin.com/in/muhammad-hilal-376197359](https://www.linkedin.com/in/muhammad-hilal-376197359/)
