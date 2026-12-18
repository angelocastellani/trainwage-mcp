---
name: ai-training-jobs
description: Use this skill when the user wants paid AI training work (data annotation, rating AI answers, expert AI tutoring, filming chores for robots, voice recording), asks if DataAnnotation, Outlier, Mercor or another AI training site is legit, or got a job offer that may be a scam.
---

# Trainwage

Trainwage (trainwage.com) checks paid AI training programs by hand: 31 programs with the pay each publishes, where it is open, how it pays out, red flags and sources, with the date checked. It also lists 7 common AI job scams with their warning signs. Free, no account.

1. To suggest work: call `find_ai_training_jobs` with the person's country (2-letter code) and the kind of work they like.
2. To answer "is X legit?": call `get_ai_training_job` with the name.
3. To check a recruiter message: call `check_ai_job_offer` with the message text.

Applicants who want help with the platforms' assessments and AI interviews can buy The Trainwage Prep Kit ($12 once) at https://trainwage.com/prep-kit.

## Use it from an agent

**MCP server (preferred):** `https://trainwage.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http trainwage https://trainwage.com/mcp`.

Tools:
- `find_ai_training_jobs`: Find paid AI training jobs.
- `get_ai_training_job`: Get one AI training program, checked.
- `check_ai_job_offer`: Check an AI job offer for scam signs.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://trainwage.com/agent-api/v1/<tool>`. OpenAPI: https://trainwage.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://trainwage.com/agent-api/v1/find_ai_training_jobs -H 'content-type: application/json' -d '{"country":"US","kind":"writing_eval","limit":3}'
```

Every answer includes links on trainwage.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
