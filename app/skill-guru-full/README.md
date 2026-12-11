# Skill Guru, full app

The complete single-page build of Skill Guru as published as a private Claude artifact. Files: `index.html`, `bank.js`, `bank2.js` (keep them in one folder).

Tabs: Guruji (daily tests, stuck topics, scoreboard, syllabus, topics-to-learn checklist, courses), My skills, Find profiles, Add profile, Shortlisted profiles, Project bucket, Skill Guru dashboard (with market read and trend prediction), Growth (readiness, radar, level tests, study log, weekly plan, honest review), Daily reads, Jobs, Backup.

It expects the Claude artifact runtime (`claude.use('db' | 'sample' | 'comments' | 'downloads')`). Outside it, data falls back to browser storage and the Claude features are off.

Privacy: this build syncs your own phone, email and resumes to the private artifact database so your devices match. Keep the artifact private. Do not publish it with real data in it.
