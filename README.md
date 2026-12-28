# Ground State Foundry voice products: agent skill and MCP server

Connect [Ground State Foundry](https://groundstatefoundry.com)'s real-time voice products to any phone system or app,
from your AI agent. Audio goes in as it is spoken, and what each person should hear comes back as it is made.

| product | what it does | status |
|---|---|---|
| Nearfield | keeps only the voice nearest the microphone | live |
| Audio Upscaler | phone-band speech → full-band 48 kHz | live |
| Ant Flash (American, Arabic) | Indian English → American or Arabic-accented English, same voice | live |
| Live accent conversion | the agent's accent changes on the call; the customer hears the new accent | live: $0.009 / min |
| Call Translate | agent and customer each speak their own language, more than 70 languages | live: $0.08 / min two-way |
| Lisn | AI voice agent on your website or phone line | early access |

Connections, live for every account: the v1 stream API, the v2 session protocol (the models and `echo`) and the
WebSocket platform adapters (Twilio, Telnyx, Plivo, Vonage, Exotel, Asterisk WebSocket channel, FreeSWITCH
mod_audio_fork; Pipecat over v2), with the models and Call Translate. Live accent conversion on calls too. Early access (email hello@groundstatefoundry.com):
Lisn on the phone. On request: one-way Call Translate, Asterisk AudioSocket, a SIP extension on your PBX and a browser extension
for web-based contact centres.

Sign up with your email from the terminal and get **$20 of free credit** (90 days). Prices, per minute of audio, come
live from `GET https://api.groundstatefoundry.com/v1/models`.

The full guide is [SKILL.md](skills/ground-state-foundry-voice/SKILL.md), also at
[groundstatefoundry.com/skills.md](https://groundstatefoundry.com/skills.md) (human page:
[groundstatefoundry.com/skills](https://groundstatefoundry.com/skills)). Its scripts:
`scripts/gsf_stream.py` (v1 stream client) and `scripts/gsf_call_test.py` (v2 test call).

## Install

**Any agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, …)** with [skills.sh](https://skills.sh)
(needs Node 20 or later):

```bash
npx skills add Ground-State-Foundry/voice-skill
```

**Claude Code**, as a plugin:

```
/plugin marketplace add Ground-State-Foundry/voice-skill
/plugin install voice-models@ground-state-foundry
```

Already installed? `/plugin marketplace update ground-state-foundry` picks up the new version.

**Gemini CLI**, as an extension:

```bash
gemini extensions install https://github.com/Ground-State-Foundry/voice-skill
```

**By hand:** copy `skills/ground-state-foundry-voice` into `.claude/skills/`, `.agents/skills/` or `.gemini/skills/`.

**No install:** tell your agent *"Read https://groundstatefoundry.com/skills.md and connect Ground State Foundry's
voice products to my phone system."*

## MCP server

[![Ground State Foundry MCP connector](https://glama.ai/mcp/connectors/io.github.Ground-State-Foundry/voice-models/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Ground-State-Foundry/voice-models)

`https://api.groundstatefoundry.com/mcp` (Streamable HTTP, no auth) explains the products to a model: the guide (the
same file as `/skills.md`), the live models and prices, and both client scripts. It does not stream audio; the agent
does that on your machine with the scripts. Listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as
`io.github.Ground-State-Foundry/voice-models`.

```bash
claude mcp add --transport http ground-state-foundry https://api.groundstatefoundry.com/mcp
```

## Data and privacy

Using the skill sends data only to Ground State Foundry:

- `api.groundstatefoundry.com`: sign-up (your email address), account, usage and credit requests, and the MCP server.
- `stream.groundstatefoundry.com` and `edge.groundstatefoundry.com`: the audio you choose to stream, and what comes
  back.

Every session is recorded (audio in and out, per leg) and belongs to your account: list, download and delete
recordings with `GET`/`DELETE /v1/recordings` (section 10 of the skill). Free-credit sessions are always recorded; paid accounts can opt a session out with `"store": false`.
Deleted recordings are erased within 30 days. We never sell data; we may use it, anonymised, to improve our models.
We also keep the account's email and a usage log (per stream: product, options, seconds, cost; per request:
time, endpoint, IP address, client name) for up to 400 days. The skill runs nothing in the background: the agent runs
the scripts when you ask it to. Account deletion: hello@groundstatefoundry.com. Data policy:
https://groundstatefoundry.com/data-policy

## Contact

hello@groundstatefoundry.com · early access, more streams at once, a fixed SIP address, on-premises deployment.

The skill files and client scripts are MIT licensed. The models run on our servers and are not part of this repository.
