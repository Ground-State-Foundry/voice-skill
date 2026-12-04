# Ground State Foundry voice models: agent skill and MCP server

Use [Ground State Foundry](https://groundstatefoundry.com)'s real-time voice models from your AI agent. Audio goes in
over a live stream and the model's output comes back as it is made:

| model | what it does | price |
|---|---|---|
| Ant Flash (American) | Indian English → American English accent, same voice | $0.009 / min |
| Ant Flash (Arabic) | Indian English → Arabic-accented English, same voice | $0.009 / min |
| Audio Upscaler | phone-band speech → full-band 48 kHz | $0.004 / min |
| Nearfield | keeps only the voice nearest the microphone | $0.003 / min |

Sign up with your email from the terminal and get **$20 of free credit**. No dashboard: your agent does it with curl
and one Python script. The full guide is [SKILL.md](skills/ground-state-foundry-voice-models/SKILL.md), also at
[groundstatefoundry.com/models/skill](https://groundstatefoundry.com/models/skill).

## Install

**Any agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, …)** with [skills.sh](https://skills.sh):

```bash
npx skills add Ground-State-Foundry/voice-skill
```

**Claude Code**, as a plugin:

```
/plugin marketplace add Ground-State-Foundry/voice-skill
/plugin install voice-models@ground-state-foundry
```

**Gemini CLI**, as an extension:

```bash
gemini extensions install https://github.com/Ground-State-Foundry/voice-skill
```

**By hand:** copy `skills/ground-state-foundry-voice-models` into `.claude/skills/`, `.agents/skills/` or
`.gemini/skills/`.

**No install:** tell your agent *"Read https://groundstatefoundry.com/models/skill.md and set me up with Ground State
Foundry's voice models."*

## MCP server

`https://api.groundstatefoundry.com/mcp` (Streamable HTTP, no auth) explains the API to a model: the guide, the live
models and prices, and the client script. It does not stream audio; the agent does that on your machine with the
script. Listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as
`io.github.Ground-State-Foundry/voice-models`.

```bash
claude mcp add --transport http ground-state-foundry https://api.groundstatefoundry.com/mcp
```

## Data and privacy

Using the skill sends data only to Ground State Foundry, at two addresses:

- `api.groundstatefoundry.com`: sign-up (your email address), account, usage and credit requests, and the MCP server.
- `stream.groundstatefoundry.com`: the audio you choose to stream, and the model's output coming back.

Audio is processed in memory and never stored. We keep the account's email and a usage log (per stream: model,
options, seconds, cost; per request: time, endpoint, IP address, client name) for up to 400 days. Nothing is sent
anywhere else, and the skill runs nothing in the background: the agent runs the script when you ask it to. Account
deletion: hello@groundstatefoundry.com.

## Contact

hello@groundstatefoundry.com · more streams at once, on-premises deployment, other models.

The skill files and client script are MIT licensed. The models run on our servers and are not part of this repository.
