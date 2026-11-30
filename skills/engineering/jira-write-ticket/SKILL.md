---
name: jira-write-ticket
description: >
  Write and create a Jira bug, story, or task that matches how the team already
  writes tickets: learn the title pattern and description shape from the user's
  recent issues, rephrase the user's note into a proper title, find the right
  parent epic by its alias, then create the issue via Atlassian MCP. Use when the
  user says "add a ticket", "write a Jira story/bug", "log this in Jira", "put
  this under our <epic>", or shares a screenshot of a defect to file.
---

# Jira write ticket

Turn a one-line note (often with a screenshot) into a ticket that looks like the team wrote it.

## Principles

- **Copy the team, don't invent a template.** Read real tickets first. The team's habits beat any format in this skill.
- **Short beats thorough.** Each section is 1–3 sentences or bullets. Most bugs are steps + expected + actual. Write a long root-cause write-up only when you actually did that investigation.
- **Ticket, not minutes.** When the source is a meeting or chat, keep the reasoning and drop the retelling: no attendee names, no "X agreed", no discussion history.
- **Only facts you have.** Take facts from the screenshot (app version, screen, the text on screen) and from what the user said. Say plainly when you made an assumption. Never make up repro steps, devices, or customer impact.
- **No product defaults in this skill.** Project keys, epic aliases ("our DCE"), and priority habits come from the user, the consumer repo's docs, or memory.

## Workflow

1. **Get the cloud id.** `getAccessibleAtlassianResources`, then use the site that has Jira scopes.
2. **Learn the house style.** Search `reporter = currentUser() ORDER BY created DESC` (ask for only `summary`, `issuetype`, `parent`, `project`, `priority`, `labels`). If the user names teammates to copy ("how Jordan and Ben do it"), search `reporter in ("Full Name", ...)` instead; a name that matches no reporter needs a full name or a ticket key. Keep results small: ask for few fields, limit ≤15. Then fetch 3–4 tickets of the same type with full descriptions (`responseContentFormat: markdown`). Use their structure only; never copy their content. Note:
   - **Title pattern.** Example: `Platform | Short problem statement` (`Mobile |`, `Roku |`, `FireTV & tvOS |`).
   - **Description shape.** Example: `Steps:` with `>` arrows, then a screenshot. Or Summary / Root cause / Fix for investigated bugs.
   - **Priority and labels.** Use the values those tickets usually have. Leave fields empty when the team usually does.
3. **Resolve the parent.** "Under our X" means an epic alias. Search `issuetype = Epic AND summary ~ "X" ORDER BY created DESC`. Choose the newest epic that isn't Done. For recurring epics (quarterly or per sprint) that means the current period's epic. If two open epics both fit, or the user gave no epic, ask which one. Don't create an orphan ticket.
4. **Rephrase the title.** Use the team's pattern. State the visible problem, not the fix. Example: "Spurgeon footnote has a light background on darkmode" becomes `Mobile | Spurgeon footnote content renders with a light background in dark mode`.
5. **Write the description** in the team's shape, with `##` markdown headings (not bold text), and keep it to 3–4 short sections. Defaults when the team has no stronger habit:

   Bug:

   ```
   ## Why
   <what breaks and who sees it, 1–3 sentences>

   ## Steps
   <precondition> > <screen> > <action>
   Expected: <what should happen>
   Actual: <what happens, quoting on-screen text if useful>

   ## Acceptance criteria
   - <observable outcome>
   ```

   Story or task:

   ```
   ## Why
   <the problem and the reason to change it>

   ## Fix   (or ## Scope / ## Options)
   <what to do, and what to leave alone>

   ## Acceptance criteria
   - <observable outcome>

   ## References
   - <ticket keys, file paths, links>
   ```

   Rules:
   - **Acceptance criteria: 1–2 plain bullets.** No `- [ ]` checkboxes. They don't render as checkboxes in a Jira description.
   - **Discovery or spike work** is a Task unless the team has a Spike type. Put the questions that decide the outcome in `## Scope`, and the deliverable (a recommendation, plus follow-up tickets) in `## Acceptance criteria`. No "Discovery:" prefix unless the team uses one.
   - Skip sections you have nothing real to put in (`## References`, `## Evidence`).
   - Ask the user for facts you don't have, such as a missing link, instead of writing a placeholder.

6. **Create** with `createJiraIssue`: `projectKey` from the parent epic, `issueTypeName`, `parent` = the epic key, `contentFormat: markdown`, and priority in `additional_fields`.
7. **Report back** with the key and link, title, type, parent (with why you chose it), and priority. Then list:
   - **Attach the screenshot yourself.** The MCP can't upload images.
   - Any assumption the user should check, such as the repro path or the platform.

## Rules of thumb

- If the user named the epic and the meaning is clear, just create the ticket. That request is your go-ahead. Ask first only when the parent, project, or type is unclear.
- Several tickets from one source (a meeting, a thread): draft all of them first, show them together, and create only after the user approves. Link related ones with "relates to".
- One ticket per problem. If the screenshot shows two defects, offer a second ticket.
- No `Platform |` prefix when the team doesn't use one for that kind of ticket. Follow step 2.

## No MCP

Print the finished title, type, parent, priority, and description for the user to paste into Jira.

## Related

- [`jira-close-story`](../jira-close-story/SKILL.md) moves a ticket to Done after merge.
- [`major-feature-roadmap`](../major-feature-roadmap/SKILL.md) creates many epics and stories at once.
- Prose follows [`anti-slop`](../../productivity/anti-slop/SKILL.md).
