---
name: send-slack-meme
description: Use when the user asks to send a meme, gif, or random meme delivery to someone on Slack (DM, channel, or thread reply), or wants to set up a scheduled bot that automatically sends random memes to random coworkers. Use when user says "send a meme", "meme him", "send a gif", "drop a meme", "auto-meme bot", or wants a meme reply to a Slack thread.
---

# Send Slack Meme

Send a contextually appropriate, **verified-working** meme/gif to a Slack DM, channel, or thread — manually on demand, or automatically via a scheduled "random meme delivery bot" cron.

## Why This Skill Exists

Sending memes from memory fails reliably:
- **Guessing giphy IDs from memory** → broken/dead links almost every time. Giphy IDs are random hashes (`l0HlBO7eyXzSZkJri`); you cannot reliably recall them.
- **Tenor URL slugs LIE about content.** A URL like `tenor.com/view/futurama-bender-im-a-robot-beep-boop-gif-15558044` may actually be a woman sitting at a table with a candle. The slug is user-supplied SEO text, not ground truth.
- **Sending a wrong/dead meme is embarrassing** and forces a follow-up "my bad here's the real one" — which then *also* breaks if you keep guessing.

Fix: **always verify the gif loads AND its content matches the caption** before sending.

## Required Tools

Load these via ToolSearch if not already available:
- `mcp__claude_ai_Slack__slack_search_users` — find recipient by name
- `mcp__claude_ai_Slack__slack_send_message` — send the message
- `WebFetch` — verify gif URL works and content matches

(In a remote/scheduled agent context, the Slack MCP tools are namespaced as `mcp__Slack__slack_search_users` / `mcp__Slack__slack_send_message`.)

## First-Time Setup (run before anything else)

On every invocation, FIRST check whether the user has completed first-time setup:

```bash
test -f ~/.claude/skills/send-slack-meme/.setup-complete && echo CONFIGURED || echo FIRST_RUN
```

