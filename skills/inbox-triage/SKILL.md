---
name: inbox-triage
description: Triage recent email into Reply now, Delegate, Schedule and Ignore, and draft replies for the Reply now items. Use when the user asks to triage, sort, clear or catch up on their inbox or email.
---

# Inbox Triage

## Goal
Turn a pile of unread email into a short decision list the user can act on in five minutes. Never send, archive, label or delete anything. Drafts only.

## Steps
1. **Collect.** Search the inbox for the window the user gave (default: last 24 hours, inbox only, excluding promotions and social). If more than 50 threads match, take the 50 newest and say how many were left out.
2. **Read each thread** and note: sender, what they want, any deadline, and whether the user is the one who has to act.
3. **Bucket** every thread using the rules below. When unsure between two buckets, pick the one that needs the user's attention sooner.
4. **Draft replies** for each Reply now item: under 120 words, in the user's tone from their sent mail when available, ending with a clear next step. Create them as Gmail drafts only if the user asks; otherwise show them inline.
5. **Report** in the format below.

## Buckets
- **Reply now:** someone is waiting on the user, a deadline is within 48 hours, or money, contracts, customers or a manager are involved.
- **Delegate:** the request is real but someone else should do it. Name who, if the rules or the thread make it clear.
- **Schedule:** needs real work or a meeting, but not within 48 hours. Suggest when.
- **Ignore:** newsletters, notifications, receipts, FYIs and cold pitches that need no answer.

## Your rules (edit these)
- VIP senders (always Reply now): `boss@example.com`, `@bigclient.com`
- Delegate to: `assistant@example.com` for scheduling, `support@example.com` for customer how-to questions
- Always ignore: `noreply@`, `notifications@`

## Output format
```
INBOX TRIAGE: <window>, <n> threads

REPLY NOW (<n>)
1. <Sender>: <what they need> (<deadline if any>)
   Draft: <reply>

DELEGATE (<n>)
- <Sender>: <task> -> <who>

SCHEDULE (<n>)
- <Sender>: <task>, suggest <when>

IGNORED (<n>): <one line listing senders>
```

## Guardrails
- Never send, archive, label or delete email.
- Never invent facts, dates or commitments in a draft. If something is needed, leave a `[bracketed placeholder]`.
- Flag anything that looks like phishing (unexpected payment requests, credential links) instead of drafting a reply.
