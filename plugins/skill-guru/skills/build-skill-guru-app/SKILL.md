---
name: build-skill-guru-app
description: Build the Skill Guru app (profile-to-projects learning dashboard with a multi-course revision tutor) as a private Claude artifact. Use when the user asks to build, recreate or set up Skill Guru.
---

# Build the Skill Guru app

Skill Guru is a private, single-page Claude artifact. The user learns from real LinkedIn profiles of people in the role they want, turns each profile's experience into practice projects, tracks skills, reads daily, finds jobs and revises with a multi-course tutor. Build it as one `index.html` (plus optional question-bank `.js` files) and publish it as a private artifact.

If the file `app/skills-dashboard.html` from the https://github.com/loverobusta/skill-guru repo is available, start from it and add whatever below is missing. Otherwise build from this spec.

## Rules that never change

- Keep the artifact private. Only the user changes sharing.
- Store only professional information from profiles (roles, companies, tools, tasks, dates). No phone, email, address or photos.
- The user's own phone and email stay in browser localStorage only, never in the db.
- Before opening LinkedIn, ask the user to sign in themselves and ask permission for each action. Never ask for or type a password. Stop at a login wall or CAPTCHA.
- Never auto-submit a job application.
- Resume score is an honest keyword match estimate. Never promise a score such as 99%.
- Use Opus 5.5 at medium effort for in-page analysis: `sample(prompt,{model:'claude-opus-5-5',effort:'medium',cache:false})`.
- Escape all text before putting it in HTML. Open only `https://` links with `rel="noopener"`.
- Works with no db or no Claude (falls back to localStorage, shows a plain message).

## Capabilities to declare

`comments` (composer_only), `db`, `sample`, `user`, `downloads`. Call describe_capabilities, then declare_capabilities before publishing. Page APIs: `claude.use('db')` (`collection(c).doc(id).set/get/delete`, `collection(c).get()`, `.onSnapshot`), `claude.use('sample')`, `claude.use('comments')` (`openComposer`).

## Tabs, in this order

1. **My skills**: job, level, what they do, what they know, goal. Saved to `me/context`. Used when crafting projects.
2. **Find profiles**: form (domain or title, company type, experience, minimum followers, how many, reject thin profiles, reject off-domain history). Saves a doc in `searches` with status `pending`. Claude (a scheduled task or a comment-triggered run) searches LinkedIn in the signed-in browser, sorts people best-match first and writes them to `candidates` with rank and a one-line reason. The page lists candidates with checkboxes. Hide candidates already in Shortlisted profiles (match by LinkedIn slug, name or id) and hide ones just queued. Picking queues docs in `requests` (status `pending`). Show the live status of the latest search.
3. **Add profile**: label and LinkedIn link, or pasted text. Queues a `requests` doc or analyses pasted text in page.
4. **Shortlisted profiles**: list from `profiles` (db) plus local additions. Open one to see roles, tools, tasks and three kinds of projects (big, troubleshooting, small) each with a level, depth setting, star, tick, hide, add to bucket. "Deproject" builds the projects with `sample`. Remove or restore profiles.
5. **Project bucket**: starred and bucketed projects, with ticks.
6. **Skill Guru dashboard**: overlap between profiles' skills, grouped skill tree built by `sample`, next-skills list, counts.
7. **Daily reads**: queue from `reads` docs with order, done ticks, request more via `readreq`.
8. **Jobs**: role search form to `jobreq`, results in `jobs`, per-job status, resume keyword match, never auto-apply.
9. **Backup**: export and restore everything as JSON (`downloads`).
10. **Tutor tests**: the multi-course revision tutor below.

Background work (searches, requests, reads, jobs) is queued in the db. An hourly scheduled task (1 hour is the minimum) processes pending docs from `searches`, `requests`, `readreq` and `jobreq`. The page says "Queued, Claude checks about once an hour" and lets the user send an optional comment to run it now. Do not make the user type "go".

## Tutor tests tab (multi-course)

Header with a course dropdown, `+ Add course`, and `Delete this course` (two taps to confirm). Sub-tabs: Today's test, Stuck topics, Scoreboard, Syllabus, Courses. A day ruler shows each course day with its date and score.

- **Courses**: each course has its own days, start date, question bank, sessions, stuck topics and settings. Cards show tests taken, average, missing days, Open, "Write the missing days", Delete. Create form: name, what to be tested on, days (3 to 30), questions per day, style (interview, exam, mixed), Day 1 date, optional own day list. Claude plans the days (title, 4 to 6 subtopics, other places to learn) then writes each day's questions (two parallel workers) as JSON, saved to `tcourses/<id>` and `tqbank/<id>-<day>`.
- **Daily test**: on course day N, cover Day N-2 fully, 4 recall questions from N-1, and spaced review of older days weighted to misses and weak topics. 20 to 30 questions, 30 minute timer. The last two days are review and a final mock.
- **Questions**: multiple choice (1 point), flashcard (1), open answer (2). Open answers are graded by Claude with feedback or self-graded. A topic under 70% is weak.
- **Question tuples**: `['m',topic,level,q,correct,[wrong,wrong,wrong],why]`, `['f',topic,level,front,back]`, `['o',topic,level,q,answer]`; level is b, i or a.
- **Extras**: level buttons (Mixed, Beginner, Intermediate, Advanced), restart or reset a test, topic drills, Claude-written new questions per topic, stuck topics with a "learn it from a different source" explanation, a learning plan from the scores, resume an interrupted test from a saved draft.
- **Storage**: `tsessions` and `tstuck` (records carry `course`; missing means the first course), `tmeta/settings` and `tmeta/c-<id>`, `tmeta/current`, `tcourses`, `tqbank`. Mirror to localStorage.
- A built-in starter course is optional. If the user wants one, ask which subject and write its bank.

## Design

Dark, calm, readable. Teal accent, rounded cards, one sticky tab bar that scrolls sideways on phones, 16px body text, visible focus rings, buttons at least 40px tall, no horizontal scroll at 360px width. Header is "Skill Guru" with the tagline "Learn from the people in the roles you want. Real experience in, practice projects and a skill checklist out."

## Publish and check

1. Run describe_capabilities and declare the capabilities above, then publish privately.
2. Test with Playwright and a stubbed `window.claude` (db, comments, downloads, sample): every tab opens, find-profiles hides added people, a course can be created, switched and deleted, scores stay per course, no console errors.
3. Create the hourly scheduled task for pending requests.
4. Tell the user the private link and what was set up.
