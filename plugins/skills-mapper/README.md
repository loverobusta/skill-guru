# skills-mapper

Skills Mapper turns the public work experience of people in the role you want into a plan you can act on. You give it a profile's Experience text, and it lists what that person works on, which tools they use and how deeply, then proposes practice projects so you can build the same knowledge.

## What it does

- Reads pasted profile text, or a profile page you have open in a browser where you are already signed in, and lists roles, tasks and tools in the person's own words.
- Deprojects the experience into three options: one big end-to-end project, a troubleshooting project built around a realistic incident, or several small projects of two to six hours.
- Fits project difficulty to your own level: beginners get projects ordered from beginner to advanced, advanced users get production-grade ones.
- Ranks the most requested skills across many profiles and compares them with your own level.

## What is inside

- `skills/linkedin-profile-deprojector`: the skill that does the analysis in chat.
- `app/skills-dashboard.html`: a single-file dashboard to open as a Claude artifact. All data stays in your own browser. It makes no network calls of its own and only uses Claude's in-page capability that you approve.

## Privacy

Only professional information is kept. Nothing is sent anywhere by this plugin. Respect the rules of the site you copy profile text from.
