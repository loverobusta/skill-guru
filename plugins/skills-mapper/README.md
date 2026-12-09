# skills-mapper

Skills Mapper turns the public work experience of people in the role you want into a plan you can act on. You give it a profile's Experience text, and it lists what that person works on, which tools they use and how deeply, then proposes practice projects so you can build the same knowledge.

## How it works

0. **Find.** Give it a domain or job title, say whether you want MNCs or the best companies in that domain, the experience range, and how many profiles (10 to 20). It sorts the people it finds best match first and you pick which ones to analyze.
1. **Scan.** It first reads a person's profile and their experience, role by role: the tasks they describe, the tools they use and how deeply (hands-on, working, mentioned).
2. **Then two main things.**
   - **Which skills and sections are most used.** After you review several profiles from the same domain, it ranks which skills, tools and areas come up most often in these kinds of companies, so you see what the market actually asks for and where you stand.
   - **Really hands-on practice.** It deprojects what each person actually did into projects you can build: one big end-to-end project, a troubleshooting project built around a realistic incident, or several small projects of two to six hours. Difficulty is fitted to your own level, from beginner to pro.

## What is inside

- `skills/linkedin-profile-deprojector`: the skill that does the analysis in chat.
- The companion dashboard page lives outside this plugin, in the repository folder `app/skills-dashboard.html`. Open it as a Claude artifact. All data stays in your own browser.

## Privacy

Only professional information is kept. Nothing is sent anywhere by this plugin. Respect the rules of the site you copy profile text from.
