# Dogwalking

A mobile app for dog owners: plan walks together, find people and groups in your city, and keep a diary of your dog's walks and health. One codebase for iPhone and Android, in Russian and English.

This repository presents the product. The source code is private.

| Walks | Dog profile | Achievements |
| --- | --- | --- |
| ![Walks for the week](screenshots/walks.png) | ![Dog profile and health reminders](screenshots/dog-profile.png) | ![Achievements](screenshots/achievements.png) |

## What it does

- **Walks:** a weekly schedule, repeating walks, joining with one tap, reminders.
- **People and groups:** search by city, district or personal ID.
- **Dog diary:** walk history, health calendar, skills, achievements and photos.
- **Privacy:** each profile section can be hidden, and new profiles are visible to friends only.

## Product decisions

- **Health records stay on the phone.** The server receives only what a person chooses to share.
- **No coordinates.** Walks show a city, a district and a place name. Location data is removed from photos.
- **Updates must not lose data.** Each change of the data format has a migration and a test that opens data from an earlier version.
- **Works offline.** Loaded data stays available, and changes are sent when the connection returns.

## Technology

| Part | Stack |
| --- | --- |
| App | TypeScript, React Native, Expo |
| Server | Node.js, Fastify, PostgreSQL |
| Checks | Automated tests for data, schedule, sign-in and privacy rules |

## Status

Version 1.3.0, December 2026. In development and not yet released in the app stores. The server runs locally, and phone sign-in uses a simulated call until a provider is connected. People shown in the screenshots are sample data.

## My role

I own the product: idea, requirements, priorities and acceptance.
