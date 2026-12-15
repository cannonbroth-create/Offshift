# OFFSHIFT v0.1
Independent, mobile-first worker companion. Working name; no trademark clearance or affiliation with Amazon or any employer.

## Run locally
Node.js 20 or later. From this folder: `npm start`, then open http://localhost:3000. No API key or external dependencies.

## Deploy on Render
Create a new GitHub repository, upload the contents of this folder (package.json and server.js must be at the repository root), then connect the repository to a Render web service. Use Node runtime, build command `npm install`, start command `npm start`, health check `/`. The render.yaml is also included as an optional Blueprint. HTTPS is needed for the offline service worker. Free hosting availability and limits depend on your Render account. On iPhone, open the deployed URL in Safari and choose Share > Add to Home Screen.

## Implemented
- Profile and configurable hourly pay, weekly overtime threshold and multiplier
- Shift record with unpaid breaks, overnight shifts, weekly dashboard and deletion
- Weekly gross estimate and comparison against actual gross pay
- Local route logs, incident notes and personal notes
- JSON export and local record deletion
- Installable web app manifest and offline fallback

## Limitations
All data stays in browser localStorage, unencrypted, without authentication, cloud sync or import. Clearing browser data removes it. Exported JSON is not encrypted. No customer data should be entered. Estimated pay uses a Monday–Sunday weekly threshold, constant rate and assigns overnight hours to shift start date; no daily overtime, double-time, bonuses, taxes or regional rules. It is not a payroll or legal determination. Social/community features, maps, AI assistant, jobs, authentication and shared data are not implemented. Do not treat this prototype as production-ready for sensitive data. Before public launch, add appropriate security, privacy controls, moderation and trademark review.
