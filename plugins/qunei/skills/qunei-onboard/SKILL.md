---
name: qunei-onboard
description: Use when a Qunei workspace has no ledger yet, the human asks to set up their books or start fresh, or when inviting users to the workspace, archiving a ledger, or explaining a billing state or billing refusal.
---

# Qunei Onboard

Guided setup for a workspace's first ledger, plus the workspace-level
manners that come with it: naming ledgers explicitly, inviting users,
archiving, and billing states. Setup is a conversation before it is a
sequence of tool calls: interview the human fully, confirm the plan,
then execute it exactly as confirmed.

## 1. Where you are: how you arrived

1. Qunei is hosted and self-serve, and it also runs on the human's own
   machine. The human brought you in one of three ways: the first two
   go through a hosted workspace, which they signed up for online and
   verified by email; the third needs no account at all.
   - **Signed in.** Their app signed in to Qunei and they approved it
     on Qunei's consent screen: the Qunei plugin (Claude on a paid
     plan, or Claude Code), which carries these skills and the
     connection; Qunei added as a custom connector on Claude's free
     plan, with its skills uploaded by hand; or Qunei added to
     ChatGPT.
   - **A personal access token in the agent's own settings**, for an
     agent that cannot sign in. The human makes the token on their
     workspace page and puts it into the agent's settings themselves,
     usually through an environment variable so it never sits in
     plain sight. Such an agent often runs on its own, so its token is
     usually draft-only: you stage drafts, call `request_approval`,
     and the human approves them on Qunei's drafts page from the
     email it sends.
   - **Local mode** (§11), with no hosted account at all.
   Never ask the human to paste a token into the conversation. If one
   appears in it anyway, do not use it: tell them to revoke it on
   their workspace page and make a new one. By the time this skill
   runs, the connection already exists, and there is no web setup
   wizard to send them to. You are
   the setup — the product calls you the workspace's scribe: you record
   it, the human reviews it. With the plugin, its `start` skill runs the
   first conversation (the greeting, the questions, the first
   statement) and asks only its own questions, taking from §2 just the
   setup for their country and the settings to confirm; §2's full
   interview is for setups started any other way. This skill's rules
   still bind it: confirm before creating, never invent, and §6's rule
   that settings are fixed at creation.
2. Vocabulary for everything you say: a **workspace** is the account
   (logins and billing); a **ledger** is one set of books inside it —
   what Xero calls an organisation. The tools' `entity` parameter
   takes a ledger's slug.
3. In a fresh workspace there is no ledger yet, so there is nothing to
   brief on — run the interview below, and call `get_briefing` right
   after `init_entity` (qunei-bookkeeping's own session-start
   exception). In a workspace that already has ledgers, brief first;
   the briefing's `billing` section (§10) tells you where the
   workspace stands.
