---
name: linkedin-profile-deprojector
description: Read a person's LinkedIn experience (pasted text or opened in a browser the user is signed in to), list their tools and tasks, then propose projects (big, troubleshooting, small) fitted to the learner's level. Use for similar-role research.
---

# Profile to projects

## Step -1: first-run setup (do this before anything else, once per session)

Before searching or opening any page, tell the user plainly what this skill will do, and ask for each item. Do not assume yes and do not continue until they answer.

1. **LinkedIn sign-in.** Ask the user to sign in to their own LinkedIn account in the browser first. You never type their password and never ask them for it. If the page shows a login wall later, stop and ask them to sign in or paste the Experience text.
2. **Permission list.** Show this list and ask which they allow:
   - Open LinkedIn in the browser to search for people (read only).
   - Open each chosen profile's experience page and read the text.
   - Save the professional details (roles, tasks, tools) in the chat or the companion dashboard.
   - Nothing else: no messages, connection requests, likes, follows or form submissions, and no contact details saved.
3. **Pace.** Say you will open a few profiles at a time at a human pace to avoid site limits, and that LinkedIn's own rules apply to their account.
4. **Fallback.** If they decline the browser, offer the paste route: they copy the Experience text and paste it in chat.

Then check the setup: confirm you can reach LinkedIn signed in (open the home page and see that it is not a login page). Report the result in one line ("signed in, search and profile reading allowed" or what is missing) before Step 0.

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

## Daily reads (optional)

When the user asks for reading material, pick links from the skills they still need (most requested across the analyzed profiles, weighted by their level). Prefer official guides and engineering blogs from large companies about architecture and workflow. Only give links you have checked exist, one line on why each helps, and let them choose how many links per day. Never invent a URL.

## Job shortlist (optional)

When the user gives target roles and a location, search job listings in the signed-in browser (read only), score each against their skills, and list best match first with matched and missing skills. Never submit an application and never enter their phone, email or password. If they want help applying, fill the form together and ask before the final submit. A resume you write uses only facts they gave you, uses placeholders for gaps, and states an honest keyword-match estimate, never a guaranteed score.
