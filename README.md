# Vultrix Voice

**A control room and MCP server for an AI phone agent, designed so the AI can never place a call its owner didn't approve.**

An AI client such as Codex can connect, read what a caller said and decide what to say back. The owner stays in charge of who gets called, what the agent knows, and when it stops.

> **Status: working local simulation.** The full workflow runs end to end with simulated calls. It does not dial real numbers or clone real voices, and live calling is locked off in this version.

## What's interesting here

- **Approval the AI can't fake.** Each call needs a single-use, expiring grant that only the owner can issue in the web interface. No MCP tool can create one, and a model claiming "the owner approved" has no effect.
- **A full MCP server.** It offers 14 tools over Streamable HTTP and stdio, with OAuth 2.1, PKCE and separate permission scopes for reading, preparing, placing and speaking on calls.
- **Consent built in.** Voice ownership, recipient permission and opt-outs are recorded. A refusal blocks that number, and a global stop ends everything.
- **Encrypted recordings.** Audio is stored with AES-256-GCM and deleted automatically when its retention period ends.
- **Turn-by-turn conversation lab.** It tests how an AI client handles live turns, interruptions and slow replies, using fictional callers.

## Tech

TypeScript · Node.js 24 · Express · Next.js · React · SQLite · Model Context Protocol SDK · OAuth 2.1 · Zod · ffmpeg

## Run it

You need Node.js 24 and ffmpeg. No paid accounts are required.

```bash
git clone https://github.com/Micron2005/voice-learning-agent.git
cd voice-learning-agent
npm ci
cp .env.example .env      # PowerShell: Copy-Item .env.example .env
npm run dev
```

Open http://localhost:3410 and create the owner account. The [guide](docs/GUIDE.md) walks through a complete simulated call.

## Checks

```bash
npm run typecheck && npm run lint && npm test
```

The tests cover sign-in, OAuth, call approval, the MCP tools and conversation handling. They use temporary databases and never contact a real provider.

## More

- [Full guide](docs/GUIDE.md): features, dry-run walkthrough and storage
- [Connecting an MCP client](docs/MCP.md)
- [What's needed before live calls](docs/ACTIVATION.md)
- [Operations](docs/OPERATIONS.md) and [deployment](docs/DEPLOYMENT.md)
