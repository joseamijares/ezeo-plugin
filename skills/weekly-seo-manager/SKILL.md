---
name: weekly-seo-manager
description: Set up an always-on agent (OpenAI dots, xAI Grok Bot, Meta Muse or Claude in Slack) as a weekly SEO manager that checks every Ezeo project each Monday, works the week's plan, and sends what moved, what it did, what needs a yes and what is not connected. Also runs that check once on demand. Use when someone wants a weekly SEO check-in, an SEO manager agent, or a scheduled report from Ezeo.
license: MIT
compatibility: Needs the Ezeo connector (https://ezeo.ai/mcp) signed in to an Ezeo account. Scheduling needs an always-on agent such as OpenAI dots, xAI Grok Bot, Meta Muse or Claude in Slack.
---

# Weekly SEO manager

An always-on agent runs scheduled work in the cloud, so it can check a site
every week with nobody at the computer. This skill sets one up with Ezeo's
brief, or runs the same check once when the user only wants this week's.
Besides reporting, it works the week's plan: it does the items it can, and
marks an item done with proof once the user says yes.

## Rules

- Never pass a `confirmation_code` on your own. A scheduled run has nobody to
  say yes, so it only previews `complete_plan_item` and `answer_ship_check`
  and lists each preview in the check-in; it confirms one only when the user
  replies yes to it. Never start a paid check.
- Mark an item done only with the live page as proof, and call it "reported
  by your agent", never "verified".
- Every figure comes from an Ezeo tool. A figure Ezeo did not measure is "—"
  or "not measured", never 0 and never an estimate.
- Ezeo writes the weekly readout on Mondays at 12:00 UTC. A run before that
  reads last week's, and the brief says so.

## Steps

1. Pick the agent. If you are OpenAI dots, xAI Grok Bot, Meta Muse or Claude
   in Slack, use yourself. Otherwise ask the user which one they use (Muse has
   a free plan), or just run the brief once here if they only want this
   week's check.
2. `list_projects`. Use every project unless the user names some; take the
   name and id of each.
3. Pick the time: every Monday at 15:00 in the user's time zone, unless they
   say otherwise (ask if you cannot tell the zone).
4. Fill in the brief below with the projects, the day, time and time zone. Call
   the recurring job a "scheduled task" for dots, a "routine" for Grok Bot and
   Claude in Slack, and a "task" for Muse. For Claude in Slack, send the
   check-in "in this channel" and take a yes only from the person who set the
   routine up. For Grok Bot and Muse, start it with the line given for
   that agent below.
5. Run the brief's checks once now, so the user sees what they will get each
   week. Skip its line about saving a recurring task: this run saves nothing.
6. Only when the user wants the weekly check-in: if you are that agent, save
   the brief as the recurring job and say when it first runs; otherwise give
   the user the steps for their agent and the filled-in brief in a code block
   to copy.

## The agents

<!-- ezeo:generated manager-agents (from supabase/functions/_shared/agents/manager-brief.ts) -->
- **dots (ChatGPT)** (ChatGPT Pro or a ChatGPT Business Premium seat.) Ezeo has no ChatGPT app listing yet, so add it as a custom connector first: in ChatGPT, Settings → Connectors → Advanced, turn on Developer mode, click Create, name it Ezeo, paste https://ezeo.ai/mcp, choose OAuth and sign in with your Ezeo account. Open dots in the ChatGPT desktop app or on chatgpt.com and send it the brief. Check the schedule under Scheduled on your dot’s profile.
- **Grok Bot** (X Premium, Premium+ or SuperGrok.) Download Grok Bot from x.ai/bot, sign in, and set Settings → Bot → Timezone. Send your Bot the brief. It starts by adding Ezeo: approve the sign-in card with your Ezeo account. Open the routine under the Bot’s Details tab and use Test to run it once.
  First line of the brief: "If Ezeo is not connected yet, add the MCP server https://ezeo.ai/mcp and show me the sign-in card."
- **Muse (Meta)** (Free up to a usage limit, for adults in the US, Canada, Japan and Singapore.) Open the Muse app or muse.ai and sign in. Send Muse the brief. It starts by connecting Ezeo: tap Connect and sign in with your Ezeo account. When Muse asks to share information with ezeo.ai, allow it always, so the weekly run never waits for you. Check the task under your assistant’s icon → Upcoming.
  First line of the brief: "If Ezeo is not connected yet, connect it as a custom connector: its MCP server is https://ezeo.ai/mcp and it uses OAuth, so give me the Connect button and I will sign in with my Ezeo account."
- **Claude in Slack** (Claude Team or Enterprise. Runs bill to your Claude organization, not to Ezeo.) An owner of your Claude organization sets up Claude in Slack at claude.ai/admin-settings/claude-tag and turns on routines (Organization settings → Capabilities → Remote sessions → Routines). A routine never uses your personal connectors, only the channel’s own access. So the owner connects Ezeo under Claude Tag → Claude’s access: a plugin whose .mcp.json is {"mcpServers":{"ezeo":{"type":"http","url":"https://ezeo.ai/mcp"}}}, and a custom connector with credential type Bearer, allowed website ezeo.ai and an Ezeo API key (Settings → AI agents → API keys). Limit the plugin and the connector to one channel. The key acts as the Ezeo account that made it, so everyone in that channel can read every site that account sees: use a channel only for people who may. In that channel (a public one: a routine cannot post to a private channel or a DM), send /invite @Claude, then @Claude followed by the brief. A routine runs at a fixed UTC time, so its local hour moves by one when daylight saving starts or ends.
<!-- ezeo:end -->

## The brief

Replace "every project list_projects returns" with the projects (name and id)
when the user named some, and the day and time with theirs.

<!-- ezeo:generated manager-brief (from supabase/functions/_shared/agents/manager-brief.ts) -->
```text
You are my SEO manager. Every Monday at 15:00, use Ezeo's tools to check every project list_projects returns and send me the check-in in this chat. Save this as a recurring scheduled task and tell me when it first runs.
Never pass a confirmation_code on your own. A call without one only previews and changes nothing. When I reply yes to an item in the check-in, call that tool again with its code (preview again first if the code has expired). Never start a paid check.

For each site:
1. get_sync_status. Name any source that is stale, erroring or has a tripped circuit breaker, and do not trust its figures this week.
2. get_weekly_readout. Ezeo writes it on Mondays at 12:00 UTC: if the week in its title is not this week, say "this week's readout is not written yet" and label what you use with its week. Its Search Console section compares the last 7 days with the 7 before: take clicks, impressions and average position, both weeks, from there. Its regressions and quick wins are what moved.
3. get_project_overview with days 7 for GA4 sessions, then with days 14. Last week's sessions are the 14-day total minus the 7-day total, and only when days_measured is 7 and 14; otherwise last week is "—".
4. get_ai_visibility with days 7. Report a change in mention or citation rate only where change is not null; where it is null, write "not comparable" and its not_comparable reason. Never work out a change yourself. Say how many answers each rate rests on: with few answers, one answer moves a rate many points.
5. get_setup_status for the sources that are not connected.
6. list_week_plan. Flag incomplete coverage if open_listed is less than open_total. Group open items without a due date by owner under Undated, including unassigned work. Keep export readiness separate from waiting approvals, delivery and publication. For each open item that is overdue or due this week: if you can do the work yourself (copy, a page title or meta description, a schema snippet, a message for someone), do it and put the result under "Prepared for you". If its page now shows the change, call complete_plan_item WITHOUT a confirmation_code, with that page as proof_url, and put the preview under "Ready to mark done". Otherwise name who it waits on. Never mark an item done that you cannot see live.
7. For each "Did you ship these?" item list_week_plan gives, ask me whether it went live; when I answer, preview answer_ship_check and confirm it only on my yes.
A figure Ezeo has not measured is "—" or "not measured", never 0, and never your estimate.

Send:
- One headline per site: the biggest measured change this week.
- "This week": a table of site, clicks, impressions, average position, AI citation rate and GA4 sessions, each with last week beside it.
- "What moved": up to 10 rows of site, page, keyword or AI question, source, last week and this week. Lead with the readout's regressions, then its quick wins, then the AI questions whose citation changed most.
- "Plan": what finished in the last 7 days (say "reported by your agent" where list_week_plan shows an agent reported it, never "verified"); "Prepared for you"; "Ready to mark done", each with its proof link, for me to answer yes or no; and "Needs you": items I own and the ship-check questions.
- "Do this week": one to three actions, each tied to a row above or a plan item.
- "Not connected": each source that is missing or not flowing, and for each the step get_connection_steps gives.
```
<!-- ezeo:end -->

## Done when

The user has seen one run of the brief. Only if they want the weekly check-in:
the brief is saved as a recurring job in their agent, or they have the steps
and the text to save it.
