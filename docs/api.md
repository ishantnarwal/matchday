
# My server's endpoints

| What the screen wants | Endpoint name | What it gets back |
| --- | --- | --- |
| Show upcoming football matches (Fixtures) | GET /api/fixtures | List of upcoming matches with date, time, home team, away team and match status. |
| Show completed football matches (Results) | GET /api/results | List of completed matches with home team, away team, final score and match date. |
| Show the Premier League standings (Table) | GET /api/standings | League table containing team name, position, played matches, wins, draws, losses, points and goal difference. |
| Create a new user account (Sign up) | POST /api/auth/signup | Confirmation that the account was created successfully, along with user details. |
| Access an existing user account (Log in) | POST /api/auth/login | Login confirmation and user details, along with an authentication token. |
| Save the user's favourite team (Save my team) | PUT /api/users/me/team | Confirmation that the favourite team was saved, along with the updated team details. |
