# Football data notes

Service I picked: football-data.org

My league: Premier League

## What one match card needs

| What the card shows | Field name in the real response | Example value |
| --- | --- | --- |
| Match ID | `id` | `560752` |
| Home team | `homeTeam.name` | Ipswich Town FC |
| Away team | `awayTeam.name` | Hull City AFC |
| Home team logo | `homeTeam.crest` | `https://crests.football-data.org/349.png` |
| Away team logo | `awayTeam.crest` | `https://crests.football-data.org/322.png` |
| Kickoff time | `utcDate` | `2027-01-23T15:00:00Z` |
| Match status | `status` | TIMED |
| Home score | `score.fullTime.home` | null |
| Away score | `score.fullTime.away` | null |

## What the app remembers about each user

- User ID
- Name
- Email
- Securely hashed password
- Favourite team

## Notes

- API service: football-data.org (v4).
- Selected league: Premier League.
- Free plan supports the Premier League.
- Upcoming fixtures can have null scores.
- Match kickoff time is provided in UTC.
- Match status can be TIMED for scheduled fixtures.
- API key is stored in .env and must never be committed to Git.
- Free plan has a limit of 10 requests per minute.
- Scores may be delayed by a few minutes.





## What a completed match card needs

| What the card shows | Field name in the real response | Example value |
| :------------------ | :------------------------------ | :------------ |
| Match ID | `id` | `560695` |
| Home team | `homeTeam.name` | Brentford FC |
| Away team | `awayTeam.name` | Newcastle United FC |
| Home team logo | `homeTeam.crest` | `https://crests.football-data.org/402.png` |
| Away team logo | `awayTeam.crest` | `https://crests.football-data.org/67.png` |
| Kickoff time | `utcDate` | `2026-12-19T12:30:00Z` |
| Home score | `score.fullTime.home` | `1` |
| Away score | `score.fullTime.away` | `4` |
| Match status | `status` | FINISHED |
| Match winner | `score.winner` | AWAY_TEAM |

### Additional notes

- Completed matches have actual final scores instead of `null`.
- The `status` field is `FINISHED` for completed matches.
- The `score.winner` field identifies the winning team or `DRAW`.
- The API response returned 9 completed Premier League matches for 19–20 December 2026.