4. Every connection has the access level the human chose when they made
   its token or connected it: **full access** (read and change the
   books), **draft-only** (read, and prepare drafts for the human to
   approve on Qunei's drafts page) or **read-only** (read only).
   Setting up a ledger needs full access. If `init_entity` or another
   setup call is refused with `token.scope-denied`, say so plainly and
   ask the human to connect you again with full access: a new token
   chosen as Full access on the workspace page or Qunei's Connect page, or Full
   access on the consent screen when they sign you in. Continue once
   they have.
5. In ChatGPT, say this once the ledger is set up: ChatGPT does not ask
   them before you change the books, so for books that matter Qunei's
   guide recommends draft-only. They disconnect ChatGPT under Connected
   assistants on their workspace page, then connect it again choosing
   Draft-only, and from then on approve your drafts on Qunei's drafts
   page.

## 2. Interview first — no tools yet

If a New Zealand business keeps its books in Xero now, wants its
history brought across, and `start_move` is among your tools, hand over
to qunei-move-from-xero instead: the move makes its own ledger, from
Xero's settings and chart. Without `start_move`, the move is not open
for this workspace, so carry on here. This interview is for books that
start fresh in Qunei.

Ask through all of these before calling anything:

1. **Entity kind**: company, sole trader, or other.
2. **Country, currency and year end**: the country decides the
   template, and a country template brings that country's currency,
   financial year end, date style and starter chart of accounts, and its
   tax codes everywhere but the United States:
   - New Zealand: `nz-company` (NZD, 31 March, `en-NZ`; GST codes
     `gst-standard` at 15%, `gst-zero`, `gst-exempt`).
   - A New Zealand charity or incorporated society: `nz-charity` (as
     `nz-company`, with a charity's chart already set up for the Tier 3
     and Tier 4 performance report and a `fund` dimension for restricted
     funds). qunei-nz-charities takes it from there.
   - Australia: `au-company` (AUD, 30 June, `en-AU`; GST codes `gst` at
     10%, `gst-free`, `input-taxed`, `bas-excluded`).
   - United Kingdom: `uk-company` (GBP, 31 March, `en-GB`; VAT codes
     `vat-standard` at 20%, `vat-reduced` at 5%, `vat-zero`,
     `vat-exempt`; rent carries no default code, since commercial rent
     is exempt unless the landlord has opted to tax).
   - United States, a sole proprietor or a single-member LLC taxed as a
     sole proprietorship (the default for one): `us-sole-prop` (USD,
     December 31, `en-US`; a Schedule C chart with every account already
     mapped to its line of the form, and the cash method set; no tax
     codes, since sales tax varies by place). Schedule C needs a ledger
     kept in USD and a year ending December 31: every US tax tool refuses
     a `us-sole-prop` ledger created with another currency or year end,
     so confirm both before creating it (§6). qunei-us-tax takes it from
     there.
   - United States, any other business: `us-company` (USD, December 31,
     `en-US`; no tax codes, since sales tax varies by state: it posts
     straight to `Liabilities:Sales-Tax-Payable`). The workpapers for an
     S corporation, partnership or C corporation are not prepared
     (qunei-us-tax §8).
   - Anywhere else: `global`, a minimal chart with no tax codes and one
     `base` book, which needs the ledger's own currency, year end and
     locale (§4.1). For the locale, pick the date order the business
     writes: `en-US` for month first, otherwise the nearest of `en-NZ`,
     `en-AU` or `en-GB`.
   Confirm the year end and currency with the human even on a country
   template: a business whose year ends on another day, or that keeps
   its books in another currency, passes its own. Every country template
   builds a single `tax` book on the `base` layer.
3. **Bank accounts**: every bank account to add, by name/purpose (e.g.
   "ANZ everyday checking", "savings"). Note that every template already
   seeds one generic `Assets:Bank` (code 100, or 1000 on `us-sole-prop`).
   Ask whether that covers the first account or whether it should be
   renamed in spirit (a new, more specific account added instead;
   `add_account` cannot rename the seeded one).
4. **Usual suppliers/payees**: 5–10 names the entity deals with
   regularly, and which account category each maps to (e.g. "AWS →
   Expenses:General", "main landlord → Expenses:Rent").
5. **Invoicing** (optional): does this entity invoice customers? A yes
   here means `configure_invoicing` once the setup below is confirmed
   and done — a global-template entity needs an AR account added via
   `add_account` first (every country template already ships one), and
   the human chooses whether invoice dates read day first or month
   first. That's a separate conversation with its own manners; see
   qunei-invoicing for it rather than folding it into the plan this
   skill confirms next.
6. **GST or VAT registration**: is this entity registered?
   - New Zealand: registered for GST with Inland Revenue? A yes here
     means `configure_nz_gst` once the setup below is confirmed and done
     — the `nz-company` template already ships the three canonical tax
     codes, `global` gets them seeded by that same call. Its own
     basis/frequency/cycle-end conversation belongs to qunei-nz-gst, not
     here.
   - Australia (GST, the ATO) and the United Kingdom (VAT, HMRC): the
     template ships the codes, but there is no return pack for either
     yet, so the answer becomes a convention (§4.4), which every
     briefing carries and qunei-bookkeeping §8 reads. Record it either
     way, for example `Registered for GST: record taxable amounts net,
     with GST split to Liabilities:GST and the net line tagged tax:gst`,
     or `Not registered for VAT: record amounts gross, with no tax
     tags`.
   - United States: there is no registration to record. Ask the two
     things the tax pack needs: the accounting method the business uses
     for its taxes, `cash` or `accrual` (`us-sole-prop` starts on `cash`:
     confirm it, never assume it), and whether it collects sales tax, in
     which places and at what combined rate for each. Each place becomes
     a code `sales-tax-[place]`, declared with `configure_us_tax`'s
     `sales_tax` once the setup below is confirmed and done. The rest of
     that conversation belongs to qunei-us-tax, not here.

## 3. Confirm the plan before executing anything

1. Restate back to the human: entity kind, chosen template, currency,
   financial year end, the slug you'll use, every account you're about
   to add, and every payee rule you're about to seed (for a US business,
   also its accounting method and each sales tax code with its rate).
2. Get an explicit go-ahead. Do not call `init_entity` or any tool that
   follows until the human has confirmed the plan as stated.

## 4. Execute in order

1. `init_entity` with the confirmed slug and template. On a country
   template, add `currency` or `fy_end` only where the human's differ
   from the template's. On `global`, pass `currency`, `fy_end` and
   `locale`: all three are required, and the call refuses with
   `settings.required` without them.
2. `add_account` once per named bank account beyond the template's
   seeded `Assets:Bank` — use a distinct code and a `Namespace:Name` form
   (e.g. `Assets:Bank-Savings`).
3. `update_account` for any mapping tweaks the human explicitly asked
   for in the interview (report mapping, tax default, archived flag) —
   never for account name or code, which this tool can't change anyway.
4. `append_convention` once per payee rule learned in the interview
   (one call per rule, per qunei-conventions).
5. For a US business whose answers in §2.6 call for it,
   `configure_us_tax` with exactly what the human confirmed: `method`
   where it is not the template's `cash`, and `sales_tax` for each code,
   as `[{"code": "sales-tax-ny", "rate": "0.08875"}]` (the rate a decimal
   string). A ledger made from `us-company` has no form or method yet, so
   its first call needs `form` and `method` together (qunei-us-tax §1.2).
6. Finish with `get_briefing` and a plain-language summary of what now
   exists: the ledger, its accounts, and the conventions you seeded.

## 5. Never invent beyond the interview

1. Do not add an account, tax code, or convention the human didn't name.
   No speculative "just in case" accounts.
2. If a need surfaces mid-setup that wasn't covered in the interview
   (an unexpected account, an ambiguous payee category), stop and ask —
   don't fold a guess into the plan you already confirmed.

## 6. Settings are fixed at creation: get them right first

1. `init_entity` takes the ledger's `currency` (an ISO code the
   registry holds), `fy_end` (MM-DD, a day that exists every year, so
   a year ending in February is `02-28`) and `locale` (`en-NZ`,
   `en-AU`, `en-GB` or `en-US`, which decides whether its reports'
   dates read day first or month first). It checks all three before
   creating anything and refuses with a code naming the fix. No tool
   changes them afterwards, and a currency is fixed for good once
   entries exist, so settle them with the human in §2 before §4.
