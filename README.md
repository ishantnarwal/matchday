A full-stack football fixtures, results, and league table web application built from scratch. Users can browse live match data, create an account, and save their favorite team to highlight their upcoming and past matches.

A full-stack football fixtures, results, and league table web application built from scratch. Users can browse live match data, create an account, and save their favorite team to highlight their upcoming and past matches.

**Matchday brings football fixtures, results, league standings, and personalized team tracking together in one place.**

Features

Fixtures: View upcoming matches complete with dates, kickoff times, and participating teams.

Results: Check recent finished matches along with final scores.

League Table: Track team standings ordered by points for a selected league.

User Authentication: Secure sign-up, log-in, and log-out functionality using email and password (with hashed password storage).

Favorite Team ("My Team"): Logged-in users can select and save their favorite team to their profile to automatically highlight their matches across the site.

Responsive Design: Accessible and usable across both desktop and mobile devices.

Tech Stack

Frontend: [React / HTML & CSS / JavaScript]

Backend: [Node.js & Express / Python & Flask / Java & Spring Boot]

Database: [PostgreSQL / MySQL / SQLite / MongoDB]

External API: [Football Data API Provider]

Deployment: [Vercel / Render / Railway / AWS]

Architecture & Key Engineering Practices

API Caching & Rate Limiting: The backend server fetches data from the external football API and caches responses for a few minutes to respect API call limits and improve load times.

Environment Security: API keys, database credentials, and secrets are managed via environment variables (.env) and excluded from version control.

Authentication Security: User passwords are never stored in plain text; they are securely hashed prior to database insertion.

Git Workflow: Developed using feature branches, clean commits, and pull requests.



## How to run the backend

You need Java 17 or newer.

1. Open a terminal in the `backend/` folder.
2. Start the backend using:

   `mvnw.cmd spring-boot:run`

3. Open http://localhost:8080/health in your browser. You should see `ok`.

