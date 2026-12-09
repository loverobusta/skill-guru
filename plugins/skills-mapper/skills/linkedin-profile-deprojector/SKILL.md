---
name: linkedin-profile-deprojector
description: Read a person's LinkedIn experience (pasted text or opened in a browser the user is signed in to), list their tools and tasks, then propose projects (big, troubleshooting, small) fitted to the learner's level. Use for similar-role research.
---

# Profile to projects

## Step 0: find the profiles (when the user has no links yet)

Ask the user: the domain or job title, whether the people should come from MNCs or the best companies in that domain (or any company), the experience range, and how many profiles they want (suggest 10 to 20). Search for matching people, sort them best match first (company strength, relevance of the title, experience), show the sorted list and let the user pick which ones to analyze. Only then analyze and deproject the picked profiles, a few at a time. Reading many pages in a row can trigger site limits, so go at a human pace.

Use when the user gives a profile link, or pastes a person's experience, and wants to know what that person works on and how to build the same knowledge.

1. If you have a browser tool and the user is signed in, open `<profile url>/details/experience/` and read the page text. If LinkedIn shows a login wall or blocks the page, say so and ask the user to paste the Experience text. Do not work around it.
2. Keep professional information only: roles, companies, periods, tasks in the person's own words, tools. No contact details or personal data.
3. For each role list tasks and tools. Then list skills by category with depth (hands-on, working, mentioned, inferred) and the evidence line.
4. Ask the user for their own job, what they know, goal and level if you do not know them yet. Fit projects to that: beginners get projects ordered beginner to advanced, advanced users get production-grade ones (scale, security, cost, reliability).
5. Deproject into three options: A) one big end-to-end project with phases, deliverable and hours; B) a troubleshooting project (realistic incident, how to break it, what to check with which tool, fix and prevention, postmortem and runbook); C) four to seven small projects of 2 to 6 hours.
6. Say plainly when a profile is a poor match for the user's target role.
7. After several profiles, rank the most requested skills, compare with the user's level, and propose one merged plan.
