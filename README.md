# Dagger URL Shortener

## What it does
Shorten URLs, track clicks, and view basic analytics (referrer, timestamp, geolocation).

## Tech stack
- **Framework:** SvelteKit (TypeScript)
- **Database:** SQLite
- **Pipeline:** Dagger (TypeScript — no YAML, no vendor lock-in)

## Key features
- Create short links with custom slugs
- Redirect with 301/302 status codes
- Click analytics dashboard
- Docker container included

## Run locally
```bash
dagger call run
```

## Pipeline details
- Starts SQLite container
- Runs migrations automatically
- Executes integration tests
- Builds production container image

## Why Dagger?
The entire CI/CD pipeline is written in testable TypeScript. It runs on GitHub Actions, GitLab CI, or your own infrastructure — no lock-in.
