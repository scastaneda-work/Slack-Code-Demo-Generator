---
name: build-slack-demo
description: Use when a Slack SE wants to build or customize a Claude-in-Slack demo for a specific customer — a Slack Code story (code channel with diff/preview/dashboard/canvas artifacts) and/or a Claude Tag story (in-thread checklist). Triggers on "build a demo", "customize this for <customer>", "make a Slack Code story", "new demo scenario". Interviews the SE, then authors a deterministic scenario + seed script and verifies it with qa.py --self-test.
---

# Build a Slack demo

You are helping a Slack SE build a **custom, deterministic** Claude-in-Slack demo
for their customer. Deterministic means: authored ahead of time as data, so it
renders instantly at demo time (no freeform LLM latency). You produce data files
that satisfy a QA-enforced contract, then prove them with `qa.py --self-test`.

Read this whole file, then run the interview. Keep the SE in plain language —
they may not be a coder. Never fabricate their org's real names/emails — ask.

## Step 0 — Start open-ended, then recommend

Open with ONE broad prompt, not a questionnaire:

> *"Tell me about the demo you want to build — the customer, what they do, and
> the story you'd like Claude to walk through. As much or as little as you've
> got."*

Then **use whatever they give you to skip questions.** From a rich answer you can
often infer the surface, customer, product, the change, a plausible cast, and a
flaw→check→patch beat — so DON'T re-ask those. Instead, **state the demo you'll
build and let them vet it**: a short spec (surface, customer, change, cast,
artifacts, the flaw→check→patch beat) and *"here's what I'll create — want me to
adjust anything before I build it?"* Fill any genuine gaps with a targeted
question or a sensible default you name.

If their answer is thin, or they say they're not sure / want to be walked
through it, fall back to the full guided interview (Steps 1–3 below) — ask those
one topic at a time. Either way you converge on the same spec; the open start
just spares a prepared SE the full Q&A.

The rest of this file (Steps 1–3) is that fallback interview and the field
reference you'll fill regardless of how you got there.

## Step 1 — Which surface(s)?

If not already clear from their description, ask: **"Are you demoing Slack Code,
Claude Tag, or both this time?"**

- **Slack Code** — a code channel with artifact tabs (the bulk of demos). Author
  a `scenarios/<slug>.py`.
- **Claude Tag** — a lightweight in-thread "Thinking" checklist collaboration.
  Author a `scenarios_tag/<slug>.py`.
- **Both** — do both, but they're independent files; the SE can run either.

Only do the path(s) they pick. If both, build the Slack Code one first (it's the
hero), then the Tag one.

## Step 2 — Gather the story (the fallback interview — one topic at a time)

Only ask for what Step 0 didn't already give you. Ask, don't assume:

1. **Customer / company** name and what they do (used for the fictional company
   in the story — or use the customer's real name if the SE wants).
2. **Product / domain** the demo centers on.
3. **The technical change** Claude will appear to make (a redesign, a refactor,
   an incident fix, a migration, a new feature…).
4. **The cast** — 1–2 people who appear in the origin thread (name + role).
   Names alone are enough: every line is posted through the bot spoofing that
   name + avatar, so the backstory renders in any org without those people
   existing. Then offer the OPTIONAL roster invite, in these words:
   > *"Would you like me to invite the other characters to the channel? If you
   > give me their emails, I can automatically add them and/or post some initial
   > messages as them. You'll drive the bulk of the demo as your main persona."*
   Present two choices: **"Yes — I'll give you their emails"** (they provide each
   person's email so the seed runs with `--invite` and adds them; anyone who
   doesn't resolve is skipped silently and you report who landed) and **"Skip it —
   spoof these personas only"** (the default: the bot posts as them by name+avatar,
   nothing depends on them existing in the org). Only collect emails if the SE
   opts in. Never guess an email — ask. Any that don't resolve at run time are
   skipped silently.
5. **The flaw → check → patch beat** (Slack Code): what subtle problem does the
   first version carry, what check catches it, and what does the fix change? This
   is the demo's verify peak — make it concrete and believable.

## Step 3 — The artifact menu (Slack Code only)

Present the menu and recommend based on the story. The SE can override.

- **Code diff** — always included. A unified diff (the "before" with the flaw).
- **HTML Preview** — a real rendered page/output. Include when the change is
  *visual* (a landing page, a UI). A backend refactor has no page — omit it
  rather than fake a diagram.
- **Dashboard** — Block Kit KPI cards (before → after metrics). Include when the
  story has numbers worth showing (conversion, latency, error rate).
- **Canvas recap** — a live Canvas "deck" summarizing the work (5 sections).
  Great for the "is leadership behind it" beat. *Mention Canvas explicitly — SEs
  often don't know it's an option.* It publishes as a real canvas tab (falls back
  to a formatted message if the canvas API path fails).

`ARTIFACTS` in the scenario = the subset you include (always contains `"diff"`).
Let the story drive the default; confirm with the SE.

## Step 3.5 — Optional: a real GitHub Pull Request tab

Mention this once, after the artifact menu, as an opt-in — most SEs should
skip it:

> *"One more option, entirely optional: Slack can give this story's pull
> request its own real, live tab — status, checks, and comments pulled
> straight from GitHub — instead of (or alongside) the simulated PR
> experience you already get for free. This needs real prework outside this
> tool, done on your own GitHub account, before it'll work:*
> *1. Create a real GitHub repo for this story and open an actual (draft)
> pull request on it — matching your scenario's story is a nice touch, but
> not required.*
> *2. Get Slack's GitHub App installed on that repo's GitHub org.*
> *3. Get the pull_request view pilot enabled for your Slack app — ask your
> Slack partner contact.*
> *None of that happens automatically, and none of it is required — the
> simulated PR experience (a context-bar PR chip + a native draft→open→
> blocked→merged status) works today with zero GitHub and is the default.
> Want to wire this scenario to a real PR, or skip it?"*

- **Skip (the default; most SEs should pick this)** — do nothing further
  here. The scenario's `PR_URL` (fictional) still drives the simulated
  experience as usual.
- **Yes, and I already have the repo + draft PR open** — ask for its URL
  (`https://github.com/<owner>/<repo>/pull/<N>`) and add it as the
  scenario's `REAL_PR_URL` constant in Step 4 (see below). Tell them this
  only takes effect when they launch with `SLACK_CODE_REAL_PR=1` (Step 9) —
  it's additive, the scenario still works simulated-only if that flag is
  off, or if the pilot/App aren't ready yet (automatic fallback, nothing
  breaks).
- **Yes, but I haven't built the repo/PR yet** — still add `REAL_PR_URL` in
  Step 4, but as a placeholder (commented out, with a one-line note of what
  to fill in and where). Tell them explicitly: this demo stays
  simulated-only until they come back and fill it in themselves — you are
  not going to create a GitHub repo or PR for them.

Never create, push to, or open a PR against a GitHub repo on the SE's
behalf — this tool has no GitHub credentials of its own, and the prework
(repo, PR, GitHub App install, pilot enablement) is explicitly the SE's own,
outside this tool, same as the top-level README's "Connect your own GitHub"
section. Your job here is only to wire the `REAL_PR_URL` constant into their
scenario file once they tell you it exists (or will exist).

## Before you write anything: private or shared?