- **Output `CONFIGURED`** → skip to [Which Workflow To Use](#which-workflow-to-use) and route by request phrasing as normal.
- **Output `FIRST_RUN`** → walk the user through the one-time mode question below before doing anything else.

### First-run prompt

Use `AskUserQuestion` with these exact options (don't paraphrase):

| Header | Mode | Description |
|--------|------|-------------|
| Mode | **Manual only — send memes when I ask** | On-demand sends only. You can opt into the auto-bot later by saying "set up auto-meme bot". |
| Mode | **Set up the auto-bot now (random memes ~2x/week)** | Walk through cron + recipient-domain + gate% and create a scheduled routine. |
| Mode | **Both — do the current send AND set up the auto-bot** | Run the manual send first, then guide auto-bot setup. |

After the user answers, write the marker so we don't re-ask:

```bash
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) mode=<chosen-mode>" \
  > ~/.claude/skills/send-slack-meme/.setup-complete
```

Then dispatch:
- **Manual only** → run the [Manual Workflow](#manual-workflow-one-off-send) for whatever the user originally asked. Don't bring up auto-bot again.
- **Auto-bot now** → run the [Auto-Schedule setup](#auto-schedule-random-meme-delivery-bot). If the user *also* asked for a manual send in the same message, do that first.
- **Both** → manual flow first, then auto-bot setup.

The marker is a one-time gate; after first run, request phrasing alone decides manual vs. auto (see table below). To re-trigger the prompt, the user can `rm ~/.claude/skills/send-slack-meme/.setup-complete`.

> **Note for scheduled-agent context:** if you're running as the auto-bot routine itself, this section does not apply — your prompt is self-contained and you should skip directly to your assigned task. The `.setup-complete` marker only exists in the human user's local `~/.claude/`, not in the remote agent environment.

## Which Workflow To Use

| User intent | Workflow | Section |
|-------------|----------|---------|
| "send a meme to <person>" / "drop a meme in <channel>" / "reply with a meme" | Manual one-off send | [Manual Workflow](#manual-workflow-one-off-send) |
| "set up an auto-meme bot" / "schedule random memes" / "auto-meme my coworkers" | Create a scheduled routine | [Auto-Schedule](#auto-schedule-random-meme-delivery-bot) |

**Do NOT create a routine when the user asks for a one-off send.** Routine creation is opt-in — only run the Auto-Schedule workflow when the user *explicitly* asks for scheduling/automation. A "send a meme" request always means a single immediate send, never "and also schedule one for the future."

If the user's intent is ambiguous (e.g., just "auto-meme"), confirm with one short question before creating a routine — routines send DMs to other people, so wrong recipients/cadence is high-blast-radius.

## Manual Workflow (one-off send)

### 1. Resolve the recipient

```
slack_search_users(query="<name>")
```

Use the returned `User ID` as `channel_id` for DMs. For channels, get the channel ID. For thread replies, you need both `channel_id` and the parent `message_ts` (parse from a Slack permalink: `.../pXXXXXXXXXXXXXXXX` → `XXXXXXXXXX.XXXXXX`).

### 2. Pick a meme matching context

Read the conversation/thread context first if relevant — the best memes are *thematically aligned*.

Examples:
- Coworker asks "is that AI or just tagging Claude?" → reCAPTCHA "I'm not a robot" gif (ironic, perfect)
- Ticket created at 4am → "I have no idea what I'm doing" dog
- Production review meeting → "this is fine" dog

### 3. Find a candidate URL via Tenor search (NOT memory)

```
WebFetch(
  url="https://tenor.com/search/<keyword>-gifs",
  prompt="List the top 5 actual GIF URLs (full URLs starting with https://tenor.com/view/) shown on this search page. Just URLs, no commentary."
)
```

This gives real, indexed Tenor URLs.

### 4. Verify the gif content (CRITICAL)

```
WebFetch(
  url="<candidate tenor URL>",
  prompt="What does this GIF actually show? Brief description."
)
```

**Compare the description to what you intended.** If the slug says "robot" but the description says "woman at a table with a candle" — REJECT and pick another from the search results.

Do not skip this step. The Tenor slug is *not* authoritative.

### 5. Send with a contextual caption

```
slack_send_message(
  channel_id="<user_id or channel_id>",
  thread_ts="<parent ts if replying in thread>",  # optional
  message="<caption>\n\n<verified URL>"
)
```

Match the caption to the user's tone (casual, work-channel-appropriate, in-joke, etc).

## Auto-Schedule: Random Meme Delivery Bot

Set up a cron-scheduled remote agent that picks a random coworker and sends them a random verified meme ~2 times per week, with explicit AI-bot disclosure in the caption.

### Design

Cron is fixed-schedule by definition. To approximate "1-2 random sends per week with random day/time":
- **Cron fires multiple times per weekday** at varied hours (e.g., 3 slots/day × 5 weekdays = 15 firings/week)
- **Inside the agent prompt, gate with `~13%` probability** → expected ~2 firings/week, distributed across days/times

This produces real randomness within practical bounds; no firing is predictable, and the bot is silent on the other 13/15 firings.

### Setup steps

1. **Confirm the Slack connector is connected** at https://claude.ai/customize/connectors. You'll need the `connector_uuid` from the schedule skill's connector list.

2. **Pick the cron schedule.** A good default for US-East-friendly hours:
   ```
   0 14,17,20 * * 1-5
   ```
   That's M-F at 14:00 / 17:00 / 20:00 UTC = 10am / 1pm / 4pm EDT (= 15:00 / 18:00 / 21:00 Lisbon WEST).

3. **Choose your gate probability** based on desired weekly frequency:
   | Cron firings/week | Gate % | Expected sends/week |
   |-------------------|--------|---------------------|
   | 15 (3/day × 5d)   | 13%    | ~2                  |
   | 15                | 7%     | ~1                  |
   | 10 (2/day × 5d)   | 20%    | ~2                  |

4. **Decide your recipient filter.** "Totally random" is dangerous — you can accidentally meme external Slack Connect partners or guest accounts. Sensible defaults:
   - Filter to only emails ending in your org domain (e.g., `@example.com`)
   - Drop names/emails containing: `bot`, `automation`, `noreply`, `support`, `app`, `helper`
   - Drop your own user ID (don't meme yourself)

5. **Use the prompt template below** — fill in the `{{owner_user_id}}`, `{{owner_email_domain}}`, and `{{gate_pct}}` placeholders.

6. **Create the routine via the `schedule` skill** (or directly via the `RemoteTrigger` tool). Attach the Slack MCP connector and allow these tools:
   ```json
   "allowed_tools": [
     "Bash", "WebFetch", "Read",
     "mcp__Slack__slack_search_users",
     "mcp__Slack__slack_send_message"
   ]
   ```

### Agent prompt template

```
You are the 'Random Slack Meme Delivery Bot' — a scheduled cron job. Your job is to send ONE random meme to ONE random Slack user, but ONLY ~{{gate_pct}}% of the time per firing.

The owner of this bot is Slack user_id {{owner_user_id}}. Never send memes to them.

=== STEP 1 — Probabilistic gate (DO THIS FIRST, ALWAYS) ===
Run exactly this Bash command:
  if [ $(($RANDOM % 100)) -ge {{gate_pct}} ]; then echo SKIPPING; exit 0; fi

If the output is 'SKIPPING' or the command exits, STOP IMMEDIATELY. Do not proceed.
Output: 'Skipped this firing (probabilistic gate).' and end.

=== STEP 2 — Pick a random Slack user ===
- Pick a random search-seed letter:
    LETTERS=aeiourns; SEED=${LETTERS:$(($RANDOM % ${#LETTERS})):1}; echo $SEED
- Call slack_search_users(query=<SEED>, limit=20).
- Filter the returned users:
   * DROP if email missing or does NOT end in @{{owner_email_domain}}.
   * DROP if name or email contains: bot, automation, noreply, support, app, helper.
   * DROP user_id {{owner_user_id}}.
- From the filtered set, pick ONE user uniformly at random (use $RANDOM).
- If empty, retry with another random letter, max 3 retries. Then exit cleanly.

=== STEP 3 — Pick a random meme topic ===
Pick ONE uniformly at random:
  this-is-fine, monday, friday-vibes, deploy-production, coffee, code-review,
  shipping-it, standup-meeting, weekend, happy-dance, mind-blown,
  no-idea-what-im-doing, cat-typing, dog-meme, debugging, prod-down

=== STEP 4 — Find and verify a gif (CRITICAL: Tenor slugs LIE about content) ===
- WebFetch https://tenor.com/search/<TOPIC>-gifs with prompt:
    'List the top 5 actual GIF URLs (full URLs starting with https://tenor.com/view/) shown on this search page. Just URLs, no commentary.'
- For the FIRST candidate URL, WebFetch it with prompt:
    'What does this GIF actually show? Brief description.'
- If the description plausibly matches the topic, use that URL. Otherwise try next.
- Max 3 attempts. If none match, exit cleanly without sending.

=== STEP 5 — Send the DM ===
Call slack_send_message with:
  channel_id: <picked user's user_id>
  message: (use real newlines, not literal \n)

🤖 random meme delivery from a scheduled AI bot — you won today's lottery!

<verified URL>

_(this is automated, not personal — meme topic was: <TOPIC>. ping the bot owner to opt out.)_

The automated-bot disclosure in the caption is REQUIRED. Do not impersonate a human.

=== FINAL OUTPUT ===
On success: 'Sent meme to <name> (<user_id>) — topic: <TOPIC>, URL: <URL>'
On skip:    'Skipped this firing (probabilistic gate).'
On failure: output reason, exit cleanly. NEVER send a fallback message.
```

### Reference RemoteTrigger create body

```json
{
  "name": "Random Slack Meme Delivery Bot",
  "cron_expression": "0 14,17,20 * * 1-5",
  "enabled": true,
  "job_config": {
    "ccr": {
      "environment_id": "<your environment_id>",
      "session_context": {
        "model": "claude-sonnet-4-6",
        "sources": [{"git_repository": {"url": "<your settings repo with this SKILL.md>"}}],
        "allowed_tools": [
          "Bash", "WebFetch", "Read",
          "mcp__Slack__slack_search_users",
          "mcp__Slack__slack_send_message"
        ]
      },
      "events": [{"data": {
        "uuid": "<fresh v4 uuid>",
        "session_id": "",
        "type": "user",
        "parent_tool_use_id": null,
        "message": {"role": "user", "content": "<filled-in prompt template above>"}
      }}]
    }
  },
  "mcp_connections": [{
    "connector_uuid": "<your Slack connector_uuid>",
    "name": "Slack",
    "url": "https://mcp.slack.com/mcp"
  }]
}
```

## Verification Checklist (manual sends)

Before calling `slack_send_message`:
- [ ] Recipient/channel ID confirmed via search (not guessed)
- [ ] Gif URL came from a Tenor search result, not from memory
- [ ] Content of the gif verified via WebFetch matches the caption
- [ ] Caption fits the conversation context

## Common Mistakes

| Mistake | Why it breaks | Fix |
|---------|--------------|-----|
| Recalling a giphy ID from memory | IDs are random hashes; you'll hallucinate | Search Tenor live every time |
| Trusting the Tenor URL slug as content | Slug is SEO text, content can be totally different | WebFetch the URL, verify description |
| Sending without checking thread context | Generic memes land worse than thematic ones | Read the thread first when replying |
| Re-sending guesses after a broken one | You'll just send another broken one | Switch to verified Tenor flow |
| Using `giphy.com/gifs/<id>` URLs | Many are 404 / dead / region-locked | Prefer Tenor — more stable, easier to verify |
| Auto-bot without recipient filter | Will meme external Slack Connect partners | Filter to your org's email domain only |
| Auto-bot without disclosure | Coworkers think you sent a weird DM manually | Caption MUST say it's an automated AI bot |
| Auto-bot with cron *only* (no probabilistic gate) | Sends on every firing → spam | Use the gate inside the prompt |

## Quick Reference

| Step | Tool | Purpose |
|------|------|---------|
| Find recipient | `slack_search_users` | Get user_id for DM channel_id |
| Find candidate gifs | `WebFetch` on `tenor.com/search/<term>-gifs` | List real, indexed URLs |
| Verify content | `WebFetch` on candidate URL | Confirm gif matches caption |
| Send | `slack_send_message` | Deliver with contextual caption |
| Auto-schedule | `RemoteTrigger` (action: create) | Cron + probabilistic-gate prompt |

## Real-World Impact

Without this skill: 2-3 broken/wrong gifs sent per meme delivery, each requiring a "my bad" follow-up. Embarrassing in shared channels.

With this skill: one verified gif, sent once, lands. And the auto-bot does the same thing on its own ~2x/week with explicit disclosure.
