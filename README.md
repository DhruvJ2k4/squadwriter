<p><img src=".github/readme/banner.svg" width="100%" alt="squadwriter, with lines of its own code being added and removed"></p>

A shared editor for the long instructions you give an AI. My team at work writes these prompts together, so this keeps every version, shows exactly which words changed, and lets people suggest edits without overwriting each other.

[How it works](#how-it-works) &nbsp; [Run it](#run-it) &nbsp; [What's missing](#what-it-cant-do-yet)

**June 2026: internal tool.** The code is public. Sign-in is limited to my team's email addresses until you change one line.

<p><img src=".github/readme/editor.jpg" width="100%" alt="The editor, with a prompt split into stages"></p>

<p><sub>The real editor, filled with a sample prompt.</sub></p>

## What makes it different from a shared document

| In a shared document | Here |
|---|---|
| Anyone can change anything | Only the owner edits. Everyone else comments or suggests, and the owner accepts or rejects |
| History is one long list | Save a version when it matters, then compare any two side by side, word by word |
| Everyone types into the same copy | In a live session each person works on their own copy, and the owner merges them line by line at the end |
| Text is just text | It knows about stages, variables and JSON settings, and counts tokens as you type |

<p><img src=".github/readme/compare.jpg" width="100%" alt="Two versions of a prompt side by side, with the changed words marked"></p>

<p><sub>Comparing two versions of the same sample prompt.</sub></p>

## How it works

It's a web app that talks straight to a Postgres database on Supabase. There's no server of mine in between, so the rules about who may change what live in the database itself. Even someone who skips the app and calls the database directly can't edit a prompt they don't own.

| Read first | What's in it |
|---|---|
| [`supabase/migrations/0001_init.sql`](supabase/migrations/0001_init.sql) | Every table, and the rule for who can read or change each one |
| [`src/lib/diff.ts`](src/lib/diff.ts) | Turns two versions into the lines and words that changed |
| [`src/components/session/MergeView.tsx`](src/components/session/MergeView.tsx) | Merging several people's copies into one |

The full plan came first, in [`BUILD_SPEC.md`](BUILD_SPEC.md). It was built from that in 13 stages.

## Run it

You need Node and a free [Supabase](https://supabase.com/) project.

```bash
git clone https://github.com/DhruvJ2k4/squadwriter.git
cd squadwriter
npm install
cp .env.example .env.local     # add your Supabase address and public key
npm run dev
```

1. Run the five files in [`supabase/migrations`](supabase/migrations) in your Supabase SQL editor, in order.
2. Put your own email domain in [`src/lib/config.ts`](src/lib/config.ts). Otherwise nobody at your address can sign in.
3. Open the address Vite prints, register, and create a project.

`npm run build` checks the types and builds the site. It's a plain static site, so any host works.

## What it can't do yet

- There are no automated tests.
- Two people can't type in the same copy at the same moment. That's on purpose, but it's not for everyone.
- It stores and compares prompts. It doesn't run them. For that, see [bot-conversation-lab](https://github.com/DhruvJ2k4/bot-conversation-lab).

There's no licence file yet, so please ask before you reuse any of it.

---

More by dhruv: [bot-conversation-lab](https://github.com/DhruvJ2k4/bot-conversation-lab) tests a prompt by letting two bots talk, and [KnowledgeGraph-RAG](https://github.com/DhruvJ2k4/KnowledgeGraph-RAG) answers questions about your PDFs.
