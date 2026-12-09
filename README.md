# skills-mapper

It first scans a profile and its experience. Then it does two main things: after you review several profiles from the same domain it tells you which skills and areas are used most in these kinds of companies, and it turns what those people really did into hands-on projects you can build.

A Claude plugin marketplace with one plugin.

- Skill `linkedin-profile-deprojector`: turns a target-role profile into skills, gaps and practice projects.
- `app/skills-dashboard.html`: a single-file skills dashboard (paste a profile, analyze, deproject, score your skills). It needs Claude's in-page capability, so open it as a Claude artifact. All data stays in the viewer's own browser.

Install (Claude Code): `/plugin marketplace add loverobusta/skills-mapper-plugin` then `/plugin install skills-mapper@skills-mapper`.
