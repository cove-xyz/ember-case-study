# Ember

Say a letter out loud and it arrives at a friend's house on paper, set in a typeface you picked. Live at [embermail.xyz](https://embermail.xyz).

> Case study. The code is private; this repo describes the work.

## The problem

Writing a real letter takes an evening: drafting, rewriting, finding an envelope, finding a stamp. Most people who would like to send one never do. A voicemail takes thirty seconds but nobody keeps it.

Ember sits between the two. You talk, and the words become a letter that someone can hold, keep in a drawer and answer.

The hard part is not the transcription. It is everything that happens after: money moves before a letter is printed, a printer posts it days later, tracking arrives late or never, and the person on the other end may have no account at all. Each of those steps can fail on its own, and each failure costs either the sender's money or the recipient's letter.

## What I built

- **Dictation.** Record in the app, pause and resume, start over. Speech goes to a hosted Whisper model, or a self-hosted one for local development.
- **Light cleanup by an LLM.** Filler words, false starts, punctuation, paragraphs. It never adds or changes content. The writer sees a diff and can turn cleanup off per letter, which keeps that letter away from any AI provider.
- **Typography.** Eight typefaces, including handwritten ones, and ink colours. The printed letter is rendered from the same settings the screen shows.
- **Three channels per recipient.** In the app, by email, or as paper mail through a print-and-mail API (US and Canada). One letter can go to up to 25 people, each by a different route.
- **Threads.** Every letter in both directions sits in one thread per friend.
- **Payments.** Digital delivery is free. Paper is a flat price per letter per recipient, card saved on first send and charged off-session after that. Stripe for payments.
- **Companion emails for paper.** The recipient gets a "a letter is on its way" note with no letter text in it, and the full letter by email only after the paper has arrived.
- **Write-back.** Anyone who receives a letter can reply by email or on the letter's web page with no account. Signing up later opens their account with the other side of the correspondence already there: a contact for the writer, the thread, and the letters that have reached them.
- **Posted replies.** A recipient can choose to answer on paper, paying for their own stamp through a one-off checkout. The reply is printed and posted to the original writer's return address, which the replier never sees.
- **Contact import** from a spreadsheet in the shape people already keep it: name, an envelope-style address in one cell, email.

## Architecture

```mermaid
flowchart LR
  subgraph Client
    APP[Cross-platform app<br/>iOS / Android / web]
    SITE[Static landing page]
  end

  subgraph API service
    HTTP[HTTP API + shared schemas]
    WH[Webhook receivers<br/>payments, print, email]
    PUB[Public letter pages<br/>reply without an account]
  end

  subgraph Workers
    Q[(Job queue in Postgres)]
    TR[Transcribe + clean up]
    DISP[Dispatch<br/>render PDF, call printer]
    COMP[Companion email release]
    SWEEP[Hourly stuck-state sweep]
  end

  DB[(Postgres)]
  STORE[(Object storage<br/>audio, archival PDFs)]

  subgraph Providers behind interfaces
    STT[Speech-to-text]
    LLM[Cleanup model]
    PAY[Payments]
    PRINT[Print-and-mail API]
    MAIL[Transactional email]
  end

  APP --> HTTP
  HTTP --> DB
  HTTP --> Q
  Q --> TR --> STT
  TR --> LLM
  Q --> DISP --> PRINT
  DISP --> STORE
  Q --> COMP --> MAIL
  HTTP --> PAY
  PAY --> WH
  PRINT --> WH
  MAIL --> WH
  WH --> DB
  SWEEP --> DB
```

A TypeScript monorepo: one API (HTTP, webhooks and the job runner), one app source tree that builds for iOS, Android and web, and shared packages for the database schema, request/response schemas and provider clients.

Two rules hold the shape together. Every external service sits behind an interface with a mock, so a clean checkout with no keys runs the real dispatch path end to end: canned transcripts, rule-based cleanup, a local outbox for email, a real rendered PDF, and a fake printer that walks through tracking states. And one set of schemas defines every request and response, so client/server drift is a type error rather than a bug report.

## Engineering decisions worth noting

- **A fixed order: verify, quote, charge, render, dispatch.** Every postal address is verified before a price is shown. An address that cannot be verified is never charged for, and a send is refused if the total moved between the confirm screen and the tap. A dispatch that fails refunds that one recipient's share automatically.

