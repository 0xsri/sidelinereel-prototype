# SidelineReel: What We Build Next

**Video walkthrough:** https://www.loom.com/share/71768aa8443a4cc1bdd0b97989c5d267

**Live prototype:** https://sidelinereel-prototype-chi.vercel.app

**Candidate:** Sri Pardhiv Uppalury · sripardhiv.work@gmail.com · [GitHub](https://github.com/0xsri) · [LinkedIn](https://www.linkedin.com/in/u-sri-pardhiv)

Prepared for the Product Manager assessment at Ajaia ([https://ajaia.ai](https://ajaia.ai))

---

## Task 1: The Roadmap Call

### TL;DR
**Build next: Roster Tagging Confidence Check.** Stop sending clips of the wrong kid when jersey numbers look alike (4/14, 1/11, swapped digits). Hold ambiguous clips for a quick coach check instead of guessing, and give parents a one-tap "Not my kid" fix.

**Not next: livestreaming.** Instead, give Ridgeline a concrete answer before signups open: a dated decision on livestreaming, plus the accuracy fix shipped to their families first.

### Every signal, weighed
| # | Signal | What it says | How reliable | What it means |
|---|---|---|---|---|
| 1 | Carla (Ridgeline) email | Wants livestreaming before signups in 6 weeks. Also says highlight reels drove **half her parents' renewals**. | One customer, but high value. A request, not evidence of user need. | The core product (reels) is what she values. Livestreaming is a board ask for new scope. |
| 2a | Parent survey (n=210) | 58% want more editing (trim, music). | Stated preference | Conflicts with 2b, so trust behaviour over stated preference. |
| 2b | Usage data (90 days) | Auto-recap Share used in **90%** of recaps. Editor opened by **6%**, and **<1%** of those finish an edit. | Revealed behaviour across all accounts | Parents value automatic, done-for-them reels. The editor is not the bottleneck. The automatic output has to be right. |
| 3 | Support tickets | **3 of 5 tickets: wrong kid in reel, all with look-alike numbers** (14→4, swapped digits, 1→11), across **3 clubs including Ridgeline**. One app-icon ask, one watermark bug. | Small sample, but an identical pattern across independent clubs | A systemic roster-tagging failure, not a one-off. It harms trust (a disappointed kid), and it is also a privacy issue: another child's footage goes to the wrong family. |
| 4 | Sales Slack | $180k account, highest-risk renewal. Needs a concrete answer, not "we hear you". | Real commercial risk | Handle it with a concrete, honest commitment. That is not the same as building livestreaming in 6 weeks. |
| 5 | Product health | "92% share rate" only counts **opened** reels. About **30% are never opened**, partly because of late-night notifications and **wrong-kid thumbnails**. | The headline metric is misleading | The real share rate across generated reels is about **64%** (92% × 70%). Tagging errors pull this number down directly. |

### Why tagging accuracy wins
- **Three sources point to the same problem:** support tickets (3 clubs), the analytics note (wrong-kid thumbnails behind unopened reels), and the usage data (value lives in the *automatic* reel, so accuracy is the product).
- **It protects the Ridgeline renewal better than livestreaming would.** Carla's renewals came from reels, and her own parents are filing wrong-kid tickets. Fixing that in 6 weeks is achievable. Livestreaming is not.
- **It's the core promise of the product.** Every wrong clip breaks it, and it lands on a child.
- **It's well scoped:** the confusion pattern is predictable (substring and digit-swap numbers on the same roster), so we can detect it before a reel is sent.

### Ranked roadmap
| Rank | Item | Why this position | Size |
|---|---|---|---|
| **1** | **Roster Tagging Confidence Check**: hold look-alike or low-confidence tags for coach review, add a parent "Not my kid" fix, pick thumbnails only from confirmed clips | Strongest evidence (tickets + analytics + usage). Protects trust, privacy and retention, including Ridgeline. | M |
| 2 | **Notification timing**: send reels at a sensible local time (e.g. next morning), not late at night | The analytics team names this as the other cause of unopened reels. Cheap, quick win. | S |
| 3 | **Fix the health metric**: report share rate over *all generated* reels and add "unopened rate" and "wrong-kid flags per 1,000 clips" | We can't manage what the dashboard hides. Needed to measure #1 and #2, so it **ships in week 1 alongside #1** to capture a baseline before launch. | S |
| 4 | **Ridgeline livestreaming discovery** (time-boxed, not a build) | Real demand from a key account deserves a real answer: scope, cost, child-safety and consent model, pilot criteria. | S (discovery) |
| 5 | Watermark missing on camera-roll save | Real bug, but the reporter says "not urgent". Goes in the bug backlog. | XS |

### What I would NOT build next
- **Livestreaming for Ridgeline (not next).** It's a new product: real-time video infrastructure, camera reliability, bandwidth, and above all **live broadcast of minors** to non-family viewers (Carla mentions "college scouts"), which needs a consent, access-control and safeguarding model. It can't be built responsibly in 6 weeks, and promising it would trade a known renewal risk for a likely missed commitment. **What we tell Carla this week (concrete, not "we hear you"):**
  1. The tagging fix ships to Ridgeline families **before signups open**, and we'll show her board the before/after wrong-clip numbers.
  2. A **4-week livestreaming discovery** with Ridgeline as design partner, ending in a **dated go/no-go and pilot proposal** she can take to her board. If discovery shows strong demand and a safe consent model, livestreaming becomes a candidate for next quarter's roadmap: "not now", not "never".
  3. Optional quick bridge if the team confirms it's cheap: faster game-day recaps (same-day instead of weekly) for grandparents. Validate before promising.
- **Expanding the Reel Editor (trim, music).** 58% *say* they want it, but only 6% open the editor and fewer than 1% of those finish an edit. Building more on a feature people don't finish is betting on stated preference against behaviour. Part of the real need ("this clip shouldn't be in my kid's reel") is met by #1's "Not my kid" fix.
- **App icon change.** One request with no evidence of impact.

### Risks to this call and how I'd check them
- *The ticket sample is small (3).* → In week 1, audit a random sample of reels from rosters containing look-alike numbers to measure the actual wrong-clip rate before and after.
- *Ridgeline churns anyway.* → The account owner (Jamal) and I take the three-part plan to Carla this week. I'd rather show progress on what she says works than over-promise.

---

## Task 2: Spec: Roster Tagging Confidence Check

### Outcome
Parents get reels with **only their own kid's clips**. Success in 8 weeks:
- **Wrong-kid clips reaching a reel: down 80%** versus the week-1 audited baseline (primary)
- **Unopened reels: from ~30% to ≤20%** (together with notification timing)
- **True share rate** (over all generated reels): up from ~64%
- Guardrails: **≤10% of clips** held for review, **median coach review time <12h**, no increase in reel delivery delay for clean games

### Problem
Roster tagging matches a jersey number seen in footage to a roster name. It fails most often when numbers on the same roster look alike: one is contained in another (4/14, 1/11) or the digits are swapped (23/32). Today the system guesses, the wrong kid's clip lands in a reel (sometimes as the thumbnail), and the parent loses trust or never opens the reel.

### In scope
1. **Look-alike detection per roster:** when a roster is saved, flag number pairs where one is contained in the other (4/14, 1/11) or the digits are swapped (23/32).
2. **Confidence gate:** auto-confirm a tag only if confidence is **≥90%** for a number with no look-alike on the roster, or **≥97%** when the number has a look-alike (4/14, 1/11, 23/32). Both thresholds are configurable. Everything below the gate is held.
3. **Hold, don't guess:** clips below the gate go to a **Coach Review queue** and are left out of every reel until resolved.
4. **Coach Review screen:** clip preview, the candidate players (look-alike roster matches), plus "Neither / remove clip". One tap per clip. Shown after game processing, with a notification.
5. **24h fallback:** if the queue isn't cleared within 24h, reels and recaps send **without** held clips. Never a guess.
6. **Parent "Not my kid?"** on every clip: removes it from that reel immediately, records a reason, and sends it back to the coach queue for re-tagging.
7. **Thumbnail rule:** the reel thumbnail and the recap cover use only coach-confirmed or high-confidence clips.
8. **Instrumentation:** events and dashboard for clips held, review time, auto-excluded clips, parent flags, wrong-kid rate per 1,000 clips, unopened rate, and true share rate.

### Out of scope (this release)
- **Face recognition or biometric identification of children.** This involves minors, consent and privacy, so it's off the table without a separate legal and safety review.
- Retraining the computer-vision model (a separate ML track; this release works with the current model's confidence scores)
- Reel Editor improvements (trim, music)
- Livestreaming
- Coach bulk re-tagging of past games
- Notification timing (roadmap #2, its own ticket)

### Where a human stays in the loop
- **Coach** decides every ambiguous tag (look-alike or low confidence). The system never resolves ambiguity by guessing.
- **Parent** can veto any clip in their kid's reel with one tap, and that report goes back to the coach.
- **PM / ML** review the threshold weekly for the first 4 weeks, using the flag rate and audit samples, before changing defaults.

### User stories
- As a **coach**, I see only the few clips the system isn't sure about and resolve each one in a single tap, so reels go out accurate without me reviewing a whole game.
- As a **parent**, I only see my kid in my kid's reel, and if something's wrong I can remove it in one tap.
- As a **club admin**, I can trust that footage of a child only goes to the right family.

### Acceptance criteria (testable)
1. Given a roster with #4 and #14, when a clip is tagged #4 at 92% confidence, then it is **held** (look-alike pair below 97%) and appears in Coach Review with both players as options.
2. Given a roster with no look-alike pairs, when a clip is tagged at ≥90%, it is auto-confirmed and never shown in Coach Review.
3. Given a held clip, until it's resolved it appears in **no** personal reel, team recap or thumbnail.
4. When a coach picks a player, the clip is added to that player's reel only. When the coach picks "Neither", the clip is removed from all reels.
5. Given held clips unresolved for 24h after processing, reels send automatically **without** those clips, and an `auto_excluded` event is logged per clip.
6. When a parent taps "Not my kid?" and picks a reason, the clip disappears from that reel within 5 seconds, a `parent_flag` event is logged with the reason, and the clip appears in Coach Review marked "Flagged by a parent".
7. A reel thumbnail is never generated from a held or parent-flagged clip.
8. The dashboard shows share rate over **all generated reels** alongside the existing opened-only figure, with both definitions labelled.
9. For a game with 0 held clips, reel delivery time is unchanged from today (±5 min).

### Top two ways this could fail once it ships, and what catches each
| Failure | What it looks like | What catches it | Response |
|---|---|---|---|
| **1. Coaches don't review** (review fatigue, notifications ignored) | Held clips keep getting auto-excluded, so kids lose highlights (a "my kid's goal is missing" complaint instead of "wrong kid") | Dashboard alerts: **auto-excluded clips >15% of reels** or **median review time >12h** for a club. Rising "missing clip" tickets. | Reminder at 12h. Let a team manager or assistant coach review. Tune the threshold so the queue stays ≤3–5 clips per game. |
| **2. Threshold is wrong** (too loose, so wrong kids still slip through; too strict, so the queue floods) | Parent flags stay flat or rise, or the hold rate is >10% of clips | **Wrong-kid flags per 1,000 clips** trend, **hold rate** trend, plus a **weekly manual audit** of 50 random reels from look-alike rosters | Weekly threshold review for 4 weeks. Per-sport calibration (lacrosse and baseball numbers read differently). Escalate model-quality issues to the ML track. |

### Rollout
- Week 1–2: build, plus a **baseline audit** of the current wrong-clip rate.
- Week 3: beta with **Ridgeline, Brightwater, Cobblestone** (the clubs that reported the issue).
- Week 4–5: all clubs, with thresholds tuned from beta data. Live for Ridgeline's signups at week 6.

---

## Task 3: Prototype

**Live link:** https://sidelinereel-prototype-chi.vercel.app (opens in incognito, no login)

**Source:** single `index.html` in [github.com/0xsri/sidelinereel-prototype](https://github.com/0xsri/sidelinereel-prototype)

**Core flow it demonstrates:**
1. **Coach review:** 39 clips auto-confirmed, 3 held for look-alike numbers (4/14, 1/11, 23/32). The coach resolves each with one tap or removes it. "Send now" sends reels with unresolved clips **excluded, never guessed**.
2. **Parent reel:** switch between kids. Sofia (#14) has a wrong clip of #4. Tap **"Not my kid?"**, pick a reason, and the clip is removed instantly and goes back into the coach's queue marked "Flagged by a parent".
3. **Product health:** the honest metric (64% true share rate vs the 92% headline), plus live counters and an event log that update as you click.

**What's mocked:** footage (jersey graphics), confidence scores and the roster are sample data. There's no backend, and "Reset demo" restarts the flow.

---

## Task 4: AI Workflow Note

**Where I used AI:** Claude (Anthropic) was my co-pilot on every task. I used it to cross-check all five materials into a signal table, to pressure-test my ranking, to draft the spec structure and acceptance criteria, and to generate the prototype code. I clicked through every path of the prototype myself before deploying it on Vercel.

**What I kept human:** the roadmap call and ranking; the decision not to commit to any version of livestreaming despite sales pressure, and what to offer Carla instead; keeping face recognition of children out of scope; and the success targets and guardrails.

**What AI got wrong, and what I checked:**
- I didn't accept the dashboard's 92% share rate. I recomputed it against all generated reels (92% × 70% opened ≈ 64%) and used that honest figure throughout.
- The AI draft ranked "fix the health metric" third while also saying it was needed to measure item #1. I corrected the plan so it ships in week 1, alongside #1.
- The AI-drafted confidence-gate rule was ambiguous, with a nested "and … or" condition an engineer could misread. I rewrote it as two explicit thresholds (90% normal, 97% look-alike numbers).
