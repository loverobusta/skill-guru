# Skill Guru

Skill Guru helps you learn from the people already working in the role you want. You give it the work experience of people in your target role. It lists what they do and which tools they use, and turns that into practice projects, a skill checklist, daily reading and a job shortlist.

This repository is a Claude plugin marketplace with two plugins:

| | **skill-guru** (full) | **skill-guru-lite** |
|---|---|---|
| Where to get it | This GitHub repository | This GitHub repository and the Anthropic directory (when approved) |
| Source of profiles | You paste text, or Claude reads LinkedIn pages in a browser where you are signed in | You paste text only |
| Opens websites or browses | Yes, only after you allow it | Never |
| Find profiles by domain, company type, experience | Yes | No |
| Deproject into big, troubleshooting and small projects | Yes | Yes |
| Skill ranking across profiles | Yes | Yes |
| Dashboard (`app/skills-dashboard.html`): stars, project bucket, skill checklist, charts, daily reads, jobs, backup | Yes | No |
| Job shortlist and resume help | Yes (no auto-apply) | No |
| Permissions needed | Browser access, signed-in LinkedIn, optional Claude artifact | None |

Choose **skill-guru-lite** if you only want to paste text and get projects. Choose **skill-guru** if you want the full workflow.

## Install

### Option A: from GitHub (Claude Code)

1. Open Claude Code.
2. Add this repository as a marketplace:
   ```
   /plugin marketplace add loverobusta/skill-guru
   ```
3. Install the plugin you want:
   ```
   /plugin install skill-guru@skill-guru
   ```
   or the paste-only version:
   ```
   /plugin install skill-guru-lite@skill-guru
   ```
4. Restart or reload plugins if Claude Code asks, then say: "Use Skill Guru to find profiles for DevOps engineers".

### Option B: from the Claude plugin marketplace (directory)

Skill Guru Lite is submitted to Anthropic's plugin directory. Once it is approved:

1. In Claude, open **Plugins** and browse or search for **Skill Guru Lite**.
2. Select it and choose **Install**.
3. Start a chat and paste someone's experience text.

The full Skill Guru plugin is not in the directory, because the directory does not list plugins whose main purpose is collecting a platform's content. Install it from GitHub (Option A).

### Option C: the dashboard (full version only)

The dashboard is a single file, `app/skills-dashboard.html`. To use it, ask Claude: "Publish app/skills-dashboard.html from loverobusta/skill-guru as a private Claude artifact." It stays private to you until you change its sharing.

## Permissions

**Skill Guru Lite** needs none. It reads only the text you paste into the chat.

**Skill Guru** asks first, every session, before it does anything. It will:

1. Ask you to sign in to your own LinkedIn in the browser. It never types or asks for your password.
2. List what it will do and ask you to allow each item:
   - open LinkedIn and search for people (read only)
   - open each profile you choose and read its experience page
   - save professional details only (roles, tasks, tools), never contact details
3. Check that you are signed in before it starts. If you decline the browser, you can paste text instead.
4. Never message people, send connection requests, like, follow or submit forms. It never submits a job application and never types your phone, email or password for you.

The dashboard uses these Claude artifact capabilities: Claude in the page (for analysis and resumes), storage (your profiles, stars, bucket, reads and jobs), downloads (backup file) and the comment box (an optional way to run a queued request right away). Your phone and email for resumes stay in your browser.

Respect LinkedIn's terms and your local rules. Read profiles at a human pace.

## What you get: every function

### In both plugins (the skill)

- **Experience to tasks and tools.** For each role it lists the tasks, in the person's own words, and the tools.
- **Skills with depth.** Each skill is tagged hands-on, working, mentioned or inferred, with an evidence line. It does not invent tools that are not in the text.
- **Projects fitted to your level.** It asks your job, what you know, your goal and level. Beginners get projects ordered beginner to advanced. Advanced users get production-grade ones (scale, security, cost, reliability).
- **Three kinds of projects.** A) One big end-to-end project with phases, a deliverable and hours. B) A troubleshooting project: a realistic incident, how to break it, what to check with which tool, the fix and prevention, a postmortem and runbook. C) Four to seven small projects of 2 to 6 hours.
- **Honest match check.** It says plainly when a profile is a poor match for your target role.
- **Merged plan.** After several profiles it ranks the most requested skills, compares them with your level and proposes one plan.

### Only in Skill Guru (full)

- **Find profiles.** Give a domain or job title, company type (MNC, large tech, well-set startups), experience range, minimum followers (when shown) and how many profiles. It searches, applies reject rules (profiles with only job titles and no task descriptions, and profiles whose older roles do not match the role), and shows a ranked list. A live progress panel shows what it is doing.
- **Star profiles.** Star the ones you like and filter the list by star.
- **Add profile.** Paste experience text, or give a link for Claude to read.
- **Shortlisted profiles.** Open a profile, see roles, tasks and skills, delete it, or deproject it into projects with one click.
- **Project bucket.** Add any project to a bucket, filter by type (small, big, troubleshooting), sort, reorder, tick done, set a start date and a reminder. A banner tells you when a project is due. Projects that repeat another profile's project are tagged "same kind of project, less worth doing".
- **Skill Guru dashboard.** Charts of the most requested skills (heat map, donut and rings), your score for each skill and a "go deeper" explanation. A skill checklist tree groups main skills (AWS, Kubernetes and so on) with specific sub-skills (for example "S3 bucket versioning and lifecycle rules"). A main skill is ticked when all its sub-skills are ticked. You can delete skills you do not want.
- **Daily reads.** A schedule of links to architecture write-ups, workflows and official guides from big companies, ordered by your biggest skill gaps. You choose 3, 5, 8 or 10 links a day and whether to skip weekends. Tick each one off. You can ask Claude for more links.
- **Jobs.** Save a job profile (name, phone, email, location, roles, work mode). Claude searches job listings, scores each against your skills and lists the best match first with matched and missing skills. Set a status for each job (shortlisted, applied, not for me). **Craft resume** writes a resume for that role from your real facts only and gives an honest keyword-match estimate with missing keywords. It cannot promise a perfect score. You apply yourself. Skill Guru never submits an application.
- **Backup.** Download your data, upload it to restore, or copy and paste it through the clipboard.
- **Queued requests.** Press a button and the request is saved. Claude picks it up on its next check, or at once if you send any comment in the box on the right.

## Privacy

Only professional information is kept. Nothing is sent anywhere by the plugins themselves. See [PRIVACY.md](PRIVACY.md).

## License

MIT

## Build the whole app from a prompt

Paste the contents of [PROMPT.md](PROMPT.md) into a Claude chat that can publish artifacts, and Claude builds Skill Guru for you as a private page. Installing the `skill-guru` plugin also adds the same instructions as the `build-skill-guru-app` skill, so you can just say "build the Skill Guru app". The ready-made page is in [app/skills-dashboard.html](app/skills-dashboard.html) if you want to start from it.

## Full app build

`app/skill-guru-full/` holds the complete current app (Guruji tests and topics, market read, Growth tab, cross-device sync). See its README. Unlike the plugin's `app/skills-dashboard.html`, it syncs personal phone, email and resumes to a private artifact database.