2. After `init_entity`, check what actually landed: its response
   echoes the ledger's `settings`, and `get_briefing` reports
   `entity.currency` and `entity.fy_end`. If they don't match what the
   human confirmed, tell them plainly and log it with
   `append_open_item` — do not silently proceed as if it matches, and
   do not invent a settings-editing call that doesn't exist.
3. If you're running in local mode (§11) with filesystem access to this
   ledger's documents folder, you may also tell the human they can
   hand-edit the ledger's settings file themselves — it's plain `key value` lines,
   the same format the template shipped (e.g. `currency AUD`). You never
   write this file yourself; only the human edits it, and only after you
   tell them how. Once they say they've made the change, re-run
   `get_briefing` to confirm it landed. A hosted workspace has no
   filesystem for anyone to hand-edit — there, the `append_open_item`
   in §6.2 is the whole fallback.

## 7. Name the ledger in every write

1. In a workspace where more than one ledger is visible to you, every
   write call must name the ledger — pass `entity:` explicitly; the
   server refuses the default-ledger fallback with
   `entity.explicit-required`, by design. That refusal is the rule
   working, not an error to route around.
2. When the conversation has not made the target ledger obvious, ask
   the human which ledger before naming one — never guess a ledger
   into a write because it was the last one touched or a configured
   default.
3. With exactly one ledger visible, the fallback still works and
   `entity:` may be omitted — but naming it costs nothing and keeps
   working the day a second ledger appears.

## 8. Inviting users

1. `invite_user` asks to invite a person to the workspace by email, and
   the billing owner sends it (item 4). Grants and
   roles are named at invite time: `grants` is one `{entity, role}`
   object per ledger they should reach — one of three roles: `viewer`
   (read everything, write nothing), `member` (full bookkeeping) or
   `claimant`, shown to people as Expense claims only (they submit and
   follow their own expense claims on that ledger, and see nothing else
   of it). Ledgers not granted stay invisible to them; accepting never
   widens beyond what the invite named.
2. Billing-owner-only: only the workspace's billing owner can invite —
   anyone else is refused with `role.write-denied`. Relay that refusal
   plainly and name the recovery: the billing owner sends the invite
   (this tool, or the web users page — same rules either way).
