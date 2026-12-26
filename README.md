# SquadWriter

<a href="https://dhruvj2k4.github.io/#print-squadwriter"><img align="left" width="148" src=".github/readme/squadwriter.png" alt="An annotated draft with a red pencil"></a>

Three teammates can each have a good edit for the same line. I built SquadWriter to let them draft independently, review the differences and put the final merge in one person’s hands.

[Why I gave the final decision to one person](https://dhruvj2k4.github.io/#print-squadwriter) · [Try reviewing two versions](https://dhruvj2k4.github.io/work/squadwriter/)

<br clear="left">

[![An example revision to the rule for answering a pricing question](.github/readme/diff.svg)](https://dhruvj2k4.github.io/work/squadwriter/)

[Read the merge logic](src/components/session/MergeView.tsx) · [Set up a workspace](#run-it)

The sample is public. The hosted workspace uses team email sign-in.

## Who can change what?

| Decision | SquadWriter |
|---|---|
| Who owns the draft? | Only the owner edits. Everyone else comments or suggests, and the owner accepts or rejects |
| Which changes matter? | Save a version when it matters, then compare any two side by side, word by word |
| How do parallel edits work? | In a live session each person works on their own copy, and the owner merges them line by line at the end |
| What does the editor understand? | It knows about stages, variables and JSON settings, and counts tokens as you type |

<p><img src=".github/readme/compare.jpg" width="100%" alt="Two versions of a prompt side by side, with the changed words marked"></p>

<p><sub>Comparing two versions of the same sample prompt.</sub></p>

## Where the rules live

The React client talks directly to Supabase. Postgres row-level security policies define access, so the owner and reviewer roles are enforced at the database boundary.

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
npm ci --legacy-peer-deps
cp .env.example .env.local     # add your Supabase address and public key
npm run dev
```

1. Run the five files in [`supabase/migrations`](supabase/migrations) in your Supabase SQL editor, in order.
2. Put your own email domain in [`src/lib/config.ts`](src/lib/config.ts). Otherwise nobody at your address can sign in.
3. Open the address Vite prints, register, and create a project.

`npm run build` checks the types and builds the site. It's a plain static site, so any host works.

## Review checklist

Use two accounts in a test workspace. Have a reviewer suggest an edit, verify that the original remains intact and accept the proposal as the owner. Compare the resulting version to the previous one.

Live sessions use a separate copy per participant. SquadWriter handles authoring and version history. [Conversation Lab](https://github.com/DhruvJ2k4/bot-conversation-lab) is a separate project for reviewing assistant behavior.

Please ask before reusing this code.
