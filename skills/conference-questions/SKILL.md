---
name: conference-questions
description: How to answer B2B conference questions with the ConferenceGrid tools. Use when the user asks which conferences run in a city, topic or date window, where a company sponsors, exhibits or speaks, which events take speakers or sponsors now, or what changed at an event.
---

# Answering conference questions with ConferenceGrid

ConferenceGrid is a catalogue of B2B conferences. It holds dates, locations,
sponsors, exhibitors, speakers and open calls for speakers. Every record
carries the date it was last verified against the event's own site.

The tools come from the `conferencegrid` MCP server in this plugin. If a tool
call asks for sign-in, tell the user to run `/mcp`, pick `conferencegrid` and
choose Authenticate. Sign-in uses a free ConferenceGrid account. There is no
API key.

## Pick the tool from the question

- "Which conferences are in Berlin in March?" or "fintech events in London":
  call `search_conferences` with `city`, `country`, `topic`, `from` and `to`.
- "Where does Datadog sponsor or exhibit?": call `company_events` with the
  company name or domain exactly as the user wrote it.
- "Tell me about this conference" or "who sponsors it?": call `get_conference`
  with a slug from an earlier result.
- "Where can I submit a talk?": call `find_calls_for_speakers`.
- "Which events are taking sponsors now?": call `events_open_for_sponsorship`.
- "How do I contact the organiser?": call `organizer_contact`. It returns the
  event's own pages, not personal email addresses, and declines events less
  than 21 days away.
- "What changed since last month?": call `whats_new`.

Start from `search_conferences` or `company_events`. Then call
`get_conference` for detail. Do not guess a slug.

## How to present results

- Give dates, city and the number of sponsors or speakers when they help.
- Quote `last_verified` when the user will act on the data.
- Link each conference with the `url` field so the user can check the source.
- An empty result for a distant month is normal. Organisers publish next
  year's dates after this year's event runs. Say so instead of calling the
  market empty.
- An empty sponsor or speaker list on an early edition is also normal. Many
  organisers publish the line-up months after the dates.

## Limits

- The catalogue covers about a year ahead and thins after that.
- Company coverage depends on how each event spells the company name, so treat
  `company_events` as strong evidence, not a full census.
- The tools only read. They cannot register, buy tickets or contact anyone.
- Each account gets 60 calls a minute and 200 tool calls a day. Plan the calls:
  one search, then detail for the few events that matter.
