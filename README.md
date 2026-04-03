# nudge-skill

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that teaches AI agents to send you an SMS via [nudge.sh](https://nudge.sh) when a task finishes.

## Install

```bash
npx skills add dotsquare-labs/nudge-skill
```

## Setup

1. Sign up at [nudge.sh](https://nudge.sh) and create a token.
2. Set your token as an environment variable:

```bash
export NUDGE_TOKEN=ndg_your_token_here
```

Or add it to your project's `.env` file:

```
NUDGE_TOKEN=ndg_your_token_here
```

## Usage

Once installed, just ask your agent to nudge you:

- "Run the test suite and nudge me when done"
- "Deploy to staging, then ping me"
- "Nudge me when this is finished"
- "Let me know when the build completes"

The agent will complete your task, then send you an SMS notification with a summary of what happened.

## How it works

The skill teaches agents to call the nudge.sh API using `curl` after a task completes. It sends a short message summarizing the outcome (e.g., "Tests passed" or "Build failed with 3 errors") along with the exit code and relevant output.

No MCP server configuration is required. The skill uses a simple HTTP POST with your token in a header.

## License

MIT