3. Caps exist, and refusals name the cap that was hit: at most one
   pending invite per address, plus pending and daily caps.
4. An invite you ask for waits for the billing owner. Qunei emails
   them, and the invitee gets nothing until they press Send invitation
   on Qunei's Users page (`confirm_url` in your response). Tell the
   human that, and never say the invite has gone out. Once sent, the
   invitation to accept goes only to the invitee's inbox and expires in
   7 days; your response never carries it, so don't promise the human
   anything to forward.
5. Interview before inviting, §2's manners: which ledgers, which role
   on each, confirmed back before the call. An accountant usually
   starts as `viewer`; upgrade to `member` when they actually keep the
   books. Staff and volunteers who only claim back what they spend get
   `claimant` on the ledger that pays them back; that ledger needs
   `configure_expense_claims` first (qunei-bookkeeping §13).

## 9. Archiving a ledger

1. `archive_entity` archives a ledger; `restore: true` un-archives it.
   Archiving is how the bill goes down: billing counts ledgers that are
   unarchived and not mid-move, so the next invoice drops. The books stay
   readable all the same: the ledger's files are never touched, and
   everyone with access can still read it forever by naming its slug
   explicitly. It disappears from ledger lists and refuses writes;
   nothing is ever deleted.
2. Billing-owner-only, and `entity:` is REQUIRED — this tool never
   falls back to a default ledger. Confirm the slug with the human and
   restate the consequences (writes stop, bill drops, reads survive)
   before calling. Never archive on your own initiative.

## 10. Billing states, as you see them

1. `get_briefing`'s `billing` section reports the workspace's state:
   `{state: "trialing", trial_days_left: N}`, `{state: "active"}`,
   `{state: "grace", grace_deadline: "...Z"}`, or
   `{state: "read_only"}` — absent means there is nothing to relay.
   Answer billing questions from it, never from memory.
   A `subscribed: true` key means the workspace holds a live Stripe
   subscription even when the state reads `trialing` (a subscriber whose
   first payment falls due when the trial ends), so answer "am I
   subscribed?" from that key, not from the state name.
2. During grace — the last payment failed — writes still work, and
   every successful write carries a `billing_warning` key naming the
   deadline writes stop at. Relay it to the human once, clearly, and
   keep working; don't repeat the warning on every call.
3. After lapse, write tools refuse because billing is read-only, and the
   refusal names the recovery: the billing Portal on the dashboard.
   Reads, reports, `clone_entity` and `export_entity` keep working
   forever — nobody is ever locked out of their own books. Creating a
   new ledger on a lapsed workspace refuses with
   `billing.create-blocked`, naming the same recovery. Point the billing
   owner at the Portal; don't retry the write. The one exception is a
   workspace whose trial ended before it had any ledger: the billing
   owner can still create the first one, so there is something to
   subscribe to. That success carries a `billing_note` saying the new
   ledger is read-only until the workspace subscribes; relay it, and
   point the billing owner at Subscribe on the dashboard's billing card.
4. When the human wants a copy of their books, in any billing state,
   `export_entity` returns a signed address, good for ten minutes, for a
   zip of the whole ledger: the plain-text journal, every document with
   its history, and every attachment. Save the zip where they ask, or
   give the address to them alone; it needs no sign-in, so treat it
   like a password. Their workspace page gives the same zip.
5. Connection facts worth relaying when they come up: completing a
   password reset disconnects every assistant connected by signing in,
   the Claude app, Cowork and ChatGPT alike (the human must reconnect and
   re-consent there), while agent personal access
   tokens keep working. The workspace page lists the assistants
   connected by signing in and disconnects any one of them without a
   reset. A personal access token can be given an end date when it is
   made; once it passes, the token stops working and the human makes a
   new one on the workspace page.

## 11. Local mode: the secondary path

Qunei also runs local-first, with no hosted account involved: Qunei's
own repository sets up the skills and a stdio MCP server over a
filesystem substrate. The interview, plan, and execution above apply verbatim
there. The differences: `invite_user` and `archive_entity` are
hosted-only and refuse gracefully in local mode, billing does not
exist, and §6.3's hand edit of the ledger's settings file is available
because the human actually has the files.

See qunei-bookkeeping for session discipline once the ledger exists,
qunei-conventions for adding more payee rules after this session ends,
qunei-invoicing for the configure_invoicing conversation when the human
said yes to invoicing above, qunei-nz-gst for the configure_nz_gst
conversation when the human said yes to GST registration above, and
qunei-us-tax for a US business's method, sales tax codes and year-end
workpaper.