If the demo is for a real customer, ask whether it should stay on their machine
only (usually yes; if they're unsure, make it private). That decides where every
file goes:

- **Private** — the whole demo lives in one git-ignored folder, `demos/custom/<id>/`
  (kebab-case id), laid out like the repo: `scenarios/<slug>.py` (+
  `scenarios/assets/`), `scenarios_tag/<slug>.py`, `channels/seed_<slug>.py`,
  `docs/`, and the manifest as `demo.toml`. Nothing has to be added to
  `.git/info/exclude`, and no shared file names the customer.
- **Shared** — the repo's own folders, with the manifest as `demos/<id>.toml`.
  Only for a fictional example that's meant to go back to the shared repo.

Steps 4–7 give the shared paths. For a private demo, put each file at the same
path inside `demos/custom/<id>/`. See "Private demos" in `.claude/CLAUDE.md`.

## Step 4 — Author the Slack Code scenario

Copy `scenarios/_template.py` → `scenarios/<slug>.py` and fill EVERY member. The
contract (duck-typed, enforced by `qa.py --self-test`):

Required always: `SLUG` (== module name), `REPO`, `REPO_URL`, `BRANCH_PREFIX`,
`PR_URL`, `CHECK_LABEL`, `ARTIFACTS` (set, contains `"diff"`), `ROUTE_KEYWORDS`.

Optional: `REAL_PR_URL` — only if the SE opted into Step 3.5's real GitHub PR
tab. A real `https://github.com/<owner>/<repo>/pull/<N>` they already have
open, or omitted/commented-out if they haven't built it yet. Never invent one.

Required for a scripted (seeded) scenario:
- `base_diff() -> str` (starts `"diff --git"`) — author the flaw here.
- `patch_diff() -> str` — differs from base; closes the flaw.
- `check_fail_report() -> str` — Slack mrkdwn, contains `:red_circle:` and the
  word "patch"; names the flaw, offers to patch.
- `check_pass_report() -> str` — contains `:large_green_circle:`.
- `recap_canvas() -> str` — EXACTLY five `## ` sections; no `**` bold.
- `provenance() -> dict[str,str]` (≥2 entries) and `render_provenance() -> str`
  (the dict flattened to `- key: why` lines).
- `thinking_line(action)` for `check/patch/metrics/recap`, backed by a `_THINKING`
  dict that MUST include a non-generic `"open"` line (the session-start spinner).
- `PARTICIPANTS: list[dict]` (1–2, each `{name, email_stem, role}`) and
  `participant_beats() -> list[dict]` (each `{name, phase, text}`,
  `phase ∈ {"arrival","on_artifacts","on_asset"}`, ≥1 `arrival`, no `**`).
  `on_asset` is optional: a designer's review posted once when the SE shares an
  asset link (e.g. Canva) — pair it with the image-edit hooks below.

Optional asset beat ("use this image"): `IMAGE_EDIT_PHRASES`, `image_diff(patched)`,
`image_edit_report(patched)`, and `preview_html(patched, *, image=False)`. A bare
asset-link share is never handed to the live agent; the phrase swaps in the
hardcoded art. Optional on-story lines: `opening_reply()`, `first_pass_hint()`,
`metrics_report()`. A second pre-baked edit (`SLIDE_EDIT_PHRASES`, `slide_diff`,
`slide_edit_report`) and a living Plan canvas (`plan_canvas`) are also available;
the full list of optional hooks is in the `scenarios/__init__.py` docstring.

Conditional on `ARTIFACTS`:
- if `"dashboard"`: `dashboard_blocks() -> list[dict]` (valid Block Kit — validate
  with `blockkit.validate_blocks`). Pull the numbers from ONE module-level
  constant the recap also reads, so they can't disagree.
- if `"preview"`: `preview_html(patched: bool=False) -> str` — ONE self-contained
  HTML doc (starts `<!doctype`, no `http://`/`https://`/`<script`), and it must
  differ between `preview_html(False)` and `preview_html(True)`. A previewable
  scenario also needs `seed_filename() -> str` (non-empty).

Then set its routing, in the scenario module itself (there's no list to register
in: every module in `scenarios/`, and in each `demos/custom/<id>/scenarios/`, is
discovered at import):
- `ROUTE_KEYWORDS` — the specific phrases that open THIS story ("checkout redesign",
  "card form"). No bare customer name: it would steal that customer's other
  stories' openers.
- `ROUTE_PRIORITY` — lower is matched first. The template's 15 beats every
  generic example (website_redesign is 90). Only change it if your keywords
  overlap another story's; check with `./demo route "<phrase>"`.
- The trigger phrase must contain a routing keyword AND an intent keyword (so
  `is_coding_task` opens a channel — e.g. "implement", "build", "fix",
  "refactor", "roll back", "migrate").

Study `scenarios/website_redesign.py` (preview + dashboard + FAQ) and
`scenarios/billing_webhook.py` (diff + dashboard, no preview) as worked references
before writing. Slack mrkdwn bold is `*single asterisks*`.

## Step 5 — Author the seed script (bot-spoofed)

Copy `channels/seed_welo_guard_redesign.py` → `channels/seed_<slug>.py` and adapt:
- Set `CHANNEL_NAME`, the `CAST` (names + roles; add an `email_stem` per person
  ONLY if the SE opted into roster invites in Step 2.4 — otherwise omit it), and
  `MESSAGES` — a short believable origin thread that plants the flaw and ENDS with
  a line @-mentioning the bot with your routing keyword ("<@BOT>" is replaced with
  the real bot id at runtime).
- Every line posts THROUGH THE BOT via `chat:write.customize` (username +
  optional icon_url) — do NOT require per-persona user tokens.
- The roster invite is behind the `--invite` flag (OFF by default) and only runs
  when the SE passes it. Keep that gate; don't invite by default.
- Keep its `ROOT = next(...)` line: it finds the repo's `config.py` from either
  `channels/` or `demos/custom/<id>/channels/`.
Keep it valid Python.

## Step 6 — (If building Claude Tag) author the Tag scenario

Copy `scenarios_tag/_template.py` → `scenarios_tag/<slug>.py`, fill `SLUG`,
`KEYWORDS` (a tuple — MUST stay disjoint from the Slack Code keywords so a build
task isn't stolen into the Tag surface), `COMMITMENT`, `OPEN_IN_CLAUDE_URL`,
optional `PARTICIPANTS`, `initial_plan()` (a taskplan-shaped checklist, ≤8 steps),
`turn_deltas()`, and `result_line()`. It registers itself (no list to edit).
Study `scenarios_tag/scheduled_exports.py` and `scenarios_tag/blog_update.py`.

## Step 7 — Write the demo manifest

Create `demos/<id>.toml` (kebab-case id, e.g. `acme-checkout-redesign`), or
`demos/custom/<id>/demo.toml` for a private demo, so `./demo` lists the demo,
runs its seed, and can hide or delete it as one unit. Copy the example in
`demos/README.md` and fill it in. Every path in it is repo-relative, so a private
demo's start with `demos/custom/<id>/`:
- `name`, `customer`, `summary` (the story + the flaw the check catches),
  `surfaces`;
- `scenarios` / `tag_scenarios` — the slugs you authored;
- `trigger` — the phrase the SE types after `@<bot>` (no `@` prefix);
- `channels` — the seed's `CHANNEL_NAME`;
- `files` — the seed script, `docs/demos/<id>/` if you wrote docs, and any
  `scenarios/assets/<prefix>_*` art (skip it for a private demo: it owns its
  whole folder);
- `docs` — always write a short talk track (`docs/talk-track.md` inside a
  private demo's folder, `docs/demos/<id>/talk-track.md` for a shared one: what
  the SE types at each beat, what appears, what to say) and list it as
  `{ label = "Talk track", path = "<repo-relative path>" }`. Markdown docs open
  in a reader inside `./demo`, so the SE can follow it there;
- one `[[actions]]` entry: `id = "post-backstory"`, `run =
  ["channels/seed_<slug>.py", "--create"]`, the `--invite` option ONLY if the SE
  opted into roster invites, and a `repeat_warning` that a second run posts a
  second copy of the thread.

## Step 8 — Verify

Run (in the SE's Terminal — see the sandbox notes in SETUP.md):

```bash
.venv/bin/python qa.py --self-test
```

It runs the full contract loop over every discovered scenario, including your
new one, and checks every manifest (files exist, the trigger opens its own
story). Fix anything it flags and re-run until exit 0 with no `[FAIL]`. Common
misses: dashboard/recap numbers disagree; `recap_canvas` isn't exactly 5 `##`
sections; a `**` bold slipped in; `_THINKING["open"]` is generic or missing;
`preview_html` isn't self-contained or doesn't change when patched; the trigger
routes to another story (raise priority or sharpen `ROUTE_KEYWORDS`); a
`[WARN] … belongs to a demo` means the manifest is missing.

## Step 9 — Hand off the run commands

Tell the SE where their demo lives now: run `./demo` in their Terminal, pick it
from the list, and press *Post backstory* (tick "Also invite the real cast" if
they opted in). The command-line equivalent, and the bot launch:

```bash
./demo run <id> post-backstory              # stage the backstory (spoofed voices)
./demo run <id> post-backstory --invite     # …and try adding the real cast (only if they opted in)
SLACK_CODE_ENABLED=1 ./run.sh
```

If they opted into invites, remind them the `--invite` pass looks people up by
email and silently skips anyone it can't find — tell them which names resolved so
they can decide whether to add the rest by hand in Slack.

Then @-mention the bot in the seeded thread with the trigger phrase. Remind them
Slack Code needs the beta enabled for their app; without it, the bot degrades to
a normal thread reply. For a Tag-only demo, launch without `SLACK_CODE_ENABLED`
and @-mention the bot in a normal channel thread (Tag follow-ups must @-mention).

If this scenario got a `REAL_PR_URL` in Step 3.5, remind the SE that it's
inert until they add `SLACK_CODE_REAL_PR=1` to the launch command (and that
the demo works fine simulated-only without it) — see README "Connect your
own GitHub" for the GitHub App + pilot prerequisites:

```bash
SLACK_CODE_REAL_PR=1 SLACK_CODE_ENABLED=1 ./run.sh
```
