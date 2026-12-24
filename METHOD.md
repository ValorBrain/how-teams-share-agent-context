# Codes and method

## How an account got in

1. On December 24, 2026, we went through 8,827 search results (phrases about agents, context, decisions, handoffs and knowledge, many of them taken from accounts we had already read) and the blogs of 5,908 companies that have a plugin in the ChatGPT directory. We opened 3,447 pages.
2. An account stays when somebody who works there tells, in English and in first person, how a team of two or more people works with AI agents or AI coding tools. A sentence copied from the page has to prove it.
3. Out: guides and news, customer stories told by a vendor, talks and podcast pages, people who work alone, and 110 companies that sell memory or context tools.
4. One account per company. When there were several, we kept the one with the most detail. When we had read a copy, the link goes to the original.
5. A last pass dropped 77 accounts that read as marketing or whose source we couldn't identify. We report what the pages say. We didn't audit the teams.

## How a code got in

Language models did the reading. A code counts only when a sentence copied word for word from the page supports it and a second pass, which sees only the sentence and the definition, agrees. The second pass refused 400 of 1,437 codes. A stricter reader then went back to 127 accepted codes picked at random, with the text around each one: 105 were right, 21 arguable and 1 wrong. Two codes were set by hand (Polygon and Databricks, which use Glean).

A team that doesn't mention something may still do it.

## Where shared context lives (`context_lives_in`)

- `shared_skills`: the team shares skills, commands, subagents or plugins
- `rules_file`: the team keeps shared context in CLAUDE.md, AGENTS.md, .cursor/rules or a similar file loaded by the agent
- `docs_in_repo`: the team keeps other markdown documents with the code (specs, architecture, conventions, plans) for agents to use
- `context_repo`: the team has a separate repository or folder only for shared context, a handbook or company knowledge
- `decision_records`: the team keeps ADRs or a decision log
- `chat_or_tickets`: agents read Slack, Teams, Linear, Jira or issues as a source
- `internal_service`: the team built its own server, MCP server, database or app that gives agents context
- `wiki_or_docs_tool`: agents read Notion, Confluence, Google Docs, Obsidian or a similar tool
- `builtin_memory`: the team relies on the memory feature built into Claude, ChatGPT, Cursor or similar
- `vendor_memory`: the team uses a third-party product for agent memory or company context

"Files" in the article means `shared_skills`, `rules_file`, `docs_in_repo`, `context_repo` or `decision_records`.

## Who keeps it current (`upkeep`)

- `people_by_hand`: people update the shared context by hand
- `agent_writes_people_review`: an agent writes updates to the shared context and a person reviews them
- `agent_writes_alone`: an agent updates the shared context with no human review
- `automated_check`: a CI job, hook or script catches outdated, missing or wrong context
- `scheduled_cleanup`: a routine reviews or prunes the shared context on a schedule

"Machine check" in the article means `automated_check` or `scheduled_cleanup`.

## What goes wrong (`problems`)

- `stale`: a note, rule or document used as context was or gets out of date
- `contradiction`: two sources of context disagree(d)
- `not_shared`: knowledge stays or stayed with one person, machine, session or repository
- `lost_between_sessions`: an agent starts without what was decided or learned before
- `rule_ignored`: the agent had the rule and did not follow it
- `agents_collide`: parallel agents or sessions overwrote, duplicated or undid each other's work
- `too_big`: the context file or set is or was too long or costs too many tokens
- `only_engineers`: people outside engineering cannot use the place where context lives
- `access_or_privacy`: a concern or rule about who may read or write the context
- `human_attention`: people cannot keep up reviewing or answering agents

Each problem has a status: `open` (still happens), `reduced`, `solved`, or `warning` (they warn about it without saying it happened to them). The article counts `open`, `reduced` and `solved`.

## Who measured it (`measured`)

A team counts when its page gives a number for the work with and without a specific piece of shared context (`side_by_side`), or before and after a change to it (`before_after`), or says there was no difference. Gains from using AI in general, the size of a file and somebody else's study don't count. A language model read all 308 pages for this question, and the sentence behind each result is in the data.

Four more come close and stayed out: Redpanda tested the wording of one agent's prompt, WitnessAI gives the before and the after in two different measures, Jacques Ramphal counts how often a kit was used, and Nomtek reports two cases.
