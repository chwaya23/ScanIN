# Design decisions

## Prove the concept locally first
Everything runs on my laptop in WSL with Docker before any deployment. Deployment doesn't change whether the idea works, so it waits.

## Cloud server instead of a local VM
I first planned a Rocky Linux virtual machine as the server. I dropped it because a VM only lives on my laptop, so phones outside my network can't reach it and it stops when the laptop does. A small cloud server fixes both, and the containerized app deploys with the same few commands.

## Web page, not a store app
A web page needs no developer account, store review or install, and it works on Android and iPhone. A store app or installable web app can be added later because the backend is a plain API.

## Rotating QR token
The QR code holds a token derived from a secret and the current 60-second window (HMAC). The server stores nothing and just recomputes the expected token. It accepts the current and previous window so slow scans still work. A photo of an old code stops working within about two minutes.

## Identity separate from how someone checks in
Users, credentials and attendance are separate tables. QR is the first way to check in, and other methods later become new credential rows without a redesign. Biometrics are out of scope for the first version.

## Project lives in the Linux filesystem
The repo is in `~/projects`, not under `/mnt/c`. Access across the Windows boundary is slower and causes permission and Docker bind-mount problems.
