# ScanIN

An attendance system where registered people check in by scanning a QR code that changes every 60 seconds.

> **Status:** early development. The concept is being built and tested locally before any deployment.

## How it works (planned)

1. A person registers with their email.
2. An admin creates a session and opens the display page, which shows a QR code and a 60-second countdown.
3. The person scans the code, logs in, and is recorded in the database with a timestamp.
4. Each person can check in once per session.

It's a web page link, so there's nothing to install and no app store involved.

## Tech stack

- **Backend:** Python, Flask
- **Database:** PostgreSQL
- **Packaging:** Docker and Docker Compose
- **Dev environment:** WSL2 (Ubuntu), VS Code, GitHub
- **Deployment (later):** a small cloud server

## Run it

Not runnable yet. Instructions will go here once the Docker skeleton is done.

## Roadmap

- [ ] Docker skeleton with a `/health` endpoint
- [ ] Database, registration and login
- [ ] Sessions and check-in
- [ ] Rotating QR token with tests
- [ ] Cloud deployment with HTTPS
- [ ] Later: personal QR codes, CSV export, installable web app

## More

- [Design decisions](docs/decisions.md)
- [Problems and fixes](docs/problems.md)
