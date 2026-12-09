# skills-mapper

Skills Mapper turns the public work experience of people in the role you want into a plan you can act on. You give it a profile's Experience text, and it lists what that person works on, which tools they use and how deeply, then proposes practice projects so you can build the same knowledge.

## How it works

0. **Find.** Give it a domain or job title, say whether you want MNCs or the best companies in that domain, the experience range, and how many profiles (10 to 20). It sorts the people it finds best match first and you pick which ones to analyze.
1. **Scan.** It first reads a person's profile and their experience, role by role: the tasks they describe, the tools they use and how deeply (hands-on, working, mentioned).
2. **Then two main things.**
   - **Which skills and sections are most used.** After you review several profiles from the same domain, it ranks which skills, tools and areas come up most often in these kinds of companies, so you see what the market actually asks for and where you stand.
   - **Really hands-on practice.** It deprojects what each person actually did into projects you can build: one big end-to-end project, a troubleshooting project built around a realistic incident, or several small projects of two to six hours. Difficulty is fitted to your own level, from beginner to pro.

## What is new in 0.2.0

The companion dashboard is now a full Skills analyser: find profiles with filters and star them, a project bucket with reminders, a skill checklist tree with charts, duplicate-project detection, daily reads from big-company architecture and workflow write-ups, a job shortlist with an honest-score resume for each role, and backup by download, upload or clipboard. Contact details you type for resumes stay in your browser.

## First run: sign in and permissions

On first use the skill asks you to sign in to your own LinkedIn in the browser (it never asks for or types your password). It then lists what it will do and asks you to allow each item: open LinkedIn to search, read the experience page of each profile you pick, and save professional details only. It never messages, connects, follows or submits forms. It checks that you are signed in before it starts. If you decline the browser, you can paste the Experience text instead.

## What is inside

- `skills/linkedin-profile-deprojector`: the skill that does the analysis in chat.
- The companion dashboard page lives outside this plugin, in the repository folder `app/skills-dashboard.html`. Open it as a Claude artifact. All data stays in your own browser.

## Privacy

Only professional information is kept. Nothing is sent anywhere by this plugin. Respect the rules of the site you copy profile text from.