- **Idempotency is claimed in the database, not hoped for.** Before any provider call, a row keyed on the delivery's idempotency key is inserted under a unique index. Two workers racing the same letter cannot both reach the printer; the loser reads the winner's result. Refunds reserve the refundable amount in SQL with a clamp, so two concurrent failures cannot each refund the full share.

- **"Held" is recoverable, "posted" is not.** A provider timeout between creating a payment row and confirming the charge used to leave a state where the letter could be posted against a charge nobody confirmed, and then could not be refunded. Anything short of a confirmed charge now holds the letter. A separate hourly sweep looks for rows that no code path will ever revisit (exhausted retries, payments with no deliveries, holds that have gone stale) and reports them once per kind, so a single incident does not bury the next one.

- **Charge for the pages that actually print.** The page count used for pricing came from arithmetic scaled off one reference typeface, and nothing had compared it to a real render. Measured against the press, the handwritten faces were quoted for up to about half again as many pages as printed. No one was overcharged in production, but it was live. Each face now carries a measured budget, rounded in the sender's favour, and a verification script renders every face at several lengths and paragraph shapes and fails if any quote exceeds the print. A calibration mode searches for the values.

- **Readiness reviews before real money.** Two structured review passes over the whole system (52 findings in total, each triaged) moved it from "works in demo" to launchable: error reporting in production, security headers on every host, print margins, email notifications, an invite route, and every "stop" finding closed and re-verified. A separate hardening pass covered the places where a mistake costs money, mail or someone's letters, each with a test named for the behaviour.

- **The cleanup model is chosen by fidelity, and failure falls back to the writer's words.** A small bake-off on a deliberately messy dictation picked the model that kept every clause; the cheaper ones merged paragraphs or dropped a phrase, which is the one failure the prompt exists to prevent. An empty, unparseable or oddly resized answer, or a spent budget cap, ships the verbatim text instead of blocking a letter. A live call found that one request parameter made every call fail on that model's hosts; a test now pins its absence.

- **The envelope is not spoiled.** The emailed copy of a paper letter is released by whichever comes first: the carrier saying "delivered", the printer's own arrival estimate plus two days, or the letter coming back undeliverable. Tracking alone is not enough, because some mail is never scanned. Write-back follows the same rule: paper appears in the recipient's app thread only once it has arrived.

- **Posted replies: the account holder never pays for someone else's letter.** The first version billed the original writer; it was reworked so the person answering pays, or the reply arrives digitally after a timeout. A payment is believed only when the payment provider confirms it (webhook, return page readback, or an expiry sweep), never from a return URL. A late payment or a printer failure refunds. Paper replies also require the sender to match the contact and pass email authentication checks, because they now cost money.

- **Webhooks fail closed, but not forever.** The print provider's webhook was being rejected because its timestamp unit is undocumented and its retries resend the original timestamp, so one failure could never be retried into success, and the provider eventually disabled the endpoint. Letters quietly stopped moving past "dispatched". The fix accepts any timestamp unit within a window wide enough for the provider's retries, and every refusal is now logged and reported with its reason.

- **No open relay.** The sign-in endpoint answers identically for any address, so it cannot be used to discover accounts. The invite gate decision runs after the token is minted and rate limits are spent, so timing and response are unchanged and an unlisted address simply gets no mail.

## Outcome

- Live on the web at embermail.xyz, invite-only, with real payments and real paper mail. The first real batch of a dozen paper letters all dispatched on the first attempt.
- Write-back is live: recipients of paper and email letters can reply and claim an account that already holds their side of the correspondence.
- Posted replies are built behind a per-account setting, off by default.
- Deploys run from the main branch only, after CI passes.
- 28 test files across unit, integration (real API against a real Postgres), provider contract and browser end-to-end tests, plus the page-count verifier for print pricing.

## Stack

- TypeScript throughout, pnpm monorepo
- API: Hono, a Postgres-backed job queue, Drizzle ORM, zod schemas shared with the client
- App: Expo / React Native (iOS, Android and web from one source tree)
- PDF rendering: headless Chromium, with a dependency-free fallback renderer
- Speech-to-text: Whisper (hosted, or whisper.cpp locally); cleanup by a small Claude model via a model router
- Stripe for payments, a print-and-mail API, a transactional email provider, error reporting
- Postgres, containerised deploy on a PaaS, Caddy for the static site
- Vitest and Playwright
