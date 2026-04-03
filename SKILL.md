---
name: nudge
description: "Send SMS notifications via nudge.sh when tasks complete. Activate when the user says 'nudge me', 'nudge me when done', 'ping me when done', 'text me when finished', 'notify me when done', 'let me know when done', 'send me a nudge', or any variation requesting notification after a task completes."
license: MIT
metadata:
  author: dotsquare-labs
---

# Nudge

nudge.sh sends you an SMS text message when a task finishes. The user has a personal token. After completing their task, call a simple HTTP endpoint to trigger the notification.

## Token Discovery

Before sending a nudge, locate the user's token:

1. Check the `NUDGE_TOKEN` environment variable.
2. If not set, check the `.env` file in the project root for a `NUDGE_TOKEN=` entry.
3. If still not found, tell the user:
   > "I need your nudge.sh token to send you a notification. Set `NUDGE_TOKEN` in your environment or add it to your `.env` file. Sign up at https://nudge.sh to get one."

The token format is `ndg_` followed by 24 alphanumeric characters (e.g., `ndg_a8f3xk2pq9m1b7c5d3e2j4`).

**Never display the full token in your output.** If you need to reference it, show only the prefix (e.g., `ndg_a8f3...`).

## How to Send a Nudge

Use the header-based endpoint to avoid leaking the token in URLs or logs.

<!-- Simple nudge with a message -->
```bash
curl -s -X POST https://nudge.sh/nudge \
  -H "X-Nudge-Token: $NUDGE_TOKEN" \
  -d "message=Task completed successfully"
```

<!-- Nudge with output and exit code -->
```bash
curl -s -X POST https://nudge.sh/nudge \
  -H "X-Nudge-Token: $NUDGE_TOKEN" \
  -d "exit_code=0" \
  -d "message=Tests passed" \
  --data-urlencode "output=$OUTPUT"
```

**Expected response:**
```json
{"ok": true, "slug": "ab12cd", "credits_remaining": 45}
```

## When to Nudge

- Send the nudge **after** the primary task completes, never before or during.
- Write a brief, human-readable `message` summarizing the outcome (e.g., "Tests passed", "Deploy failed with 3 errors", "Migration completed").
- Capture the `exit_code` of the last command when applicable.
- If the task produced meaningful output, include a truncated version (last 2000 characters) in the `output` field.
- Do **not** send a nudge if the user cancels the task.
- If the user asks you to do something and nudge them, complete the full task first, then nudge as the very last step.

## Error Handling

| Status | Meaning | What to tell the user |
|--------|---------|----------------------|
| 402 | No credits remaining | "You're out of nudge credits. Visit https://nudge.sh/dashboard/billing to get more." |
| 404 | Invalid or revoked token | "Your nudge token appears to be invalid. Check your token at https://nudge.sh/dashboard/tokens." |
| 429 | Rate limited | "Nudge rate limit hit. Try again in a moment." |

If the nudge fails, inform the user but do not retry automatically. The primary task is already done — the nudge is supplementary.
