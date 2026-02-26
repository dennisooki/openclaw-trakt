# Trakt API (Read-only) Quick Reference

Base URL: `https://api.trakt.tv`

Headers (required for all requests):
- `Content-Type: application/json`
- `trakt-api-version: 2`
- `trakt-api-key: <TRAKT_CLIENT_ID>`

## Read-only endpoints used by this skill

- Current watching:
  - `GET /users/{username}/watching`
- Recent episode history:
  - `GET /users/{username}/history/episodes?limit=10`
- Watched shows list:
  - `GET /users/{username}/watched/shows`
- User profile:
  - `GET /users/{username}`
- User stats:
  - `GET /users/{username}/stats`

## Auth

Read-only endpoints above require **only** a Trakt **Client ID** (API key). OAuth is required for write operations (not implemented in this skill).

## Notes

- `username` can be the Trakt username or user slug.
- Public profiles are required for access to user data without OAuth.
