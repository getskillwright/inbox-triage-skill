# Inbox Triage: a free Claude skill and Custom GPT

Sort your inbox into four buckets (Reply now, Delegate, Schedule, Ignore) and get draft replies for everything in Reply now. It never sends, archives, labels or deletes anything. It only drafts.

Made by [Skillwright](https://getskillwright.com), which sells tested AI skill packs for Claude and ChatGPT.

## Install in Claude (about 10 minutes)

1. Turn on the Gmail connector: Settings, then Connectors, then Gmail.
2. Zip the `skills/inbox-triage` folder (the folder itself, with `SKILL.md` inside).
3. In Claude, go to Settings, then Capabilities, then Skills, and upload the ZIP.
4. In a new chat, type: "Triage my inbox from the last 24 hours."

Works with Claude Pro, Max, Team or Enterprise.

## Use it in ChatGPT

Create a Custom GPT and paste `custom-gpt/instructions.md` into the Instructions box. Works with ChatGPT Plus or higher, with Gmail connected or by pasting emails in.

## Make it yours

Edit the rules section in `SKILL.md`: VIP senders, who you delegate to, and senders to always ignore.

## What's in this repo

| Path | What it is |
| --- | --- |
| `skills/inbox-triage/SKILL.md` | The Claude skill |
| `custom-gpt/instructions.md` | The same workflow as Custom GPT instructions |
| `examples/` | A sample inbox and the triage it produces |

## More skills

Paid packs for Shopify merchants, content, research and founder operations, plus a PDF setup guide for each, are at [getskillwright.com](https://getskillwright.com).

## License

MIT
