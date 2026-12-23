
# Learning notes: Web and APIs

## In one sentence

A server processes requests and sends responses, while an API allows different applications to communicate using endpoints and HTTP methods.

## 3 things I learned

1. A server receives requests from clients, processes them and sends back responses.
2. An API allows two applications to communicate, and an endpoint is a specific URL used to access particular information or perform an action.
3. GET is used to retrieve information from a server, while POST is used to send information to a server, such as creating a new user account.

## Where it shows up in MatchDay

When I open my team's fixtures page, MatchDay can use a GET request to retrieve upcoming matches from the backend. The backend can communicate with the football-data.org API to get the football data and return it to the frontend. POST can be used when a new user registers an account.

## Still confused about

- How does the frontend send a request to the backend using JavaScript?
- What exactly happens when the backend receives an API request?
