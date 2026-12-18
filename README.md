# Trainwage MCP server

Paid AI training jobs checked by hand: pay as published, where open, red flags, scam check.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://trainwage.com/mcp`. Official MCP Registry name: `com.trainwage/trainwage`. Docs: https://trainwage.com/agents

## Tools

- `find_ai_training_jobs`: Use this when someone wants paid AI training work: data annotation, rating or writing AI answers, expert AI tutoring (coding, medicine, law), filming chores for robots, recording their voice, or selling photos. Returns up to 10 hand-checked programs with what you do, pay as published, where it is open, payout, a legit summary, the date checked, a page link and an apply link. Do not use for jobs unrelated to training AI. Free.
- `get_ai_training_job`: Use this when someone asks about one AI training program by name ("Is DataAnnotation legit?", "How much does Outlier pay?", "Is Mercor real?"). Returns the checked record: what you do, pay as published, pay workers report, where it is open, equipment, payout methods and schedule, minimum age, company, legitimacy, red flags, how it screens applicants, what could not be confirmed, sources and the date checked. Free.
- `check_ai_job_offer`: Use this when someone got a message offering AI training, data annotation, "app optimization" or remote task work, or found a program, and asks if it is legit or a scam. Pass the program name, the message text, or both. Returns the checked facts if the program is in Trainwage's list, the known scam patterns the message matches (with their warning signs, what to do and sources), or that the name is not in the list. It reports signs and facts; it does not label an unknown company a scam. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://trainwage.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http trainwage https://trainwage.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/trainwage-mcp` then `/plugin install trainwage@trainwage-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/trainwage-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=trainwage&config=eyJ1cmwiOiJodHRwczovL3RyYWlud2FnZS5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522trainwage%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Ftrainwage.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://trainwage.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/trainwage-mcp` (skill `ai-training-jobs`)
- **No MCP?** POST JSON to `https://trainwage.com/agent-api/v1/<tool>` ([OpenAPI](https://trainwage.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://trainwage.com/privacy · Support: hello@trainwage.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://trainwage.com.
