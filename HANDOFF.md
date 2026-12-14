# First Class Exotics — handoff (27 Sep 2026, latest section 13 Dec evening AUDIT — read START HERE)
Paste this whole file into a new Claude session to restore context.
**`HANDOFF.md` is the authoritative copy.** The dated files are historical snapshots.
Verified against the repo, production, or Gmail on the date each item is stamped —
nothing here is carried forward on faith.

## 13 DEC 2026 (evening) — FULL AUDIT: "business slowed, is anything broken/unpaid?"
Claude Code desktop session on the iMac. Verified live, in Gmail, Netlify API and Ali's screenshots on 13 Dec.

### Verdict
Nothing on Google or the site is broken or penalized. Slowdown = Google Ads stopped by an unpaid balance
(wrap leads only) + slow/missed replies + December seasonality. **Google Ads only ever ran a wrap campaign —
there is no rental campaign, so Ads is NOT why rental bookings dropped.**

### Fixed / done today
- **Form false-success bug fixed + LIVE** (commit cd30130, pushed by Ali). submitForm / submitWrap / gift handler
  now `throw` on `!res.ok` → visitor sees the call/text fallback, and fce-analytics no longer counts a failed send
  as generate_lead. 13 files (index, gift, vinyl-wrap + 10 wrap city pages). test:analytics 20/20; failure path
  simulated on index, wrap hub, wrap-irvine, gift. Verified live via curl.
- **Google Ads PAUSED by Ali** (13 Dec ~5:25pm): campaign "Wraps - Search - OC" ($16/day; "Ceramic Coating" is an
  ad group inside it, not a campaign) + rule "Re-enable morning". Ali confirmed in chat; Claude saw the "Pausing"
  toast but NOT a final Rules screenshot.
- **Netlify spam folders checked via API** (newest 100 booking spam back to 6 Nov, 20 wrap-quote, 20 gift):
  ALL junk (promo-code bots, "RobertBralt", lead-gen agency pitches, "Test User +7999…"). No real lead lost to spam.
  The 13 Dec 2:06pm booking, 9 Dec wrap, 6 Dec gift submissions with no email = bots.
- Netlify login: account is **email+password** (ali@firstclassexotics.com), NOT Google — "Continue with Google"
  fails with "email already in use". Ali reset the password and is in. Netlify CLI on the iMac is logged in
  (`netlify api …` works; spam list = `GET /api/v1/forms/<id>/submissions?state=spam`).

### 🔴 STILL OPEN — Ali to do (payment steps are his; Claude never enters cards)
1. ~~Wix card~~ — **RESOLVED.** The 10 Dec failure email was the first try on old Visa 6616; Ali's Wix screenshot
   (13 Dec) shows Premium Plan "Launch" paid **10 Dec on Visa 3362**, Active, next 10 Jan 2027; Ascend Basic next
   24 Dec; domain renews 3 Apr 2027 (Visa 3362); "Billing issues 0". Keep in mind: nameservers are
   **ns12/ns13.wixdns.net**, so Wix hosts DNS for the site (A 75.2.60.5 → Netlify) AND Google Workspace MX —
   never let these Wix subscriptions lapse.
2. **Google Ads overdue balance** — red banner "Your ads aren't running – make a payment towards your overdue
   account balance". 0 impressions/clicks 6–12 Dec. Add new card (Billing → Payment methods → primary, remove
   6616), pay the balance even while paused. Overdue amount + failure date NOT yet seen. Google Ads consultation
   booked **Tue 12 Jan 2027 10–10:30am PT** (Ramanpreet Kaur) — invite not yet accepted.
3. **Pushover dead since 22 Sep** — Apple reported device "firstclassexotics" unreachable. No phone lead alerts
   since then. Reopen/reinstall the app and send a test.
4. **Unanswered leads** (no email reply found; Ali may have texted): Alyssa Gomez 488 for 13 Dec (949-356-2151,
   wants a couple of hours), Amar Shah F8 Spider 24 Jan wedding (951-271-1682, UNREAD), Sonal Patel GT3 RS
   13–15 Feb wedding, William Lloyd 458 24–26 Dec (Christmas gift), Cesar Centeno Hellcat satin black wrap.
5. Gmail filter for formresponses@netlify.com → Primary/star — still not done.

### Healthy (checked 13 Dec)
- Site: all pages 200, <0.7s; apex → www 301; robots OK; GA4 G-E655N33GPP present; SSL valid to 19 Jan 2027
  (Netlify auto-renews). Domain at Network Solutions, expires **4 May 2027**.
- Google Business Profile live: 5.0★, 99 reviews. "exotic car rental orange county": **#1 in Maps pack**,
  #3 organic, #1 on Yelp's list. Competitors in pack: Platinum Exotics, Jungle Exotic Rentals.
- GA4 last 7 days (6–12 Dec): 245 users (+6.5%), 406 views (+31%), 11 key events (+175%).
- Paid OK: Wix (10 Dec, Visa 3362), Netlify $9 (12 Dec), Elfsight (fixed 11 Dec), Spectrum (12 Dec, autopay re-enrolled), OneStepGPS,
  Google Workspace.
- Search Console emails: Aug 368 clicks / 26.6K impr → Oct 327 / 12.4K. No Nov report received.

### Lead volume (Netlify emails, incl. a little spam)
~18 Oct · ~13 Nov · 4 for 1–13 Dec. Gaps with zero: 2–14 Nov, 4–13 Dec. Adobe Sign contracts: ~15 signed
1 Nov – 6 Dec, then 1 since (Daniel Lin, 6 Dec).

### Other notes
- BofA flagged "GREENLIGHT DEPOSIT" $542.82 on cards 6616 (21 Nov) and 3362 (26 Nov), both declined;
  business checking 4140 had insufficient funds 5 Nov — Ali to confirm whether these matter.
- Chrome extension hangs on app.netlify.com as well as ads.google.com; built-in browser is signed out of both.
  Easiest: Ali sends screenshots, or use the Netlify CLI.

---

## 13 DEC 2026 — HANDOFF (Claude cloud chat "Lawyer lead landing pages", 19 Nov – 13 Dec)
Paste this into a new chat. Nothing in the FCE repo changed after 27 Nov (last commit ca3442d).
The 27 Nov section below this one in HANDOFF.md is still accurate; this section adds status + the non-FCE work.

### A. OPEN ITEMS — NOT VERIFIED SINCE 27–30 NOV (ask Ali first)
1. **Google Ads pause** — Ali wanted EVERYTHING paused until he talks to Google. Claude could not do it (built-in browser on the iMac was signed out of Google). Ali said he'd do it from the MacBook. Confirm BOTH are off:
   - Campaign "Wraps - Search - OC" (acct "First Class Exotics", CID 248-826-1812, login ali.hojatkashani@gmail.com)
   - Rule "Re-enable morning" (ID 62124553, Tools → Bulk actions → Rules) — otherwise it re-enables the campaign ~7:45am daily.
2. **New card on Google Ads** — Billing → Payment methods → add new card → set as primary → remove old. Only one Ads account.
3. **Missed leads (found 25 Nov)** — 13 real leads since 30 Oct sat in Gmail's UPDATES tab, 8 unread. Did Ali text Bryce (Artura Spider from 4 Dec), Robert (Huracán Spyder May 2027), Dylan (GT3 RS Oct 2027), Rudolph (Tesla wrap), Randall (EQS chrome delete)? Full list in the 27 Nov section.
4. **Pushover phone alerts** — probably stopped after the 30-day trial (~mid-Oct). Ask: still getting "NEW RENTAL LEAD" pushes? If not → buy the $5 license in the Pushover app.
5. **Gmail rule** (not done): from:formresponses@netlify.com → never spam, mark important, star, categorize Primary.
6. **Form fix** (not done): submitForm() in index.html shows success even if fetch fails (no res.ok check). Add the check; same for wrap-quote/gift forms; re-run `npm run test:analytics` (must be 20/20).
7. **Mobile speed number** (not done): run pagespeed.web.dev → Mobile → LCP. Audit said 14.8s before the 24 Nov fix; goal < 2.5s.
8. **SEO quick wins** (not done): remove self-serving AggregateRating/review schema on homepage; footer links to wrap city pages + cross-link wrap ↔ rental city pages; address/phone/hours visible on wrap city pages; PPF + ceramic coating pages.
9. **"48+ exotics" claim** — Ali hasn't said whether that's own fleet or partner network. Make the site match reality.
10. **Wedding Pro (The Knot) strategy call** with Fergal Cassidy was Wed 9 Dec 11:40am — ask what came out of it.

### B. INJURY LAWYER LEAD-GEN (not in the FCE repo)
- Goal: quiz-style landing pages for every OC + LA city, leads sent to Ali, leads sold to a PI lawyer. Main lawyer: Injury Pro Law (injuryprolaw.com), Brandon Naim, Managing Attorney (UCLA, Pepperdine Caruso JD), 310-497-9967. His site has no address, bar #, case results, reviews or languages listed.
- Competitor studied: Win Nguyen Law (winn-lawyers.com) + its ad funnel law.winn-lawyers.com/ca-accidents (GoHighLevel funnel fed by Instagram ads; ~143 words, not indexed, zero SEO). Their quiz: accident type → injured → treatment within 30 days → fault (incl. "I was a passenger") → when → have a lawyer ("Yes, but want to switch") → name/email/phone. Headline "California residents could be owed $25,000–$250,000" — DON'T copy that (Rule 7.1 misleading-communication risk).
- Built so far:
  - Design canvas (3 screens: city landing page, clickable mobile quiz with HOT/WARM/REVIEW scoring, sample lead-alert text): https://claude.ai/artifact/8fEpzwctb9w2cwPPsHz4sj
  - Downloadable index.html (full landing page, working quiz, demo city switcher for 7 cities, LegalService schema). Not live; no backend yet.
- ⚠️ COMPLIANCE — UNRESOLVED CONFLICT: Claude recommended pages branded as Injury Pro Law's own ads, flat price per lead (never % of settlement or per signed case), one lawyer only, Brandon approves copy and checks with the State Bar ethics hotline. Reason: in CA, a neutral brand that refers people to lawyers is a "lawyer referral service" that must be State Bar certified (Bus. & Prof. Code §6155; Rule 7.2(b); Jackson v. LegalMatch held an uncertified lead-gen site was a referral service). In a separate chat (26 Nov) Ali said he wants a neutral "legal advocate" brand that names no lawyer. That is exactly the referral-service setup — settle this with Brandon/an ethics lawyer BEFORE building or spending on ads.
- Recommended plan: (1) lock deal terms in writing (price per qualified lead, "qualified" = HOT/WARM score, 72-hr dispute window, monthly cap, 5-min callback); (2) Ali-owned domain; (3) Netlify site + Netlify Function → Supabase + instant SMS to lawyer + auto-text to lead, Meta Pixel + CAPI, UTM capture; (4) Meta video ads to 10 pilot cities (Santa Ana, Anaheim, Irvine, Garden Grove, Huntington Beach, Costa Mesa, Long Beach, LA, Torrance, Pasadena); (5) expand to ~120 OC/LA city pages + case-type pages for SEO.
- Waiting on Ali: domain name, deal terms with Brandon, Brandon's real results/bar #/address/headshot/Spanish?, brand decision (see compliance flag).

### C. HOW THE MACHINES/REPO WORK (reminder)
- Repo: ~/Desktop/First Class Exotics (iMac and MacBook), GitHub ahojat45/firstclassexotics, Netlify auto-deploys on push to main.
- Push/pull from **Terminal.app** only (VS Code terminal and Ace are sandboxed). iMac push: `cd ~/Desktop/"First Class Exotics" && git push origin main`. MacBook pull: `cd ~/Desktop/"First Class Exotics" && git pull origin main && git log --oneline -3`.
- A Claude cloud chat can edit/commit the repo on the iMac through the desktop-app bridge but CANNOT push (no GitHub login) — Ali pushes.
- Chrome extension hangs on ads.google.com; use the Claude app's built-in browser (Ali must be signed in to ali.hojatkashani@gmail.com there).

---


## 27 NOV 2026 — HANDOFF (Claude cloud session, work from 24–27 Nov)

### 1. Homepage speed fix — LIVE (commit e1f799f, pushed 24 Nov)
- Cause (from Joseph Henry's free SEO audit, 20 Nov): mobile LCP 14.8s. Hero slideshow loaded 4 Unsplash photos as CSS backgrounds at w=1800&q=90 (~1.8 MB), all up front.
- Fix in index.html: slide 1 is now a real <img> (srcset 640/960/1280/1920, q=70, auto=format, fetchpriority=high, preloaded in <head>); slides 2–4 get their src after window load (+1.5s), slideshow starts then; gradient overlay moved to .hero-slide::after; Elfsight platform.js now injected by IntersectionObserver (800px rootMargin) instead of loading up front.
- Verified live: homepage transfer ~2.4 MB → ~1.1 MB; slide 1 = 144 KB at w=1920 on iMac. npm run test:analytics = 20/20.
- NOT yet measured: real mobile LCP. PageSpeed Insights hit a daily quota on 24 Nov. Ali to run pagespeed.web.dev (Mobile → LCP) and send a screenshot. If still >4s, next suspects: 3 Google Fonts families, 211 KB inline HTML/CSS.
- Hero photos are still Unsplash stock, not FCE cars. Suggested: swap in own fleet photos (same responsive setup).

### 2. LEADS ARE ARRIVING BUT BEING MISSED (found 25 Nov) — TOP PRIORITY
- Site + Netlify Forms work: booking 117 total, wrap-quote 8, gift 1. Each sends an email to ali@firstclassexotics.com from formresponses@netlify.com.
- Those emails land in Gmail's UPDATES tab, not Primary. 8 of 14 since Oct 30 were UNREAD on 25 Nov.
- Real leads since Oct 30 (phones/emails in the Netlify emails — search Gmail: from:formresponses@netlify.com):
  - Randall K. — chrome delete, 2023 Mercedes EQS 580 SUV (24 Nov)
  - Robert M. — Huracán Spyder, 18–21 May 2027 (19 Nov)
  - Bryce K. — McLaren Artura Spider, from 4 Dec (19 Nov, UNREAD)
  - Daniel K. — McLaren 570S, OC delivery, 18–19 Nov (UNREAD, date passed)
  - Preston D. — Aventador SVJ, from 20 Nov (16 Nov)
  - Angel G. — chrome delete, 2024 C300 (15 Nov)
  - Rudolph B. — wrap, 2026 Tesla Model 3, satin/metallic (15 Nov, UNREAD)
  - Jonathan S. — Urus Mansory, 16 Nov (UNREAD, date passed)
  - Dylan O. — 911 GT3 RS, 7–11 Oct 2027 (13 Nov, UNREAD)
  - Melissa F. — matte black wrap, 2020 Range Rover (1 Nov) — earlier handoff says BOOKED
  - Alexandria D. — Maybach GLS 600, 2–3 Nov (UNREAD, passed)
  - Ashley A. — SF90, OC delivery, 2 Nov (UNREAD, passed)
  - Danny C. — matte black full wrap, 2021 Corolla (30 Oct)
  - Spam: "Sofia Marino" / touristsector.com (23 Nov) — ignore.
- Two submissions on 25 Nov 11:27am PT (booking + wrap-quote, 8s apart) produced no email → almost certainly Netlify spam filter. Fine.
- Pushover phone alerts: probably stopped. Pushover is free for 30 days, then a one-time $5 per platform. Set up ~16 Sep → trial likely ended mid-Oct, which matches when leads started going unread. ASK ALI: still getting "NEW RENTAL LEAD" pushes? If not → buy the Pushover license on his phone.
- TODO: Gmail filter: from:formresponses@netlify.com → Never send to Spam, Always mark important, Star it, Categorize as Primary.
- TODO (code): submitForm() in index.html shows success even if fetch() returns non-2xx (no res.ok check). Add `if(!res.ok) throw` so a failed lead shows the "call/text Ali" fallback. Check wrap-quote and gift forms for the same pattern. Re-run npm run test:analytics after.

### 3. Google Ads — PAUSE REQUESTED (27 Nov), NOT DONE YET
- Account: "First Class Exotics", CID 248-826-1812, login ali.hojatkashani@gmail.com (ali@firstclassexotics.com has NO Ads access).
- Ali wants EVERYTHING paused until he talks to Google. Pause BOTH:
  1. Campaign "Wraps - Search - OC" (Campaigns → status → Paused)
  2. Rule "Re-enable morning" (ID 62124553) in Tools → Bulk actions → Rules — otherwise it re-enables the campaign ~7:45am daily.
  ("Pause at $16/day" rule ID 62144511 can stay; harmless.)
- Built-in browser on the iMac was signed OUT of Google, so Claude couldn't do it. Ali is doing it from the MacBook.
- Ali got a new card → must update in Billing → Payment methods (add new card → set as primary → remove old). Only one Ads account, so one update.

### 4. SEO audit (Joseph Henry, 20 Nov, free) — verdict
- Agree / to do: remove self-serving AggregateRating + review schema on homepage (Google guideline violation); add PPF + ceramic coating pages; link wrap city pages from footer + cross-link each city's wrap ↔ rental page; show address/phone/hours visibly on wrap city pages; rewrite wrap city pages (≈55% duplicate text); per-car pages later; Google Business Profile: add wraps/PPF/ceramic services + weekly photos + review asks.
- Disagree / not now: separate wrap website (keep a strong /vinyl-wrap hub instead; revisit in 6 months); his 80/100 score is his own scale.
- Open question for Ali: "48+ exotics" — own fleet or partner network? Make the claim match reality.

### 5. Other projects this week (not in this repo)
- Injury Pro Law lead-gen (lawyer landing pages): design canvas + downloadable index.html built. Waiting on Ali: domain choice, deal terms with Brandon Naim (flat per-lead price, what counts as qualified), Brandon's real case results/bar # /address.
- Wedding Pro (The Knot) 1-1 strategy session with Fergal Cassidy: Wed 9 Dec, 11:40am–12:10pm PT, already on the calendar.

---

**Last work commit `18ea2eb`** (handoff: first wrap review + GSC baseline caveat). Last
commit that changed the SITE: `c901c2f` (Tesla/Escalade before shots), deployed as Netlify
`6aa9b91e93c7870008490d85` **ready/current**, tree clean.
⚠️ **Never trust this line over git** — confirm with `git --no-optional-locks log --oneline -1`.
⚠️ **"Site engineering is finished" is no longer true for the wrap side** — 10 Sep opened
real work there (photos, pricing, FAQ, cross-links). It remains true for the rental side.
History: 22–24 Aug content (§12); 25 Aug reviews (§6); 26 Aug video (§13); 27 Aug – 7 Sep
Higgsfield video via MCP (§15); 10 Sep lead alerts rebuilt (§16) **and wrap SEO (§10.1)**.
15 Sep: lead baseline corrected to ZERO + Tesla/Escalade before shots (§10.6) and the GSC
baseline captured — **it is a ranking problem** (§10.7). 16 Sep: **first wrap review** (§10.8).

## 🔴 WHAT HAPPENED 10 SEP — read this first
1. **Review count 92.** Batch 1 closed at **2-for-21 over 17 days (~9.5%)**.
2. **Batch 2 SENT — all 25, 11:17am PT.** All four judgement calls settled. Sample is now 46.
   **Do not check the count before 24 Sep; 27 Sep is the fair read.** Scoring table in §10.
3. **Lead text alerts fixed (§16).** Verizon killed the email-to-SMS gateway on 16 Aug —
   proven, not guessed. Replaced with **Pushover**, working end-to-end on the lock screen.
   Now also covers gift-card and wrap-quote forms, which never alerted at all before.
4. **Wrap SEO started AND largely reshaped (afternoon session) — see §10 item 1 for state.**
   The audit found the pages are NOT thin doorways (unique titles/desc/H1s, ~400 words of
   city-specific copy each, 3 unique FAQs, Service+FAQPage schema). **The real finding:
   the `wrap-quote` form has produced ZERO real leads since 15 May** — corrected 15 Sep.
   ⚠️ **The old "1 real lead" line was wrong.** Both submissions on record are Ali himself,
   verified against the Netlify submissions API 15 Sep (not the form's summary counts):
   #10, 27 Jul 19:30 UTC, from `/vinyl-wrap`; #16, 10 Sep 17:54 UTC, from
   `/vinyl-wrap-costa-mesa` — the Pushover test. Demand/proof problem, not a tags problem,
   and worse than previously recorded.
   ⚠️ **`get-forms-for-project` is NOT evidence of a lead.** Its `last_submission_at` moves
   for spam-filtered hits that never become verified submissions and never fire the function
   (both wrap-quote and gift-request showed 15 Sep 12:04 UTC with no matching submission).
   **Always pull `manage-form-submissions` → `get-submissions` before calling anything a lead.**
5. **Ali now ALSO offers Window Tint and 4-Stage Ceramic Coating** — added 10 Sep to both
   GBP and the hub page (cards, quote-form options, serviceType schema, meta description).
6. **GBP expanded by Ali in-browser 10 Sep:** secondary category **Vehicle wrapping
   service** + 6 services with descriptions (Full Vinyl Wrap · Chrome Delete · Partial
   Wrap & Accents · PPF · Window Tint · 4-Stage Ceramic Coating). Pending Google review
   (~1 day banner shown).
   ⚠️ **GBP posts are REJECTED if the body contains a phone number** — both 10 Sep posts
   bounced until the number was removed; use the CTA button instead.
   ✅ **Both posts are LIVE** (reposted 4:47pm PT, phone-free copy + **Learn more** button →
   `/vinyl-wrap`): satin-black Tesla Model 3, gloss Nardo Gray Escalade. The button options
   Google offers are Book / Order online / Buy / Learn more / Sign up / Call now — there is
   **no "Get a quote"**; use **Learn more**. ⏳ Ali still owes GBP a **photo upload** (posts
   ≠ the photo gallery) and should keep posting ~weekly.
   ✅ **The Unit A4 / Ste A4 "drift" (§10 minor) is NOT drift** — GBP stores `Ste A4`;
   Google's public panel renders it "Unit A4". Nothing to fix; do not edit the address.
   📈 **Count showed 93 at 1:09pm 10 Sep** — first batch-2 conversion ~2h after send.
   The 24/27 Sep gate still stands; do not formally re-check early.
7. **Real wrap photos are live on the hub.** 7 shop photos (4× satin-black Tesla Model 3,
   3× gloss Nardo Gray Escalade, both real jobs with 4-stage ceramic) processed per §2
   (q82 jpg+webp, ≤1448px, no upscale) into `images/wraps/<slug>/`. **vinyl-wrap.html now
   has ZERO stock images** (was 6); og:image is the Tesla -01 (1448px). Originals in
   `images/wraps/_raw/` — **gitignored**, also still in `~/Downloads`. **The 10 city pages
   are still 100% stock** — that is Ace Task 1 (`ACE-PROMPT-WRAP-SEO.md`, 404-ruled,
   updated for tint/ceramic).
8. ✅ **PRICING IS LIVE — Ali gave real numbers 10 Sep evening. Ace is UNBLOCKED.**
   A `#pricing` section (6 cards) plus a 6-question FAQ with **FAQPage JSON-LD** now sit on
   `vinyl-wrap.html` between the services grid and the Why-Us section. Hub title/description
   rewritten for cost intent (`Vinyl Wrap Cost Orange County | First Class Exotics`;
   description leads with "$3,500 … $399"). `priceRange` added to the LocalBusiness block.
   🔴 **THE PRICES — every one is a STARTING point ("from"), Ali's explicit framing:**
   | Service | From |
   |---|---|
   | Full color change — sedans & coupes | **$3,500** |
   | Full color change — SUVs & trucks | **$4,500** |
   | Full color change — exotics | quoted individually |
   | Chrome delete | **$399** |
   | Partial & accents (roof/hood/mirrors) | **$399** |
   | PPF — front clip | **$2,400** |
   | PPF — full car | **$4,600** |
   | Ceramic window tint | **$599** |
   | 4-stage ceramic coating | **$699** |
   ⚠️ **Never invent, round, or "refresh" a price — these came from Ali and only he changes
   them.** Variance is handled by a "what changes the price" paragraph (vehicle size, film
   choice, paint correction, PPF underneath), not by hedging the numbers.
   ⚠️ **Prices live in ONE place (the hub) by design.** Do not copy them onto the 10 city
   pages — one canonical spot means one edit when they change. The cost blog post (Ace
   Task 3) may quote them, verbatim.
9. ✅ **GSC DIAGNOSED — the wrap pages were never an indexing problem.** See §10 item 1.
   Indexed 61 / not-indexed 48, flat for weeks. **All 11 wrap URLs are in the indexed 61.**
   The genuinely unindexed content is **9 blog posts** (8 never crawled at all) plus dead
   Wix ghosts. Cross-links added from all 7 rental city pages → matching wrap pages, and
   `/luxurycarrentallosangeles` got a real 301 → `/exotic-car-rental-lax`.

## ▶️ START HERE — 27 SEP AND AFTER

### ▶️ START HERE — HANDOFF 19 NOV 5:40pm (supersedes the 12 NOV section below; read both)
**New chat, first message:** "Read HANDOFF.md in my First Class Exotics folder and start with the START HERE section."
**Context:** 12–19 Nov chat "First Class Exotics ads review". Ali is pausing FCE work to start a NEW project — pick this back up when he returns. HEAD `d81b338`, tree clean (only `Claude outputs/` untracked). No site changes this session; only this HANDOFF edit is new (Ali pushes from Terminal).

**🆕 HOW CLAUDE CAN NOW OPERATE GOOGLE ADS ITSELF (read this before touching ads):**
- Claude-in-Chrome extension HANGS on ads.google.com (script injection never completes) — confirmed again 12 Nov, 4 tries. Don't retry it.
- Computer use on Chrome is READ-only (browser tier) — can screenshot Ali's Ads tab but not click.
- ✅ **What works: the Claude desktop app's BUILT-IN BROWSER** (`mcp__remote-devices__Claude_Browser__*`). ads.google.com is allowed there permanently ("site" scope). It loaded the full account and Claude read keywords, ads, change history fine (collapse the left menu — the pane is narrow, ~800px; use get_page_text).
- ⚠️ **It needs Ali signed in to Google inside that pane.** 12 Nov he used "Import cookies" from Chrome → worked ~4 hrs, then signed out. Still signed out on 16 + 18 Nov. Fix: Ali opens Claude app → Cmd+Shift+B (or globe icon) → types ali@firstclassexotics.com + password himself → "Stay signed in". Claude can't enter passwords.

**ADS FINDINGS 12 Nov ("Wraps - Search - OC", $16/day, Maximize conversions):**
- Last 30 days (Oct 13–Nov 11): 116 clicks, 2,015 impr, **6 conversions** (2 `generate_lead` = Danny + Melissa wrap forms; 4 `contact_click` phone/text taps), **~$80/conversion**. Tracking WORKS — "Awaiting conversions" is just Google's status label. Melissa's satin-black Range Rover wrap alone paid for months of ads.
- Nov 5–11: 26 clicks / $121 / 0 conv; clicks −44% wk/wk (small numbers + slow week).
- Status "Eligible (Limited) — limited by search volume" (not budget). Search terms all real OC wrap shoppers — no negatives needed.
- Competitor: **thediamondautosalon.com** impression share 8%→23% in a week, bidding on the same terms ("pearl car wrap"). FCE share 21%→27%.
- **Google rep call 9 Nov:** no changes were made to the account (change history shows only the automated rules). She emailed "please join the meeting" at 1:07pm — Ali may have missed it again. Nothing to undo.
- **Change history: "Pause at $16/day" rule shuts the campaign off early afternoon** (12:44pm Nov 10, 1:44pm Nov 9, 3:44pm Nov 6) until "Re-enable morning" at 7:46am → ads dark every afternoon/evening = the biggest problem.

**CHANGES MADE 12 Nov (all by Ali's clicks, verified by Claude):**
- ✅ **PPF ad group ENABLED** + both PPF RSAs enabled (Eligible). Keywords fine (clear bra / ppf / paint protection film + near me, phrase + exact). Final URL = /vinyl-wrap (the /ppf/costa-mesa shown is a display path only). Prices in ads ($2,400 front / $4,600 full) match the hub.
- ✅ Ceramic keyword **"car ceramic coating" (phrase) re-enabled** (was paused Oct 14).
- Window Tint + Chrome Delete ad groups still paused.

**🔴 DECIDED BUT NOT DONE — DO FIRST WHEN ALI IS SIGNED IN:**
- **Ali chose (12 Nov, 4:49pm): DELETE the "Pause at $16/day" rule (ID 62144511) AND "Re-enable morning" (ID 62124553)**; keep budget $16/day, run on Google's monthly cap (~$486 = $16 × 30.4; some days up to $32, never more than that per month, Google credits overage). Ali's worry: "don't charge me a lot" — confirm budget still $16/day and campaign ENABLED after deleting (if the pause rule fired that day, the campaign will be paused — re-enable it). Path: Tools → Bulk actions → Rules (`/aw/bulk/rules`).

**CERAMIC COATING — why it barely serves (56 impr / 1 click in 30 days):**
- "ceramic coating near me" keywords = **Eligible (Limited) — Rarely shown (low Quality Score)**. Ceramic ad is fine (Eligible, strength Good, "From $699"). Cause: ceramic searchers land on /vinyl-wrap (a wrap page; ceramic is one card).
- **Plan: build a dedicated `/ceramic-coating` page** (2/3/4-year stages, before/afters, FAQ, quote form + tel/sms with the existing tracking, schema) and point the ceramic ad's final URL there. **BLOCKED on Ali: real prices for the 2-, 3- and 4-year stages** (only "from $699" is confirmed). Photos: use coated Tesla/Escalade shots unless Ali sends ceramic before/afters.

**OTHER 12–19 Nov:**
- ⭐ **New 5-star Google review (15 Nov) from Arash Salahshour — truck WRAP, with photos.** Google count now **98**. Reply drafted in chat (not posted — Ali to paste): "Thank you so much, Arash! It was a pleasure wrapping your truck, and we're thrilled the finished product exceeded your expectations. Thanks for trusting First Class Exotics in Costa Mesa. Enjoy the new look, and we're here anytime you need PPF, ceramic coating or anything else for it. — Ali". Ask whether it was an ad lead.
- Google suggests **Click-to-SMS (message) asset** on the ads — fits Ali (texts every lead). Offered, not set up.
- Ali asked about **Grok Bot** (xAI agent app, bundled with SuperGrok/Cursor plans): told him he doesn't need it — same capabilities he already has here, still needs him for logins. The **GrokBot crawler** is already allowed by robots.txt.

**STILL OPEN (priority):**
1. Ali signs in to Google in the built-in browser → Claude deletes both rules, verifies $16/day + campaign enabled.
2. Ceramic prices → build /ceramic-coating page → repoint ceramic ad.
3. Lead follow-up within 2 hrs (Danny still unanswered; stale drafts: Melissa 2 Nov, Danny ×2 30 Oct, Hasan Ali 28 Oct, Devin 20 Oct).
4. Holiday push to past renters ($150 referral credit, /gift cards) — offered to draft the text.
5. WeddingPro: finish storefront, start lead log; **arbitration opt-out deadline 29 Nov** (Ali's call).
6. Recheck ads ~1 week after the rule deletion: impressions by hour, PPF serving, ceramic QS.
7. Brainstorm questions still unanswered by Ali: rentals vs wraps priority; wrap net per job vs rental day; shop wrap capacity per week.

### ▶️ START HERE — HANDOFF 12 NOV 11:45am (supersedes the 4 NOV section below; read both)
**New chat, first message:** "Read HANDOFF.md in my First Class Exotics folder and start with the START HERE section. I want to brainstorm First Class Exotics and the wraps."
**Ali's ask for the next chat: BRAINSTORM the business — rentals + wraps.** Not site maintenance. Start from the facts below; ask Ali what he wants out of it (more rental bookings? grow wraps into a real second income line? both?).
**Where:** iMac repo `~/Desktop/First Class Exotics` (request folder access to `/Users/firstclassexotics/Desktop` — the grant on the parent works). HEAD `5564d3b` ("Free OC delivery (10 mi) + favicon"), pushed, live, verified 6 Nov. Only this HANDOFF edit is unpushed.
**Rules unchanged:** just do the work · drafts only, never send as Ali · never touch Wix DNS · wrap prices verbatim from the hub · warranty "select films, ask which", never a length · blur faces/plates · Ali pushes from Terminal himself.

**Done 4–7 Nov (all live):**
- ✅ **Delivery settled (Ali, 4 Nov): FREE in OC up to a 10-mile radius** from the shop; farther = flat fee by distance. Display rule: big "FREE DELIVERY IN OC" + small "(up to a 10-mile radius)". Live on homepage hero + banner + delivery FAQ (HTML + schema), F8 page, cost blog, blog page, llms.txt.
- ✅ Favicon added (was 404 → blank globe in Google results): `favicon.ico`, `apple-touch-icon.png`, icon tags on 61 pages.
- ✅ Site health check 6 Nov: forms, gtag, phone links all working; ~200 real homepage visits/day; 404s are bots.
- ✅ Scheduled task **"FCE AI visibility recheck"** runs **Tue 1 Dec 9:15am PT** (cloud) — don't redo by hand.
- ✅ Google reviews **96** (was 94 late Sep). Trustpilot: first 5-star review 6 Nov.

**FACTS FOR THE BRAINSTORM (checked 12 Nov, Gmail + Netlify):**
- **Rental web leads have slowed since ~20 Oct.** Booking-form leads per week: Sep ≈4/wk (8 in wk of Sep 22) · Oct 13–19: 6 · Oct 20–26: 3 · Oct 27–Nov 2: 2 · Nov 3–9: 1 (Dane Dipalma, Cullinan Black Badge, OC delivery, 8 Nov — Ali handled it, email is in Trash) · Nov 10–12: 0. Site is NOT broken (form count 109→110 with Dane). Seasonal pre-Thanksgiving lull is part of it.
- **Contracts (Adobe Sign):** Oct 1–15: 6 · Oct 16–31: 2 · Nov 1–12: 4 (Ashley A 2 Nov — web lead, SF90; Waqas Qazi 3 Nov; Juan Aldana 7 Nov — repeat; Leora S 8 Nov). Repeat clients remain the backbone (Juan Aldana again).
- **Wraps:** ad campaign "Wraps - Search - OC" ($16/day cap) produced 2 wrap-quote leads after the 27 Oct page changes: Danny Castillo (30 Oct, Corolla, matte black) and **Melissa (1 Nov, 2020 Range Rover) → BOOKED, satin black full wrap, drop-off was Sat 7 Nov.** First ad lead to become a job. No wrap-quote leads since 1 Nov.
- **Ads — status uncertain, CHECK FIRST:** "Pause at $16/day" fired Thu 5 Nov 4:44pm. The next "Re-enable morning" email is **Wed 11 Nov 7:46am** — nothing for 6–10 Nov. So the campaign may have sat PAUSED ~5 days (Ali was walked to the Campaigns screen on 7 Nov but never confirmed the status). No pause email since 11 Nov → should be running now. Ask Ali / read his screen: status, and whether the "Re-enable morning" rule is reliable. The pause rule fired only once between 26 Oct and 5 Nov → the campaign usually doesn't reach $16; limit is search volume, not budget (don't raise budget).
- **Google Ads consultation happened Mon 9 Nov 1pm** (Ramanpreet Kaur, Google). Outcome unknown — ask Ali what she recommended and whether anything was changed in the account. Standing advice: no AI Max, no broad match, no "add 11 keywords".
- Google Ads view on 7 Nov still showed Oct 20–26 landing-page data (/vinyl-wrap 17 clicks, #pricing 6, cost blog 2). No fresh click/CPC numbers — Claude's extension can't read ads.google.com; computer-use on Chrome is view-only (Ali must bring the tab to the front).
- WeddingPro/The Knot: paid $1,871 (30 Oct). Storefront was mid-setup (packages → reviews). No WeddingPro lead emails seen yet. Lead log not started. Arbitration opt-out deadline **29 Nov** (Ali's call, not raised).
- Wrap city pages (10) still use stock photos. Unused real photos in `images/wraps/_raw/`: Bentley Continental GT matte black (7), purple colour-shift Corvette C8 (5). Melissa's Range Rover = chance for before/during/after shots — ask Ali if he took them.

**Brainstorm starting points (ideas, nothing decided):**
1. Rentals: holiday push to regulars (the $150 referral credit, sent 16 Oct — any redemptions?), gift cards for the holidays (`/gift`), Thanksgiving–NYE GBP post (was it ever posted?), wedding packages via WeddingPro.
2. Wraps: what does a wrap job actually net vs a rental day? Capacity (how many cars/week can the shop wrap)? Cross-sell: every rental customer and every Goldlinx visitor sees the wrap offer; "rent while we wrap" is already an FAQ. Fleet/commercial wraps (business vans) vs personal colour changes. Tint + ceramic as lower-ticket entry jobs ($599/$699).
3. Follow-up speed: Danny got no reply for 2 weeks (two drafts still unsent); Melissa's "I'll call you" draft also still in Drafts. A lead-response routine may be worth more than more ad spend. (Ali was pricing a phone-answering service 5 Nov — Sebastian, lowlandsai — 40–50 calls/month.)
4. Reviews: Trustpilot link to past renters; ask every wrap customer in person for a Google review that says "wrap".

**Open items (small):**
- Stale Gmail drafts to delete or send: Melissa (2 Nov), Danny ×2 (30 Oct), Hasan Ali (28 Oct), Devin (20 Oct).
- WeddingPro: finish storefront, start lead log, decide on arbitration opt-out by 29 Nov.
- Ads: confirm campaign status + get last-14-days numbers (Overview, Search terms, Landing pages).
- Sara's studio plan doc still has the old equipment numbers (from 14 Oct).

### ▶️ START HERE — HANDOFF 4 NOV 11am (supersedes the 30 OCT section below; read both)
**New chat, first message:** "Read HANDOFF.md in my First Class Exotics folder and start with the START HERE section."

**Done 3–4 Nov (AI visibility):**
- ✅ `ea2f1db` deployed (Netlify `6aeb78097b0f598f2a849bf8`, ready/current, 108 redirect rules, 4 Nov 10:23am PT). Verified in Chrome: `firstclassexotics.netlify.app/vinyl-wrap` → `www.firstclassexotics.com/vinyl-wrap`. The netlify.app mirror was what AI web search was indexing/citing.
- ✅ `/llms.txt` live in the deploy (Chrome extension can't read plain-text pages, so content not eyeballed in prod — Ali to open it once; should start "# First Class Exotics").
- ✅ Trustpilot claimed + verified (free plan) — details in the 4 NOV 10:45am note below. Public page: https://www.trustpilot.com/review/firstclassexotics.com (Ali to eyeball once; Chrome stalled on it). 0 reviews.
- robots.txt already allows all AI crawlers; schema (AutoRental + FAQPage) already in index.html. No change needed.

**Open items (priority):**
1. ❓ **Ali to answer:** homepage banner says "FREE DELIVERY IN ORANGE COUNTY" but `/blog/exotic-car-rental-cost-orange-county` says OC delivery is a flat fee by distance. Which is true? Fix the wrong page, then add delivery to llms.txt. (Google Ads asset "Free Delivery In OC" was previously rejected as false — 27 Oct.)
2. **Reviews = the main lever.** Ali texts the Trustpilot link to 5–10 past renters/day (start with Yelp reviewers), asks every renter for a Google review at drop-off, replies to every review. Never incentivize. Text template: "Hey [name], it's Ali from First Class Exotics. Thanks again for renting with us! If you have 30 seconds, a quick review would mean a lot to our family business: https://www.trustpilot.com/review/firstclassexotics.com 🙏"
3. **Off-site mentions:** claim TripAdvisor; pitch Visit Anaheim, Travel Costa Mesa, Newport Beach tourism "luxury things to do" guides. Keep NAP identical to Google: 2060 Placentia Ave Ste A4, Costa Mesa, CA 92627 · (949) 294-5958 · daily 8am–10pm.
4. **~1–3 Dec: rerun the AI test** — WebSearch "best exotic car rental Orange County", "Lamborghini rental Costa Mesa Newport Beach", "firstclassexotics.com". 3 Nov baseline: FCE appeared only via netlify.app blog URLs; competitors surfacing = Platinum Exotics (Trustpilot, 0 reviews), Peacock Rentals, Instant Luxury Rentals, Newport Drip, Cardezvous. Report what appeared and which sources were cited — no "score". Expectation set with Ali: 30–60 days, no guarantee of ranking first.
5. Still open from 30 Oct: WeddingPro Reviews step; Danny Castillo wrap lead (Gmail draft or Ali texts); ads check (was due ~3 Nov — not yet done).

**6 NOV 12:40pm — FRIDAY CHECK ("not many inquiries lately — is something up?"):**
- ⚠️ The 4 Nov delivery edits were NEVER pushed (Ali's Terminal ran only the HANDOFF push). Still local, along with the favicon fix below.
- **Site is healthy.** Netlify deploy `6aeb882c…` ready/current. Live check in Chrome: booking form present (form-name=booking, 50 vehicle options, submit button, posts to `/`), wrap-quote form present on /vinyl-wrap, gtag running, 7 tel: links. Only console error = a crypto-wallet Chrome extension. Netlify logs (24h window only on this plan): ~208 real-browser homepage hits/day, 0 errors on real pages; the 404s are bots probing /wp/, /login, /admin etc. — harmless.
- **Lead counts (booking form, from Gmail):** Sep 1–7: 5 · Sep 8–14: 3 · Sep 15–21: 3 · Sep 22–28: 8 · Sep 29–Oct 5: 4 · Oct 6–12: 4 · Oct 13–19: 6 · Oct 20–26: 3 · Oct 27–Nov 2: 2 (+2 wrap) · **Nov 2–6: 0**. Real slowdown since ~20 Oct, not a breakage. Contracts (Adobe Sign): 6 in Oct 1–15, 2 in Oct 16–31, 2 in Nov 1–6 (Ashley A 2 Nov — SF90 web lead converted; Waqas Qazi 3 Nov).
- Netlify `last_submission_at` 6 Nov 05:28 UTC on BOTH booking and wrap-quote 3 seconds apart with no email = spam bot, filtered. Not a lost lead. Ali could still glance at Netlify → Forms → Spam once (Claude's extension can't load app.netlify.com).
- **Ads:** running and spending the full $16/day — "Pause at $16/day" rule fired 5 Nov 4:44pm PT. Wrap results since the 27 Oct page changes: Danny (30 Oct), Melissa (1 Nov, BOOKED, drop-off Sat 7 Nov). Couldn't read clicks/CPC — ads.google.com hangs the extension; computer-use Chrome is read-only and the Ads tab wasn't in front.
- 📅 **Google Ads consultation Mon 9 Nov 1:00–1:30pm PT** with Ramanpreet Kaur (Google), Meet invite in calendar. Same advice as before: don't let them switch bidding or add broad keywords/AI Max without thinking it over; ask about the 2-hours-a-day pause pattern.
- ✅ **Favicon added** (was missing — /favicon.ico 404 and no icon link, so Google results showed a blank globe): `favicon.ico` (16/32/48 from FC_LOGO.png), `apple-touch-icon.png` (180), `<link rel="icon">` tags after `<meta charset>` on 61 pages (google*.html verification files skipped). LOCAL until pushed.

**4 NOV 11:30am — session check (Gmail + repo):**
- Repo: HEAD `bf4748d`, only `Claude outputs/` untracked. Nothing to push.
- 🟢 **NEW WRAP LEAD — Melissa (melissaflagg@mac.com, 949-533-7876)**, wrap-quote form **1 Nov 9:23pm PT**: 2020 Range Rover, **matte black full wrap**, prefers morning calls (8–11am). Still UNREAD in Gmail. A draft reply exists (2 Nov 9:04am) that says "I'll call you tomorrow morning" — now stale. Ali: call her, then delete or fix the draft. Count her in the ads check (2nd wrap-quote since the 27 Oct page changes).
- ✅ **MELISSA BOOKED (Ali, 4 Nov 11:35am)** — full wrap in **SATIN black** (form said matte; Ali confirmed satin), 2020 black Range Rover. **Drop-off Sat 7 Nov** — all-day event on Ali's Google Calendar, time not set. First wrap-quote form lead that converted to a booked job — log it for the ads check. Shoot before/in-progress/after photos (candidate fresh photos for the wrap city pages). Her stale "I'll call tomorrow" draft can be deleted.
- Danny Castillo: no reply from Ali in email; **TWO unsent drafts** to him ("Your matte black Corolla wrap quote" + "Your Matte Black Wrap Quote – 2021 Toyota Corolla"). Ali sends one or texts him; delete the other.
- Rental booking leads since 30 Oct: Ashley Archuleta (SF90, OC delivery, 2 Nov), Alexandria Duron (Maybach GLS 600, self pickup, 2–3 Nov) — both unread; Ali usually texts leads himself.
- ✅ **DELIVERY SETTLED by Ali 4 Nov 11:33am: FREE delivery in OC up to a 10-mile radius** (from the Costa Mesa shop); farther = flat fee by distance. Display rule (Ali): big "FREE DELIVERY IN OC" + small "(up to a 10-mile radius)". Updated: index.html hero + banner + same-day-delivery FAQ (HTML + schema), car-ferrari-f8.html, cost blog line 194, blog.html, llms.txt. terms.html left as is (already says fees may apply for extended distances).
- (superseded) Delivery conflict confirmed: index.html line 764 (hero) + 805 (banner) say "Free Delivery in Orange County"; `blog-exotic-car-rental-cost-orange-county.html` line 194 says OC delivery is a flat fee by distance. llms.txt says "same-day delivery" only (no price) — consistent with both. Still waiting on Ali's answer.
- Ads check: still not done — no Google Ads emails since 27 Oct; needs Ali's screen.
- ⏰ Scheduled task **"FCE AI visibility recheck"** created for **Tue 1 Dec 9:15am PT** (cloud, auto-approve, push notification) — open item 4 is covered.

### ▶️ START HERE — HANDOFF 30 OCT 7pm (supersedes the 27 OCT section below; read both)
**New chat, first message:** "Read HANDOFF.md in my First Class Exotics folder and start with the START HERE section."
**Where:** iMac repo `~/Desktop/First Class Exotics` · MacBook repo `~/firstclassexotics`. HEAD `8b9f25e` (27 Oct, "Cap multi-day discount at 20-25% sitewide"), synced with GitHub, tree clean (verified 30 Oct). **On the MacBook, first run in Terminal:** `cd ~/firstclassexotics && git pull origin main`. Claude's shell on the MacBook can't reach GitHub — Ali runs every pull/push in Terminal himself.
**Rules unchanged** (see 27 Oct section): just do the work · drafts only, never send as Ali · never touch Wix DNS · prices verbatim · warranty "select films, ask which", never a length · blur faces/plates.

**🆕 WeddingPro / The Knot — Ali SIGNED UP 30 Oct (after a call with Vivian Yorke):**
- 12-month **Featured** tier, Wedding Limos/Transportation, **Orange County**, on The Knot + WeddingWire, plus a Spotlight Banner on The Knot LA.
- Contract **$1,871.28** total (TK Featured $1,038 + WW Featured $828 + banner $5.28), term **30 Oct 2026 – 29 Oct 2027**. **Auto-renews yearly** unless cancelled in the WeddingPro dashboard **at least 10 days before the term ends (by ~19 Oct 2027)**. No lead guarantee; payments non-refundable. Billing errors → payments@weddingpro.com within 30 days of the charge.
- Optional: opt out of the arbitration clause by emailing arbitrationtop@theknotww.com **by 29 Nov 2026** (name, email, mailing address, statement). Ali's call — not raised with him yet.
- Free 1-on-1 strategy session: calendly.com/weddingpro-strategy-team/30-minute-strategy-session-with-weddingpro (book one).
- **Storefront setup IN PROGRESS** (weddingpro.com/onboarding; Claude can't operate it — extension has no site access; Ali clicks, Claude writes copy). Done: business description, attributes (Price **$$$$ Luxury**, Transportation **Classic & Exotic Cars**, others "does not apply"), photos (16 from iMac `~/Desktop/WeddingPro photos`, Ghost photos removed — no Ghost in fleet; Cullinan = cover). FAQ step had no questions/was stuck — skipped. **Now on Pricing → Packages.** Each feature = its own box, max 50 chars, up to 8:
  - **Rolls-Royce Cullinan Wedding Day** — $1,599, 24 hrs: Full-day Cullinan, white or Black Badge · Delivered to your venue or getting-ready suite · Hand-detailed and photo-ready · Timed to your planner's schedule · Extra time for photo stops · Pickup at the end of the night
  - **Exotic Getaway Car** — $1,200: Full-day Lamborghini, Ferrari or McLaren · The grand exit or first-look photos · Delivered to your venue · Hand-detailed and photo-ready · Pickup at the end of the night
  - **Wedding Weekend** — $1,299: Rehearsal dinner through the wedding · 20–25% off the daily rate · Maybach, Escalade, G63 or any fleet car · Delivery anywhere in Orange County and LA
  - Then: Reviews step → finish onboarding. WeddingPro's content team does an SEO audit after setup.
- **Track ROI from day 1:** log every WeddingPro/Knot lead (date, couple, car, booked y/n, $). Break-even ≈ 1 wedding booking. Vendor complaints about fake/spam leads are common — note suspect ones.
- Cleanup: two unsent reschedule drafts to Vivian may still be in Gmail drafts ("Re: We missed you", "Re: Meeting … Fri Oct 30") — delete them.

**Other work 27–30 Oct (done in the "Studio X resume update" chat):**
- Ads review 27 Oct + wrap hub changes — see the 27 Oct section below. Multi-day discount capped at 20–25% sitewide (`8b9f25e`).
- Sara's resume: built as a Claude Docs doc "Sara Kolk — Resume". Studio X research: no public lawsuit or closure found (OC Superior Court civil search not checked).

**Open items (priority):**
1. Finish the WeddingPro storefront (packages → reviews), then start the lead log.
2. Ads check ~Mon 3 Nov: Overview, Search terms, Landing pages, last 7 days — did the 27 Oct page changes produce wrap-quote leads?
3. GBP holiday rentals post (copy ready in the 27 Oct chat; button Learn more → `/blog/holiday-exotic-car-rental-orange-county`) — confirm whether Ali posted it.
4. The 3 rental leads from the travel week (Aaron, Brandon 23 Nov, Hasan) — Ali usually texts them himself; ask.
5. Wrap city pages need fresh photos per page (27 Oct section, item 3).

**30 OCT 7:05pm — follow-up check (Gmail):**
- 🟢 **NEW WRAP LEAD — Danny Castillo**, wrap-quote form 30 Oct 1:02pm PT: 2021 Toyota Corolla, **matte black full wrap**, (714) 905-4060. First wrap-quote since Devin (19 Oct) and the first after the 27 Oct page changes (`c0b216b`) — count it in the ~3 Nov ads check. No email reply from Ali found; **draft reply in Gmail** ("Your matte black Corolla wrap quote": sedans from $3,500, send photos or come by, 3–5 days). Ali may text him instead — if so, delete the draft.
- ✅ WeddingPro checkout completed ("Checkout Completed by Vendor" email) — the "Action Required … billing tab" email is superseded.
- ✅ The two reschedule drafts to Vivian are already gone (0 drafts to vyorke@). Closed.

**3 NOV 5:50pm — AI VISIBILITY ("show up in ChatGPT/Claude"):**
- Found: AI web search indexes **firstclassexotics.netlify.app** (full mirror of the site, every link stays on netlify.app) instead of www. Canonicals point to www, but AI tools cite the netlify.app URLs.
- Fix (local until Ali pushes): first `[[redirects]]` in `netlify.toml` = host-qualified 301 `https://firstclassexotics.netlify.app/*` → `https://www.firstclassexotics.com/:splat`. ⚠️ This is the ONE splat rule, deliberately — it only matches the netlify.app host so it cannot shadow www routes. Deploy previews use other hostnames and are unaffected.
- Added `/llms.txt` (facts only from the site's own schema/FAQ + hub prices verbatim). robots.txt already allows all AI crawlers — no change.
- ⚠️ Fact conflict for Ali: homepage banner says "FREE DELIVERY IN ORANGE COUNTY" but the cost blog post says OC delivery is a flat fee by distance. Left out of llms.txt until Ali says which is true.
- Off-site gap: AI answers lean on Yelp (FCE has 53 reviews), Trustpilot, TripAdvisor, visit-OC/travel blogs. Competitors (Platinum Exotics, Peacock, Instant Luxury Rentals) show up there. Recheck the AI test early Dec.

**4 NOV 10:45am — TRUSTPILOT SET UP (free plan):** profile claimed + verified via Google Business sync, name "First Class Exotics", logo (Desktop/FCE-Trustpilot-logo.png), 246-word description, categories: Car Rental Agency (primary), Car Detailing, Window Tinting, Car Accessories Store, Car Service. 0 reviews. Declined Plus trial twice — stay on Free. Next: text past renters the review link (trustpilot.com/review/firstclassexotics.com); never offer discounts for reviews. 3 Nov netlify.app redirect + llms.txt pushed as `ea2f1db` — ✅ live (see 4 NOV START HERE).

### ▶️ START HERE — HANDOFF 27 OCT 11:45am (Ali back from travel; supersedes the 20 OCT section below)
**New chat, first message:** "Read HANDOFF.md in the First Class Exotics folder on my Desktop and start with the START HERE section."
**Setup each session:** request folder access to `/Users/firstclassexotics/Desktop/First Class Exotics` (iMac) — MacBook repo is `~/firstclassexotics`. Repo: HEAD `c7a84db`, clean, synced with origin (verified 27 Oct). Ali pushes from **Terminal** himself (not by typing git into a Claude chat — that runs in a sandbox that can't reach GitHub). Give him: cd → `rm -f .git/index.lock` → `git pull origin main` → `git add <files>` → commit → push.
**Ali's rules (still in force):** do the work, don't ask step by step · drafts only, never send email/texts as Ali · never touch Wix DNS · wrap prices only verbatim from the hub · warranty: "available on select films — ask which", never a length · no faces/plates in content (blur them).

**What happened 20–27 Oct (from Gmail + repo, checked 27 Oct):**
- No site commits since 20 Oct. Nothing broken known.
- Devin Fitzgerald (Kona wrap lead): Ali is talking to him directly — closed. ⚠️ The follow-up DRAFT may still sit in Gmail drafts; Ali was told to delete it.
- Ali fixed his email signature to "Ste A4" (20 Oct) — closed.
- GBP wrap photo gallery uploaded by Ali 20 Oct (showed PENDING) — confirm they went live.
- Rental booking-form leads while traveling: Aaron Kramer (23 Oct, orange 750S, 23–24 Oct), Brandon Hirtler (24 Oct, 911 C4 GTS, starts 23 Nov), Hasan Ali (24 Oct, Range Rover SV LWB, 24–31 Oct). Contracts signed: 1 on 27 Oct (capriishome@). **No new wrap-quote leads** since Devin (19 Oct).
- 🔴 **WeddingPro / The Knot call Tue 27 Oct 10am looks MISSED** — Vivian Yorke sent "Our meeting is soon!" then **"We missed you"**. Ask Ali whether to reschedule; if yes, draft a reply (don't send). Question sheet still at iMac `~/Desktop/WeddingPro_Call_Questions.pdf`. Advice unchanged: fact-finding only, real OC lead counts, no 12-month lock, don't sign on the call.
- Google Ads sent "Create a passkey" (26 Oct) — Ali's action, low priority.

**27 OCT 3:35pm — ADS REVIEW DONE (Oct 20–26, screenshots):** 26 clicks, $142, CPC ~$5.48, 1 conversion (likely a contact_click; no wrap-quote form since Devin 10/19). Impression share 18%→34%. Campaign "Eligible (Limited) — limited by search VOLUME", not budget. Pause rule now fires 11am–4:44pm and didn't fire 10/26–27 → $16 lasts most/all day. **Decision: keep $16 + Maximize Conversions; do NOT apply "AI Max" or "Add 11 keywords".** Search terms all relevant wrap shoppers (no negatives needed). Landing pages: /vinyl-wrap 17 clicks, #pricing 6, cost blog 2, ppf#pricing 1. Diagnosis: page, not ads → pushed `c0b216b`: hero price line ($3,500 / $399), "See Pricing" hero button, CTA row under pricing (Get My Exact Price → #quote, Text Us a Photo → sms), last name + email now optional, Tesla Model 3 placeholder. Re-check same 3 screens ~3 Nov.

**Open items (priority):**
1. ~~Ads budget decision~~ — settled 27 Oct (above). "Re-enable morning" ~7:45am + "Pause at $16/day" ~9:44am ⇒ ads only show ~2h/day. Options: raise the cap (e.g. $25–30/day) or keep $16 and spread it (ad schedule, or Maximize Clicks with $8 CPC cap). Bidding = Maximize Conversions is Ali's choice — don't change it unless he says. The 26 Oct ads review: no record it happened — do it with Ali (read Ads numbers via alert emails or computer-use screenshot; Claude can't load ads.google.com in the extension).
2. WeddingPro: reschedule or drop (above).
3. **Wrap city pages (Ace Task 1):** Ali wants FRESH, different photos per page — do NOT reuse hub/GBP photos. In `images/wraps/_raw/` (gitignored): `matte-black-bentley-continental-gt/` (7) + `color-shift-purple-corvette-c8/` (5; IMG_4486 plate already blurred). Bentley rear shots (4398, 4400) show a "Luxury Auto Leasing" dealer plate frame — crop/blur before use. Ali is shooting more (before shots wanted). When there's enough for unique photos per page: process per §2 (q82 jpg+webp, ≤1448px, `<picture>`), place, give Ali the push command.
4. Next GBP post = holiday rentals blog (`/blog/holiday-exotic-car-rental-orange-county`); no phone number in text; button = Learn more.
5. Referral program: "Referred By" field is live; credit tracker NOT built.
6. Follow up the 3 rental leads above if Ali wants (he usually texts leads himself — ask).

### ✈️ START HERE — HANDOFF 20 OCT 11:30am. ALI TRAVELING WED 21 – SUN 25 OCT (MACBOOK ONLY)
**New chat, first message:** "Read HANDOFF.md in the First Class Exotics repo and start with the START HERE section."
**Where the repo is:** shop iMac `~/Desktop/First Class Exotics` · MacBook `~/firstclassexotics` (branch `main`, verified synced 19 Oct). Before any work: `git pull origin main`. Ali pushes from Terminal himself — give him the full copy-paste command (cd → `rm -f .git/index.lock` → `git pull origin main` → `git add <files>` → commit → push).
**While traveling:** the shop iMac stays ON, awake, with Chrome + the Claude desktop app open. Scheduled tasks (lead calendar sync, inbox monitors, watchdog) only run there. A Claude chat opened on the MacBook can still reach the iMac's files (tested 19 Oct 4:32pm ✅). Both Chromes have the Claude extension (Browser 1 = MacBook, Browser 2 = iMac).

**Ali's working rules (still in force):** do the work, don't ask permission step by step · drafts only, never send email/texts as Ali · never touch Wix DNS · prices only verbatim from the hub · warranty: OK to say "available on select films — ask which", NEVER a length · no faces/plates in content without consent.

**Done 19–20 Oct (all pushed + live unless noted):**
- 3 blog posts live, indexing requested in Search Console for all 3: `/blog/holiday-exotic-car-rental-orange-county`, `/blog/ppf-vs-ceramic-coating-vs-vinyl-wrap`, `/blog/tesla-roadster-2026-unveiling` (hero = real Roadster photo Ali supplied, "Photo: Tesla").
- `/vinyl-wrap` FAQ complete at 10 Qs (HTML + FAQPage schema): rental while wrapping · film brands (3M, Avery Dennison, Inozetek, KPMF, Oracal; PPF XPEL, STEK) · ceramic coating lasts 2/3/4 yrs by stage · warranty on select films.
- Google Business Profile post LIVE 19 Oct 5:23pm (PPF vs ceramic vs wrap, chrome Huracan photo, Learn more → blog). 10 wrap photos for the gallery are in iMac `~/Desktop/GBP photos - wraps/` (also sent in the 19 Oct chat).
- WeddingPro / The Knot sales call ACCEPTED: **Tue 27 Oct 10–10:30am**, Vivian Yorke (vyorke@theknotww.com), Meet link in Ali's calendar; she emailed a pre-meeting deck 19 Oct. Printed question sheet = iMac `~/Desktop/WeddingPro_Call_Questions.pdf/.docx` (not in repo). Advice: fact-finding only, get real OC Transportation lead counts, no 12-month lock, don't sign on the call. They have a class action + heavy vendor complaints about fake leads.

**Google Ads (Wraps - Search - OC, acct 248-826-1812):**
- Bidding = Maximize Conversions (Ali's choice after the Google rep call — leave it). Ads review already scheduled Mon 26 Oct.
- 🔴 **Pattern, 2 days running:** "Re-enable morning" turns ads on ~7:45am, "Pause at $16/day" fires ~9:44am (19 + 20 Oct). **Ads only show ~2 hours a day.** Decision for Ali (not made): raise the daily cap, or keep $16 and spread it (ad schedule / Maximize Clicks with the $8 CPC cap). Bring it up at the 26 Oct review.
- **Lead from the site:** Devin Fitzgerald, 19 Oct 8:59am, 2024 Hyundai Kona SE, matte black (wrap-quote form). Ali emailed an estimate 19 Oct 10:52am. **No reply as of 20 Oct 11:30am** → draft a follow-up for Ali if still quiet.
- Claude can't load ads.google.com / search.google.com / business.google.com through the Chrome extension (hangs). Workarounds: read Ads numbers from the Google Ads alert emails in Gmail, or Ali brings the Ads tab to the front and Claude reads it via computer-use screenshot (Chrome is view-only). Google actions = Ali clicks, Claude gives the exact steps/copy.

**Open items (priority):**
1. ✅ Devin: Ali is talking to him directly (20 Oct 2:22pm). Follow-up draft in Gmail is unneeded — Ali to delete it. Closed.
2. ✅ 20 Oct 2:22pm: Ali uploaded the wrap photos to the GBP gallery (satin Tesla, McLaren, Escalades, etc.) — showing PENDING Google review. Nothing to do; check they went live in a day or two.
3. Ads review Mon 26 Oct + the 2-hours-a-day budget decision.
4. WeddingPro call Tue 27 Oct.
5. Next GBP post (week of 26 Oct) = holiday rentals blog; no phone number in post text (Google rejects it), button = Learn more.
6. Real wrap photos on the 10 `vinyl-wrap-*` city pages (still stock) — Ace Task 1. **Ali decided 20 Oct: do NOT reuse hub/GBP photos — wants fresh, different shots per page.** Waiting on new job photos from Ali (drop in `images/wraps/_raw/`). ✅ 20 Oct 5:52pm: first 12 in — `_raw/matte-black-bentley-continental-gt/` (7: front 3/4 marina sunset, mirror detail, rear 3/4 ×2, door open/interior, side 3/4 by fence, head-on) + `_raw/color-shift-purple-corvette-c8/` (5: front 3/4 ×3, rear-quarter detail, rear 3/4 at jetty). IMG_4486 plate BLURRED. Bentley rear shots show a 'Luxury Auto Leasing' dealer plate frame (no plate number) — crop or blur before use. Not yet processed/placed; no before shots yet.
7. ✅ 20 Oct 12:26pm: Ali fixed his email signature to match GBP + site ("Ste A4"). Closed.

### 📝 19 OCT 12:30pm — 3 NEW BLOG POSTS (built, NOT pushed until Ali runs the git command)
- `/blog/holiday-exotic-car-rental-orange-county`: Thanksgiving→NYE rental guide. Uses only FAQ facts (25+, insurance verified by us, same-day before noon, 20–35% multi-day, FIRSTCLASS15, from $799/day, /gift).
- `/blog/ppf-vs-ceramic-coating-vs-vinyl-wrap`: prices verbatim from the hub. No warranty, no ceramic lifespan, no film brands beyond 3M.
- `/blog/tesla-roadster-2026-unveiling`: Oct 15 Roadster event (sources: CBS News, Fox Business; cited in post). Deposit amounts left out on purpose because the sources disagree. Pivots to SF90/750S/SVJ rentals + Tesla wraps.
- 3 cards at top of `/blog`, sitemap +3 (`/blog` + `/vinyl-wrap` lastmod 2026-10-19), PPF post linked from the hub guide line.
- ⚠️ `chrome-lamborghini-huracan-02` and `-04` are the WHITE before shots, not chrome. Use 01/03/05 for chrome.
- 12:55pm: Tesla post hero/og/card swapped to the actual Roadster photo Ali supplied (`images/blog/tesla-roadster-2026/`, credited "Photo: Tesla").
- 1:15pm: Ali: "what customers do during the 3–5 days" is NOT a FAQ. Instead added wrap FAQ "Can I rent a car while mine is being wrapped?" → yes, from our fleet (HTML + FAQPage schema on /vinyl-wrap). Also added "What film brands do you use?" (Ali 1:20pm OK'd naming brands for SEO: 3M, Avery Dennison, Inozetek, KPMF, Oracal; PPF XPEL, STEK). 1:25pm Ali answered the last two → FAQ added: ceramic lasts 2/3/4 years depending on the stage/package; warranty "available on select films we offer — ask which films carry it" (NO lengths). 🔴 WARRANTY RULE UPDATED: OK to say warranty is available on select films (ask which); still never state a length/years. All §10 item 5 FAQ facts now answered.
- 1:11pm: All 3 posts pushed (263362f) and Ali requested indexing for all 3 in Search Console.
- Build script: `Claude outputs/build-oct19-posts.py` (untracked).

### 🤝 16 OCT 12:20pm — REFERRAL PROGRAM LAUNCHED (49 emails sent from ali@firstclassexotics.com)
- Diagnosis first: Google ranking is fine (#1 Maps Costa Mesa, ~#2 organic "exotic car rental Orange County"). Website leads steady (~30 Jul / 29 Aug / 19 Sep / 10 Oct 1–14). Ali texts every lead himself. **Square is NOT the revenue source** — use Adobe Sign contracts (`from:adobesign.com subject:"is Signed and Filed"`) to count rentals: ~15 Jul / 11 Aug / ~16 Sep / 6 Oct 1–15. Big dependence on repeat clients (Juan Aldana 7, Kevin Hernandez 7, Lilli G 4, Anthony Fletcher 3).
- Banner "starting at $799/day" already exists (index.html ~line 805); no per-car prices.
- **Offer (Ali approved $150):** referrer gets **$150 off next rental per friend who books, no limit**; friend gets **15% off first rental** (same as FIRSTCLASS15) by mentioning the referrer's name.
- Sent 16 Oct ~12:20pm: subject "Something just for my regulars" → 11 regulars; "A thank-you from First Class Exotics" → 38 past clients (all contract signers May–Oct; joint contracts got one email to both). 0 bounces at send time.
- ✅ 16 Oct: added optional **"Referred By"** field (`name="referred-by"`) to the booking form in index.html, just above Occasion. submission-created.js now puts it in the Pushover alert ("Referred by: X") and prepends it to FCE OS lead notes (source stays 'Website'). Netlify picks up the new field on deploy. **Local until Ali pushes.** Credit tracker not built.

### 📊 15 OCT 10:30am — ADS REVIEWED (read-only). BIDDING IS MAXIMIZE CONVERSIONS — ALI'S CHOICE, LEAVE IT.
- Oct 14 changes (Ali's login, during/after Google support call): 1:21pm bidding → **Maximize conversions** (learning); 1:35pm 1 negative phrase kw (Car Wraps); 1:39pm 2 ad groups paused; 1:43pm applied recommendation rewrote Car Wraps RSA; 1:54pm 1 phrase kw paused (Ceramic); 2:03pm **10 broad + 8 exact kws added** to Car Wraps (from the 14 Oct keyword list).
- Optimization score 74%→93% = from accepting recommendations, not performance.
- Oct 8–14: 631 impr / 43 clicks / $94.35 / avg CPC $2.19 / **1 conversion (first ever, ~Oct 12)**. Budget $16/day + both rules intact. Old Smart campaigns still paused.
- ⚠️ Ali: the Google rep told him NOT to switch back; he wants to watch a few days. **Do not change bidding unless Ali says so.** Monday Oct 19 9:45am check scheduled. Watch for impressions <~20/day (Oct 8 collapse pattern).
- "Confirm it's you" = just a pop-up on save; click Confirm + approve on phone. Not a pending task.
- Goldlinx: Nic's profile is VERIFIED and live on Maps (hours, phone, site, photo). To do for Nic: description, 10+ photos, ask for reviews; website link appears twice.
- Made 2 fillable estimate PDFs for wraps (FC Wraps logo) in chat: detailed Model X version + simple version modeled on Street Driven Garage invoice. Not in repo.
- Chrome note: Google Ads pages time out for the Claude extension's page reading; workaround = navigate with the extension + read the screen via computer-use (Chrome, read-only).

### 🧭 14 OCT 2pm — END OF SESSION (covers 12–14 Oct). START HERE.
- **Ads check 12 Oct ~1pm (read-only, nothing changed):** "Wraps - Search - OC" running, Maximize clicks / $16/day. Both rules ran on schedule ("Re-enable morning" 7:46am, "Pause at $16/day" hourly). Oct 5–11: 468 impr / 38 clicks / 8.1% CTR / $120.79 (~$17/day), **0 conversions** (11 actions set up, none recorded yet). Billing: balance $77.27, next auto-pay Nov 1, Visa ••6616.
- ⚠️ Old Smart campaign "#1 Exotic Rental Company" still has a **$20/day** budget (not serving). If ever re-enabled it breaks Ali's $16 limit — lower it or leave it off.
- Google flags: wrap ad strength **poor**; "2 ad groups have no ads" = PPF + Chrome Delete (paused on purpose — leave).
- ❓ Google Ads **"Confirm it's you"** (deadline was Oct 12) — still NOT confirmed done. Ask Ali / check the bell.
- **Next on ads:** clicks but no leads → review the landing page the ads send to + rewrite ad text (strength "poor").
- **Site check 12 Oct:** homepage loads, all 24 internal links 200, sitemap/robots/fce-analytics.js 200, gtag running, Goldlinx strip + all 5 images (jpg+webp) 200. Only console error was a crypto-wallet Chrome extension, not the site.
- **Goldlinx on Google Maps (12 Oct):** listing EXISTS and is public — "Goldlinx Jewelry", Jewelry store, 2060 Placentia Ave, Costa Mesa 92627, goldlinxjewelry.com, (949) 467-4136, 7 photos, **no hours, no reviews**. Nic was struggling to set up a profile → told him NOT to make a new one (duplicate risk); sign in at business.google.com with the right Google account, or claim via Maps "Own this business?" + video verification; then add hours (by appointment), description, photos, ask for reviews. Unknown whether Nic has ownership yet.
- **Sara's studio (12 Oct, investor meeting day):** made 3 printable PDFs in chat — reformer room equipment/space, full business-plan summary (7 pages, updated with Sara's real equipment quote), retail rent by city (Costa Mesa / Newport / Irvine / Tustin / Santa Ana). **Kept out of the repo on purpose** (personal docs). The Claude Doc business plan has NOT been updated with the new equipment numbers yet — offer to do that.
- **Git:** this file + the Oct 9/10 handoff edits are local-only until Ali pushes.


### 🔧 9 OCT 10:25am — BIDDING WAS SWITCHED TO "MAXIMIZE CONVERSIONS" → ADS NEARLY STOPPED. FIXED.
- Change history: Oct 6 1:52pm (Ali's login, during the Google support call) bidding changed Maximize clicks → **Maximize conversions**. With 0 recorded conversions, serving collapsed: Oct 8 = 40 impr / 1 click / $1.18; Oct 9 morning 2 impr.
- ✅ Ali reset it 9 Oct ~10:25am: **Maximize clicks, $8 max CPC, $16/day** (verified by Claude). Switch to Maximize conversions only after ~15–30 real conversions.
- Ali: "I don't want to spend a lot yet" — wants ≤$16/day. Google can spend up to 2× daily budget on single days; monthly cap ≈ $486. ✅ DONE 10 Oct 10:46am (Ali: "do it yourself"): 2 automated rules in Tools → Bulk actions → Rules. **"Pause at $16/day"** (ID 62144511): pause campaigns where name contains "Wraps - Search - OC" AND Cost > $15.99, hourly, data from today. **"Re-enable morning"** (ID 62124553): enable same campaign daily 7–8am. Cost data lags 1–3h so a day can land ~$17–20. ⚠️ To truly stop the ads, pause BOTH the campaign and the "Re-enable morning" rule. Oct 9 after bid fix: 73 impr / 4 clicks / $16.83.

### 🌙 8 OCT 4:45pm — END OF DAY. START HERE NEXT SESSION.
- **Live today:** Goldlinx partner strip + Occasions proposal line + footer link (cc1c314); Orange County city-card fix (cc84e0f); homepage recrawl requested. Site checked live — all good.
- **Ads:** running on Car Wraps + Ceramic only (Ali's 2-ad test). Oct 1–7: 136 impr, ~14 clicks, $67.90, 0 leads. Tracking now covers ad calls + quote form + site phone/text taps. Rule of thumb: worry only if ~$250 spent with zero calls/quotes. Sunday ads check task still scheduled. ⚠️ Google Ads "Confirm it's you" deadline Oct 12.
- **Goldlinx open items:** Nic's engagement-ring photo (swap for dagger tile), optional 6–10s jewelry video loop, ask Nic to add Goldlinx GA4 + Costa Mesa/address/phone/schema to goldlinxjewelry.com. Relit photo of Nic: `Desktop/FC videos/Goldlinx/nic_relit.jpg`. Mockup: https://claude.ai/artifact/Pak1MamjoWFvv3equYBUpe
- **Still pending from before:** consent on kid/detailer/customer-face clips; Sara's IG handle + studio name for her reel end cards.
- **Chrome:** after any Mac restart, click the Claude extension and sign in (it logs out → "sign in needed" → constant disconnects). Keep Claude's Chrome window visible, not buried.

### 📞 8 OCT 2:35pm — ADS CONVERSION TRACKING: SITE PHONE/TEXT TAPS NOW COUNT
- Checked: account **Call reporting = ON**; "Calls from ads" (call button on the ad) already Primary in the Phone call leads goal. Quote form = GA4 `generate_lead` (Primary).
- ✅ Added: GA4 key event **`contact_click`** (every tel:/sms:/mailto:/wa.me tap on the site, fired by `js/fce-analytics.js`) imported into Google Ads as **"First Class Exotics (web) contact_click"**, goal **Contact** (account-default, Primary), count **One** per click, 90-day window. So an ad click → site → tap to call now counts as a lead.
- Status as of Oct 8: all actions "No recent conversions" (0 leads so far, ~14 clicks / $67.90 Oct 1–7). Do NOT click Google's "Optimize performance" or "Fix ads" (PPF + Chrome Delete paused on purpose).
- Claude Chrome extension had logged out after the Mac restart ("sign in needed") — that was the cause of the morning disconnects. Ali signed back in 2:28pm.

### 💎 8 OCT — GOLDLINX JEWELRY STRIP: MOCKUP ONLY, NOT IN THE REPO
- Idea: help Nic (Goldlinx, jeweler working out of the shop, site **goldlinxjewelry.com**, by appointment) get clients from FCE traffic. Ali wants a mockup before anything touches the live site.
- Mockup (private artifact): https://claude.ai/artifact/Pak1MamjoWFvv3equYBUpe — 3 add-ons: (1) one line on the Occasions → Birthdays card about proposals/rings, (2) a "Goldlinx Private Jeweler" strip with 4 photos (FC initials, SPARQ, prosthetic leg, dagger) placed just ABOVE the "Find Us / Come See Us in Costa Mesa" section, button "Book a Private Appointment", (3) footer link "Partners: Goldlinx Jewelry" under Navigate. Photos in Claude's scratch only — not yet in the repo.
- ✅ Ali confirmed 8 Oct: referral code **FCE26 = 10% off, NOT valid on watches.**
- Tracking plan: links to goldlinxjewelry.com carry `utm_source=firstclassexotics&utm_medium=referral&utm_campaign=occasions|shop_strip|footer`; add a `goldlinx_click` GA4 event in `js/fce-analytics.js`; FCE26 redemptions = proven sales.
- Rules: keep Goldlinx OFF the nav, hero, booking and `/vinyl-wrap` (ads landing page). `/exoticlinx` stays a 404 (old collab). Nothing goes live until Ali says "push it."
- ✅ BUILT INTO index.html 8 Oct ~3:50pm (Ali: "add this to the site"): `#goldlinx` section just above `<!-- FIND US -->` (logo + 4 tiles, images in `images/goldlinx/` jpg+webp), `.occ-gl` line under the Occasions grid, footer Navigate link "Partners: Goldlinx Jewelry". CSS block "Goldlinx partner strip" sits just above the cursor `@media` rule. New GA4 event `goldlinx_click` (param `link_placement` = occasions|shop_strip|footer) in `js/fce-analytics.js`. Sitemap homepage lastmod → 2026-10-08. Links are normal (followed) — Ali hasn't said Nic pays referrals; if he ever does, add `rel="sponsored"`.
- ✅ LIVE 8 Oct 3:50pm (cc1c314). ✅ Homepage recrawl requested by Ali 8 Oct 3:59pm ("Indexing requested"). Do not resubmit.
- 🔧 Also fixed 8 Oct (cc84e0f): homepage "We Come to You" Orange County card had links nested inside a link (since 793898d, 24 Jul) → card rendered broken/shifted. Outer `<a>` is now a `<div>`; "Orange County" title is the link. Never put `<a>` inside `.city-card` links again.
- Video loop optional (6–10s, muted) if Nic sends footage.

### ✅ 6 OCT 9:55am — WRAP ADS ARE LIVE
- Google support's backend fix worked. **Today so far (Oct 6, by ~9:50am PT):** 56 impressions · 5 clicks · 8.9% CTR · avg CPC $5.03 · spend $25.14 · 0 conversions yet. (Google can spend up to 2× the $16 daily budget on busy days; monthly cap ≈ $16 × 30.4.)
- By ad: Car Wraps original ad 5 clicks/13 impr (38% CTR); Ceramic 21 impr; Car Wraps new ad 18 impr; Chrome Delete 4 impr; PPF 0 so far.
- Good search terms: "car wrap", "tesla wrap colors", "car wrap near me", "how much to wrap a tesla model 3", "how much does car wrap cost", "c8 wrap cost".
- **Negatives added Oct 6:** spray (broad), headlight (broad), "quick acting" (phrase), "glass coating" (phrase) — blocking DIY ceramic-spray/headlight shoppers.
- Watch: ceramic group pulling product/DIY searches; CPC ~$5; no conversions tracked yet (conversion tracking card still says not reporting). Next check: weekly Sunday ads task.
- **6 OCT ~2pm — Ali paused 3 of 5 ads on Google support's advice** ("competing with yourself"). Per Ali's screenshot 2:21pm: **ENABLED = Car Wraps ORIGINAL ad (17 impr / 2 clicks) + Ceramic Coating ad (10 impr / 1 click).** **PAUSED = Car Wraps 2nd ad, PPF ad, Chrome Delete ad.** ⚠️ PPF and Chrome Delete each had only that one ad → those two ad groups are now NOT serving at all; the whole $16/day goes to Car Wraps + Ceramic. Ali's call: run it like this a couple of days, then compare. Do NOT re-enable without Ali.

### 📱 6 OCT 4:30pm — 3 NEW REELS (Ali was out of reels)
- In `Desktop/FC videos/Reels to post/New - Oct 6/` + sent in chat for phone download: **FCE_14_Pick_Your_Color** (pink AMG GT / satin McLaren / baby-blue Huracán / red F8 / white 296, "comment your color"), **FCE_15_Garage_Reveal** (black Huracán shop reveal, hook "POV: you told her the surprise is in the garage"), **FCE_16_Own_vs_Rent** (911/GT3 RS/F8/720S/Dawn/Huracán, "Owning one: payments, insurance, depreciation. Renting one: just the fun part."). Scripts + segments in `FC videos/_cut/oct6/`. Avoided known face/plate frames; kid clip (7741) + detailer clip (9712) still unused pending Ali's OK.
- Ali dropping NEW clips into `NEW CAR VIDEOS - drop here/` for the next batch.
- **6 OCT 5:50pm — batch 2 from Ali's 10 new clips** (IMG_0215/0310/0577/0583/0683/0687/0688/0701/0703/0721 — AirDropped to iMac Downloads, copied into the drop folder): **FCE_17_Day_or_Night** (DAY/NIGHT labels, punchline "Night wins. Fight me."), **FCE_18_Just_Looking** (night shop clips, "Me: I'm just gonna LOOK at the cars tonight" → "...and then I booked it"), **FCE_19_Tell_Me_OC** ("Tell me you're from Orange County without telling me" → "Tag someone who gets it"). New `final2.sh` in `_cut/oct6/` adds a red punchline box before the end card. ⚠️ IMG_0701 (16–24s) and IMG_0703 (11–24s) show a customer's face — not used; need Ali's OK. AirDrop from the iMac found **no people** (Ali's phone not nearby/awake) — files were sent in chat instead.

### 📱 7 OCT 4:20pm — 5 NEW FCE REELS FROM ALI'S BIG CLIP DUMP (~40 clips)
- Ali added ~40 clips to `NEW CAR VIDEOS - drop here/` 7 Oct (drone convoy on coastal hill road IMG_0810–0812, Lambo Spyder coastal POV IMG_9542, R8 freeway rollers IMG_6990/6992, sunset McLaren IMG_1164/1168, Huracán dry-lake sunset IMG_1844/1845, desert IMG_6246, night/smoke shop IMG_3405, white 458 night IMG_4402, McLaren night IMG_9775, Ali on camera: `first class | 91&up reel 2/3`, `joined_video_…`, IMG_5212 showroom/ring). Contact sheets + map in `FC videos/_cut/oct7/` (map.txt = vNN → filename).
- ⚠️ Other people's productions in the folder: TECC (tecc2/tecc3, video.MOV = NFT club promo — NOT usable), 91&UP beverage ad (IMG_5003), gothicmochaslambo3. Ali said "use all the videos"; the 5 reels below use NO TECC/NFT/91UP-ad/gothicmocha footage. Ask before using those.
- Reels in `FC videos/Reels to post/New - Oct 7/`, AirDropped ✅ 4:21pm: **FCE_20_Weekend_vs_Ours**, **FCE_21_Booked_The_Lambo**, **FCE_22_Run_A_Rental** (Ali on camera, "Since 2014"), **FCE_23_Golden_Hour**, **FCE_24_After_10pm** (end card "Open daily 8am-10pm"). New `seg.sh` in `_cut/oct7/` = blurred-bg fit for any orientation + mute flag for pro-edited sources.
- Meta AI growth advice reviewed 7 Oct: agreed on OC-location shoots, Ali on camera, creator collabs, tagged-renter discount (needs #ad disclosure + face consent). Target audience = renters first, then OC locals. Next footage ask: sunrise cold start, 4-car lineup, PCH POV, Fashion Island valet arrival, Ali "3 things before you rent", customer reactions w/ OK, Balboa night.

### 🟣 7 OCT — 3 PILATES REELS FOR SARA (separate from FCE)
- Ali dropped 5 of Sara's reformer clips (IMG_0189/0275/2749/2750/2755) into `FC videos/NEW CAR VIDEOS - drop here/`. Reels in `FC videos/Reels to post/Sara Pilates - Oct 7/`: **SARA_01_Pick_Your_Level** (Level 1–5 labels, "Level 5 is a personality"), **SARA_02_Just_8_More** ("When she says 'just 8 more'" → "It was not 8 more."), **SARA_03_Your_Sign** ("This is your sign to start reformer Pilates"). Cream/brown Lora-font style matching her studio plan look. Scripts in `FC videos/_cut/sara/` (seg.sh mode `l` = blurred-background fit for sideways clips; 0189 and 0275 need it).
- IG research 7 Oct: winning Pilates formats = "levels" progressions (pilatestv 16K likes), relatable humor text hooks ("brave face leaving class", "hold it 10 more seconds"), group-sync clips, saveable class plans ("full class on one red spring — save this").
- End cards carry NO handle/brand — Sara's IG handle + studio name still TBD.
- AirDrop: ✅ delivered 2:56pm after a retry. **AirDrop recipe (computer use, Finder):** window 1 = reels folder (select all), window 2 = Go → AirDrop (⌘⇧R; if 'No People Found', click another sidebar item then ⌘⇧R again to rescan while Ali's phone is unlocked). Then ONE `left_click_drag` from a selected file onto 'Ali Hojat' → shows 'Waiting…' → Ali taps Accept. Manual mouse_down/move/up drags often fail silently.

### 🏠 5 OCT 6pm — WORK-FROM-HOME QUICK START (SUPERSEDED by the 19 OCT TRAVELING section above)
**Open items (priority order):**
1. **Wrap ads ("Wraps - Search - OC", acct 248-826-1812, campaign 24298777862)** — 0 impressions Oct 1–5. Ali completed advertiser verification + called Google support Oct 5; rep did a backend fix, expects serving by Tue Oct 6. Claude scheduled check Tue Oct 6 9:52am PT (runs on the SHOP iMac — needs it on + Claude app open). If still 0 → call 1-866-246-6453 again, reference Oct 5 case. Details in the 4 OCT + 5 OCT sections below.
2. **Instagram (@1stclassexotics)** — 5 new reels ready on shop iMac: `Desktop/FC videos/Reels to post/New - Oct 2/` (FCE_09–13), already AirDropped to Ali's phone, captions in chat + 2 OCT section. Post order: 13, 10, then 11/12/09. Waiting on Ali OK for: drivers' faces in Reel 09, kid-in-Lambo clip (IMG_7741), detailer clip (IMG_9712).
3. **Weekly Sunday 4:48pm IG prep task** + **Sun 9am ads check task** still scheduled (scheduled tasks list in Claude).
4. **Sara's Pilates studio plan** — Ali asked to get back to it (not started this week). Plan doc: https://claude.ai/code/artifact/22a1d075-cc45-4685-b620-a5baf716da1f
5. **IG phase 2:** personal @hustlinali plan — not started.

**Where things live:**
- Raw car clips: shop iMac `Desktop/FC videos/NEW CAR VIDEOS - drop here/`. Reel scripts: `Desktop/FC videos/_cut/new/` (seg.sh / end.sh / final.sh). These folders are on the SHOP iMac only — from the MacBook, Claude can't reach them unless that Mac is linked; easiest is AirDrop/attach clips in chat.
- IG growth plan doc (Claude Docs): "FCE Instagram Growth Plan".
- Google Ads: Ali's Chrome, Claude extension must have site access to ads.google.com (puzzle piece → Claude → Allow) and Claude's Chrome window must NOT be minimized.

**Facts confirmed by Ali Oct 5 (OK to use in ads/posts):** callback within 2 hours · 5.0 stars on Google · most wraps done in 3–5 days · free wrap quote. Wrap prices only verbatim: $3,500 sedans · $4,500 SUVs · $399 chrome delete/partial · $2,400 PPF front · $4,600 PPF full · $599 tint · $699 ceramic. NO warranty mention anywhere.

**To resume on the MacBook:** `cd` into the First Class Exotics repo → `git pull` → open Claude → "Read HANDOFF.md, start with the 5 OCT work-from-home section."

### 🔧 5 OCT — WRAP ADS STILL 0 IMPRESSIONS (day 5)
- Checked Mon Oct 5 ~1pm: **0 impressions / $0 Oct 1–5** (incl. today). New Car Wraps + PPF ads = Eligible, strength Pending. Diagnostics still "Eligible (Limited)"; Account/Budget/Goals/Audiences all ✅.
- Ad preview & diagnosis (Costa Mesa, "car wrap" — an exact keyword): "No keywords in your account matched your query" → Google isn't entering the campaign in auctions at all.
- Ruled out further: campaign negatives (89, none block wrap terms), no shared negative lists, no account-level negatives, account status Active, billing OK.
- **Most likely blocker: 3 open account issues in Admin → Policy → Summary:** (1) EU political ads status confirmation, (2) Advertiser verification – organization details, (3) Confirmation of advertising funding source. Claude did NOT fill these (they need Ali's business/payer details). **Ali to complete all 3 (Admin ⚙️ → Summary → Start)**, plus the 2-Step "Confirm it's you" before Oct 12.
- If still 0 after those: call Google Ads support 1-866-246-6453 (acct 248-826-1812).
- **UPDATE 5 OCT 4:15pm:** Ali completed all 3 account items (advertiser identity verified as Alireza Hojatkashani; EU political ads = No; Ads funded by = First Class Exotics LLC; agency/client flow removed). Ali called Google Ads support — rep made a **backend fix** and confirmed ads look good; expected to start serving by **Tue Oct 6**. Claude re-checks Tue 9:52am PT (scheduled task). If still 0 Tue afternoon → call back and reference today's case.

### 🔧 4 OCT — WRAP ADS 3-DAY CHECK: 0 IMPRESSIONS → FIXES APPLIED
- **Finding:** "Wraps - Search - OC" had **0 impressions / $0 spend Sep 4–Oct 3** despite Status Eligible. Ruled out: billing (card on file, no failures), locations (all OC cities), schedule (8am–9pm daily), approvals (all ads + wrap/ceramic/chrome/PPF keywords Eligible; tint off because ad group paused on purpose).
- **Google's diagnosis:** "Your new campaign is only eligible to serve to a limited audience" → status **Eligible (Limited)**. Campaign diagnostics: Account ✅, Budget & bidding ✅, Goals ✅, Audiences ✅, **Ads ⚠️ — "Car Wraps ad group limited by incomplete ads (ad strength)"**, each ad group had only ONE ad.
- **Fixes done Oct 4:**
  1. Removed conflicting negative "how to" (was blocking keyword "how much to wrap a car") — Ali clicked Apply.
  2. Opted into Google Search Partner Network (Search Partners card gone from Recommendations — confirm in Campaign settings → Networks).
  3. **Added a 2nd responsive search ad to Car Wraps** (15 headlines/4 descriptions, verbatim site prices: $3,500 sedans / $4,500 SUVs / $399 chrome delete / $2,400 PPF front; no warranty) — saved, "no policy issues".
  4. **Added a 2nd responsive search ad to PPF** ($2,400 front / $4,600 full / $699 ceramic; no warranty) — ad strength **Excellent**, saved, "no policy issues". Final URL = /vinyl-wrap (has #pricing incl. PPF).
  - Did NOT apply Google's "Add new keywords" (35 untested) and did NOT change bids/budget ($16/day Max clicks).
- **Ad preview tool** said "no keywords matched" even for "car wrap" — likely because campaign was Limited. Re-check Oct 5–6.
- **If still 0 impressions by Tue Oct 6:** Ali to call Google Ads support 1-866-246-6453 re: account 248-826-1812, campaign Eligible (Limited) with 0 impressions.
- **Claims in ORIGINAL Car Wraps ad — CONFIRMED TRUE by Ali (Oct 5):** "Callback Within 2 Hours", "5.0 Stars on Google", "Most Wraps Done in 3-5 Days", "Get Your Free Wrap Quote". OK to use in ads/posts. 2-Step Verification already on since 2023 — just click Confirm (not Skip) on Google Ads prompts.
- **Google "Confirm it's you" prompt** appears on saves — Claude clicked Skip. Google says skipping stops working **Oct 12, 2026** → Ali must complete the 2-Step confirm himself before then.
- **Chrome note:** Claude extension needed site access for ads.google.com (granted Oct 4 via puzzle-piece → Claude). Claude's Chrome window must not be minimized or pages won't load for it.
- Conversion tracking: action exists but no conversions yet (expected with no traffic).

### 📱 2 OCT — IG UPDATE: REEL RESULTS + 5 NEW REELS FROM NEW FOOTAGE
- **Reel 01** (POV 9am meeting cancelled, Ferrari POV), at ~19 hrs: 4,627 views (83% non-followers), 69 likes, 8 comments, 7 shares, 4 saves, +1,064 FB views. **0 follows** → reach is good, conversion to follows is weak. Next reels need a stronger "follow for…" ending + pinned comment with booking link.
- **Reel 02** (HOA meeting, Cullinan) — Ali posted it himself Oct 2 (collab w/ @hustlinali). At 3 hrs: 2,092 views (86% non-followers), 40 likes, 4 shares, 1 follow. Faster start than Reel 01. Only comment is spam self-promo → hide/delete.
- Comment reply drafts for Reel 01 were sent to Ali in chat (not posted — never post replies/DMs as Ali).
- **New footage folder:** `Desktop/FC videos/NEW CAR VIDEOS - drop here/` — Ali drops raw phone clips here; Claude cuts reels from it. 19 clips added Oct 2 (Lambos, Ferraris, McLarens incl. MSO 720S, GT3 RS, Rolls Dawn, pink AMG GT, 911 Cab, pro "Exotic_Cars_Justin_3" footage).
- **5 new reels made + AirDropped to Ali Oct 2** — saved in `Desktop/FC videos/Reels to post/New - Oct 2/`:
  - FCE_09_Pickup_Day (pull-out montage, 8 cars) — ⚠️ drivers' faces briefly visible in 2 black Huracán clips; waiting on Ali OK or swap.
  - FCE_10_Pick_Your_Ferrari (numbered 1–4, "comment your number")
  - FCE_11_Pick_Your_Lambo (numbered 1–4)
  - FCE_12_Weekend_Lineup (pro footage montage)
  - FCE_13_Wait_For_Interior (MSO 720S blue interior reveal)
  - Recommended posting order: 13, 10, then 11/12/09. Captions sent to Ali in chat. Reels have car audio only → Ali adds trending audio in-app.
- **Waiting on Ali's OK before cutting:** IMG_7741 (kid climbing into yellow Lambo — needs parent OK) and IMG_9712 (guy detailing black Huracán in shop — is it Ali/team?).
- Reel build scripts live in `Desktop/FC videos/_cut/new/` (seg.sh, end.sh, final.sh — end card uses FC logo on black + firstclassexotics.com). Overlay text: no emojis (font can't render them).
- Posting is still phone-only (IG web video upload hangs) → AirDrop via Finder is the delivery route.

### 📱 1 OCT — INSTAGRAM GROWTH WORKSTREAM STARTED (@1stclassexotics)
- Plan doc: "FCE Instagram Growth Plan" https://claude.ai/code/artifact/47f32dd7-b68f-4b37-b459-831133652904 — audit, Monza/Jungle breakdown, 30-day calendar Oct 5–Nov 3 (1 post/day: 4 reels Mon/Wed/Fri/Sun + 3 photo posts Tue/Thu/Sat + daily stories), captions, hooks.
- Baseline (Insights, 30 days to 1 Oct): 22,220 views, 63.7% non-followers, 6,991 reached, 432 profile visits, 22 link taps, 15,185 followers. Followers most active 9am–3pm → post 11am–1pm.
- Lesson from competitors: car-only reels cap at 2–4K everywhere; Monza/Jungle millions come from text-hook story/humor/POV reels.
- Reels made from existing footage in Desktop/FC videos: FCE_Reel_01_POV_Meeting_Cancelled.mp4 (POSTED by Ali 1 Oct ~3:15pm), FCE_Reel_02_HOA_Meeting.mp4 (Cullinan, Ali posts 2 Oct). Drafts/cuts in FC videos/_cut/oct/.
- ⛔ POSTING LIMITS: instagram.com web uploader hangs on ANY video uploaded via Claude in Chrome (photos fine). business.facebook.com now allowed in the extension but pages never finished loading for the agent (screenshot/read timeouts). WORKING ROUTE: AirDrop from Finder (computer use) to "Ali Hojat" iPhone → Ali posts reels from phone with captions sent in chat.
- Scheduled task "FCE Instagram weekly prep" runs Sundays 4:48pm PT (needs this Mac on + Chrome open).
- Not yet: Ali's personal account @hustlinali plan (phase 2). Sara's Pilates plan follow-ups still open (below).

### 🟣 29 SEP 5:50pm PT — SARA'S PILATES STUDIO PLAN (separate from FCE — nothing here touches the site)
Ali asked for a business plan for his wife Sara's own reformer Pilates studio. **Done and live as a Claude doc:**
👉 **https://claude.ai/code/artifact/22a1d075-cc45-4685-b620-a5baf716da1f** (open in Claude — edit inline or comment).
**Word copy:** `~/Desktop/Sara Kolk Pilates Studio Business Plan.docx` on the iMac (NOT in this repo — the repo root is published, §11). If Ali is on the MacBook, re-export from the doc: click the doc title → Export → Word.

**The plan (all planning estimates, not quotes):**
- ~2,400 sq ft in Costa Mesa near Newport: **10-reformer room** (2 rows of 5), **separate mat room** (15 mats), **private room** (~12×14 ft, 1 reformer + 1 tower), front desk, **coffee lounge**, 2 restrooms, cubbies/office.
- Equipment Sara picked: **Balanced Body Studio Reformer** (maple; 92.6"L × 26.5"W, 152 lb). 11 total (10 group + 1 private) + a tower.
- Look: white marble (tan veining), warm whites, cream, tan, pale oak, brass; warm lighting (2700–3000K). 5 AI concept renders made in Higgsfield (reformer room, mat room, front desk, lounge, private room) — links in the doc's "Look & feel" section and in Higgsfield history.
- **Cost:** ~$215K to open + $75K reserve = **~$290K all in** (lean version ~$172K).
- **Monthly fixed cost:** ~$25,140 (rent ~$10,800 at $4.50/sq ft all-in, Eastside Costa Mesa) + 3% card fees. Excludes Sara's pay and loans.
- **Pricing:** reformer unlimited $289 (includes mat), 8x $209, 4x $129, drop-in $38; founding unlimited $229 (first 50, locked 12 mo); mat unlimited $149, mat drop-in $25; privates $120 (placeholder — Sara's real rate TBD); intro 2 weeks $79.
- **Break-even:** ~102 reformer members + 30 mat-only covers costs (~month 7); ~132 also pays Sara $6K/mo (~month 10). Year-one target 150 + 40 → ~$41.5K/mo revenue, ~$15K/mo before Sara's pay.
- ⚠️ **Rent is ~26% of revenue — just over the 25% ceiling.** Location price is the biggest lever after how many clients follow Sara. Westside at $3.50 all-in saves ~$2,400/mo.
- Timeline: decide/fund Oct → find space Nov–Dec → lease by mid-Jan → build-out + reformer order Jan–Mar → founding pre-sale Feb–Apr → **open ~Apr 10, 2027**.
- Competitors checked 29 Sep: BODYROK Costa Mesa (opening Oct 2026, $119–$279/mo), The Method (17th St, new), Pilates on Purpose (17th St), Coeur (8 OC studios), Club Pilates Newport.

**Name:** Ali likes **Lumière Pilates** ("bright, welcoming, community"). ⚠️ A *Lumiere Pilates* already exists in the UK (lumierepilates.co.uk). Top suggestion: **Maison Lumière** (no Pilates studio found using it). Others: Lumière Pilates House / Club / Social. Already taken — skip: The Cove (Newport), Golden Hour, Soleil, Luma, Kindred, Sunroom, Lighthouse. **Not yet done:** USPTO trademark search, CA business registry, .com + Instagram availability.

**Open questions only Sara can answer** (also a checklist in the doc): current active client count + where they live · her current private rate · any non-compete where she teaches now · budget/financing · 10 reformers vs 6–8 to start · final name. There's a comment in the doc on the $120 private rate waiting for her answer.

**Possible next steps if Ali asks:** check .com/Instagram/trademark for the chosen name; logo + storefront sign mockup in the marble/tan look; re-render the concept images; lease search in Costa Mesa.

### 🟢 29 SEP 11:30am PT — STATE AT END OF THE GOOGLE ADS SESSION (read this first)
**Wrap Google Ads are DONE and go live on their own Thu Oct 1. Nothing is owed by Ali before then.**
- Campaign "Wraps - Search - OC", ONE shared budget **$16/day ≈ $486/mo max** (Ali asked twice: it is NOT $16 per ad). 4 live ad groups: Car Wraps, PPF, Chrome Delete, Ceramic Coating. Window Tint paused (Ali doesn't care about tint). 2 old rental Smart campaigns in the account are NOT spending (account total = $16/day).
- Waste controls verified 29 Sep: Search Network only; phrase+exact only; 90 negatives; presence-only 20 cities; 8am–9pm; $8 max CPC; **auto-apply recommendations all OFF (0/7, 0/14)**.
- Conversions: calls from ads + GA4 `generate_lead` (Primary "Submit lead form"). GA4 542892966 linked to Ads.
- 🔴 **NO WARRANTY anywhere** (ads, site, posts) unless a customer asks — Ali's order, 28 Sep.
- ⏰ **Oct 4 (Sun) 9am PT: 3-day check** — Search terms → add negatives; spend/CPC/leads; confirm no warranty text. A reminder was scheduled into the OLD chat; **if Ali is in a new chat, do this check here when he asks (or remind him).** Keep Ali's Mac on + Chrome open for it.
- Then: search-terms check twice a week; don't touch bids for 2 weeks; judge at 30 days (~$486). Upgrade the conversion to `wrap_quote_submit` after the first real wrap quote fires (needs analytics.google.com allowed in the Chrome extension).
- Git: last pushed `c2e83f5`. Two sessions (iMac + MacBook) both push — **always `git pull origin main` before committing.**
- Still open, unrelated to ads: Ace Task 1 (real photos on 10 wrap city pages); blog tall-image bug on old posts (awaiting Ali's OK); FAQ facts (film brands, ceramic lifespan, what customers do during 3–5 days — warranty now EXCLUDED).


### ✅ 26 SEP 9:30pm PT — BATCH-2 REVIEW READ DONE. COUNT 94. WORKSTREAM CLOSED.
Read from Ali's own screenshot of the GBP panel ("5.0 ★ 94 Google reviews"), day ~16.5 after send.
92 on 10 Sep → 93 same day (the one batch-2 conversion) → 94 on 16 Sep (Eric, a WRAP job, not the
ask list) → **still 94 on 26 Sep. Batch 2 = 1-for-25 (4%)**, worse than batch 1's 2-for-21 (9.5%).
Both batches: 3-for-46 (~6.5%). Per the §10 item 3 table → **STOP. Do NOT build the 2022–24
cohorts. Do not re-check the count or send more email asks.** Review growth now comes from asking
every wrap customer in person for a review that says "wrap" (§10.8). The review-count task is closed; do not ask Ali for the count again.
✅ Eric reply (§10.8) — Ali confirmed 26 Sep he already posted it. Closed.

### ✅ 28 SEP night — GOOGLE ADS FIX-UP DONE BY CLAUDE (from Ali's MacBook). READ BEFORE TOUCHING ADS.
Ali saw "ad strength poor" on the Overview card and asked for it to be strong before money goes in. Done in the ads account (Chrome):
- **Account check:** the ONLY Google Ads account is "First Class Exotics" (CID 248-826-1812), owned by **ali.hojatkashani@gmail.com**; payer name shows "Ali Hojat" (that's the "personal name" Ali saw). ali@firstclassexotics.com and ah@alphaclosersclub.com have NO Ads accounts. Campaign stays here. Optional, not done: add ali@firstclassexotics.com as admin (Admin → Access and security).
- **Final URLs verified:** every ad lands on `/vinyl-wrap` (live). The `/car-wraps/costa-mesa`, `/ppf/costa-mesa` etc. shown in the ads are DISPLAY PATHS only — those URLs 404 on the site, but no click goes there. Never set them as final URLs.
- **Ceramic Coating ad group ENABLED** (Ali: "push ceramic coating, makes good money"). **Window Tint stays PAUSED** (Ali doesn't care about tint). Now 4 live groups: Car Wraps, PPF, Chrome Delete, Ceramic Coating — all sharing **$16/day** (Ali didn't pick $20; kept $16).
- **Sitelinks 5 → 9** (campaign level): added Chrome Delete From $399 (`/vinyl-wrap?service=chrome-delete#pricing`), PPF From $2,400 (`?service=ppf#pricing`), Ceramic Coating $699+ (`?service=ceramic-coating#pricing`), Costa Mesa Wrap Shop (`/vinyl-wrap-costa-mesa`). Query strings keep sitelink URLs unique. A duplicate "Before & After Photos" was added then removed (same as existing "Real Before & Afters").
- **Headlines rewritten for keywords** (Google's "include popular keywords" flag):
  - Car Wraps: + "Vinyl Car Wrap Orange County", "Car Wrapping in Costa Mesa", "Car Wrap Cost: See Prices", "How Much to Wrap a Car?", "Tesla Wrap in Costa Mesa", "Car Wrap Near Me - Costa Mesa" (replaced See Film Samples, Teslas to Lamborghinis, Serving All of OC, Protect Your Factory Paint, Chrome & Custom Liveries, See Real Before & Afters)
  - PPF: + "Clear Bra in Costa Mesa", "Clear Bra Near Me - OC" (replaced Serving All of OC, Real Prices Posted Online)
  - Chrome Delete: + "Blackout Trim in Costa Mesa", "Chrome Delete Near Me - OC", "Black Out Chrome Trim" (replaced Serving All of OC, Real Prices Posted Online, Get a Free Quote Today)
  - Ceramic: + "Car Ceramic Coating OC", "Ceramic Coating Near Me", "Ceramic Coating for Cars" (replaced Serving All of OC, Real Prices Posted Online, Paint Wrap or PPF)
- **Ad strength at save:** PPF, Chrome Delete, Ceramic = **Good**. Car Wraps = Average (saved before the new sitelinks; should rise). Ads list may show old ratings ~1 day while edited ads re-review. "5.0 Stars on Google" headline is true (site schema + GBP 5.0).
- **Images added (4):** satin black Tesla Model 3 in the shop + Escalade in the hex-light shop, each landscape + square, pulled via "Website or social" scan of /vinyl-wrap and the blog. Did NOT use Google's "recent assets" suggestions (rental-fleet renders, not wrap work).
- After all this, Recommendations page = "You don't have any recommendations for this campaign."
- ✅ Tracking push DONE — `a9d1581` is on origin/main (js/fce-analytics.js with `wrap_quote_submit` + `wrap_contact_click`).
- ✅ (29 SEP) Conversion hookup done a different way — see the 28 SEP block below: GA4 linked, `generate_lead` imported as Primary. Was: in GA4 mark `wrap_quote_submit` + `wrap_contact_click` as key events → link GA4 ↔ Google Ads → import `wrap_quote_submit` as a **Primary** conversion in Ads. Until then only calls from ads count.
- Chrome/Ads quirks seen: Ads pages sit on the loading logo until you click somewhere on the page; the Claude extension dropped once mid-session (Ali fixed by clicking its icon). In the RSA editor, find a headline input by its value and scroll it to center before clicking — fixed coordinates hit the wrong field once (caught and fixed).

### ✅ 28 SEP — GOOGLE ADS WRAP CAMPAIGN BUILT BY CLAUDE. STARTS OCT 1.
- Campaign **"Wraps - Search - OC"**. Search Network only. Starts **Oct 1, 2026** (Ali asked for Oct 1). **$16/day** ≈ $486/mo cap. Ali's plan: ~$500 test month, then keep the winners running 2–3 months.
- Bidding: Maximize clicks, **$8 max CPC**. Broad match OFF, AI Max OFF, auto-created assets OFF. Schedule every day 8am–9pm. Presence-only targeting on Ali's 20 cities (Newport, HB, CdM, Costa Mesa, Irvine, SA, Anaheim, FV, GG, Westminster, Buena Park, Lake Forest, MV, Ladera, Laguna Niguel, Aliso Viejo, RSM, Coto, Dana Point, SJC).
- Ad groups (all land on /vinyl-wrap; phrase + exact keywords only, 1 RSA each with 15 headlines / 4 descriptions):
  - ENABLED: **Car Wraps** (20 kw ×2), **PPF**, **Chrome Delete**
  - PAUSED to protect the $500 test: **Window Tint**, **Ceramic Coating** (built, one click to turn on)
- 90 campaign negatives (rent/rental, DIY, jobs, decals, boat, LA/SD/Riverside, xpel/suntek, etc.). Deliberately NOT negative: "free", "class" (would block "first class exotics").
- Assets at campaign level: call (949) 294-5958; 5 sitelinks (Wrap Prices #pricing, Real Before & Afters #finishes, 2 wrap blog posts, Get a Free Quote #quote); 8 callouts; snippets Service catalog + Styles.
- ⚠️ Google's AI helper keeps pre-filling FALSE text ("Free Delivery In Orange County", "Onsite services available", "certified", Avery/KPMF). All removed. Check every new ad before saving.
- Google "Confirm it's you" pops on save; Ali must click Confirm himself. Skip stops working after Oct 12, 2026.
- 🔴 WARRANTY: 28 SEP Ali said jobs can carry up to 5 yrs on a certain material, then 5 min later said **DO NOT mention warranty anywhere unless the customer asks.** Removed from all ads + callout deleted. Keep it out of ads, site copy and posts. **⟶ SUPERSEDED 19 OCT 1:25pm:** Ali OK'd "warranty available on select films — ask which" (now in /vinyl-wrap FAQ). Still no lengths/years anywhere.
- The $500 new-advertiser credit is NOT available (account redeemed one Feb 2022).
- ✅ 29 SEP: tracking change is LIVE (a9d1581; verified the live js has `wrap_quote_submit` + `wrap_contact_click`). GA4 property **542892966** now LINKED to Google Ads (done from Ads → Conversions → setup). Imported GA4 **`generate_lead`** as a Primary "Submit lead form" conversion — account-default goal, so the wrap campaign counts it. Calls from ads already count (Phone call lead goal).
  - Why generate_lead, not wrap_quote_submit: Ads only lists GA4 events seen in the last 28 days, and wrap_quote_submit has never fired (zero real wrap leads). generate_lead also fires for rental booking + gift forms, but the ads only land on /vinyl-wrap, so ad-attributed ones are wrap quotes in practice.
  - 🔜 Upgrade later: once a real wrap quote fires `wrap_quote_submit`, mark it a GA4 key event and swap the import. ⚠️ analytics.google.com is NOT allowed in Ali's Claude-in-Chrome extension (site permissions) — Ali must allow it or do the key-event click himself.
- Weekly routine: check Search terms twice a week and add negatives; match leads against Pushover alerts; don't touch bids for 2 weeks; judge at 30 days / ~$486. Callback speed decides whether this pays.

### ✅ 26 SEP night — ACE TASK 3 DONE BY CLAUDE: the 2 wrap blog posts
- `/blog/car-wrap-cost-orange-county` — prices VERBATIM from the hub (script-checked: only $399/$599/$699/$2,400/$3,500/$4,500/$4,600 appear). Real jobs: Tesla red→satin black, Nardo Escalade, chrome Huracan.
- `/blog/matte-vs-satin-vs-gloss-car-wrap` — finish guide, coastal care angle, uses Escalade/Tesla/Huracan/McLaren real photos. No new photos processed; reuses `images/wraps/` (hub set — fine for blog, the §10 item 2 ban is about the CITY pages).
- Linked from the hub (line under the FAQ), 2 cards at top of `/blog`, sitemap +2 (lastmod 2026-09-26; `/blog` and `/vinyl-wrap` lastmod bumped). Article + BreadcrumbList JSON-LD parse; no `.html` links; GA script present.
- ⚠️ Deliberately NOT stated (Ali never answered §10 item 5): warranty length, ceramic lifespan, film brands beyond 3M. Add when he answers.
- Build script: `Claude outputs/wrap-posts-build.py` (untracked).
- 🔴 **FOUND, NOT FIXED — existing blog posts are broken on phones.** `.article-img` has `aspect-ratio:16/9` but the `<img>` carries `height="1011"` etc., which wins — on a 390px phone every article photo renders as a 342×1011 vertical strip (verified in Chromium on `porsche-911-carrera-4-gts-satin-grey`). The 2 new posts avoid it with inline `style="height:auto;aspect-ratio:auto"`. Fix for the rest = add `height:auto` to the `.article-img` CSS rule in each post AND in the `blog-publisher.html` template. Awaiting Ali's OK.

**Nothing is broken and nothing is urgent.**
✅ ~~The one live item: the batch-2 review read was due 27 Sep.~~ **DONE 26 Sep (count 94) — ignore this paragraph.** Ask Ali for the live Google
count and score it with the §10 item 3 table. Baseline: 92 on 10 Sep when batch 2 (25 asks)
went out; batch 1 did 2-for-21 over 17 days. ⚠️ **The count was 94 on 16 Sep, but one of
those two is Eric's WRAP review (§10.8) — he came from a wrap job, not the ask list, so he
does not count toward batch 2.** An agent cannot read the count; only Ali can.
🟢 **Wrap SEO is now waiting on time, not work.** §10.7 settled that it is a ranking problem
(position 12.8), the GBP work landed 10 Sep, and the honest read is mid-to-late Oct. **Do not
re-audit, re-request-index, or rebuild anything on the wrap pages.** Everything below is optional forward motion;
do not invent work outside it (§10 closing line still governs).

| # | Move | Whose | Notes |
|---|---|---|---|
| 1 | ~~Ask Ali for the GSC *Performance* screenshot~~ ✅ **DONE 15 Sep — see §10.7.** | — | **Do not ask again.** Read directly from Ali's Chrome, not screenshotted: 5 clicks / 1.76K impressions / 0.3% CTR / **position 12.8**. ⚠️ **Property is URL-prefix `https://www.firstclassexotics.com/`, NOT `sc-domain:`.** Next read: early Dec. |
| 2 | **Ace Task 1: real photos onto the 10 wrap city pages** | Ace | Still the last real gap — all 10 are still 100% stock. Brief: `ACE-PROMPT-WRAP-SEO.md`. ⚠️ Do not pull from the new CT5-V/Escalade set (§10.2) for this — those are used on the hub already; city pages need their own shots or Ali's next batch. |
| 3 | **Get more wrap photos, especially BEFORE shots** | Ali | ✅ First batch in 11 Sep (§10.2) — CT5-V Blackwing + Escalade. ✅ **Red Tesla + gloss black Escalade before-shots came in 15 Sep (§10.6) — both live on the hub.** Still owed: a tint job and a ceramic/water-beading shot. Drop in `images/wraps/_raw/` (gitignored). Process per §2 → `images/wraps/<slug>/`. |
| 4 | ✅ **DONE 26 Sep by Claude — see START HERE.** ~~Ace Task 3: the 2 wrap blog posts~~ | — | Cost post reuses the §WHAT-HAPPENED-8 prices **verbatim**. ⚠️ Link both prominently from the hub — 8 of 9 existing blog posts have never been crawled (§10.1), and burying these repeats that. |
| 5 | **Four content facts for the FAQ** | Ali | Film brands stocked besides 3M · wrap warranty length · realistic ceramic lifespan · what the customer does during the 3–5 days. Asked 10 Sep, not answered. |
| 6 | **Review count** | — | 🔴 **Do not check before 24 Sep; 27 Sep is the like-for-like read.** Scoring table in §10 item 3. Informal 93 sighting on 10 Sep is NOT the read. |
| 7 | GBP photo upload + ~weekly post | Ali | Posts are live; the photo *gallery* is still empty of wrap work. |

**If Ali asks "what moves the needle?"** — the honest answer is the photo habit (§10 closing),
not more site work: every job = 3 photos (before / in-progress / after) + 1 GBP post.

### 10.2 — ✅ 11 SEP: first new wrap photos in, hub gets a "Real Transformation" section
Commit `6e1bf29`, tree clean, not yet pushed (Ali pushes, per §8 workflow — command given to him).
Ali AirDropped 5 photos → Downloads → moved to `images/wraps/_raw/` → identified by sight
(all 5 previewed and matched against his description before filing) → processed per §2
(q82 jpg+webp, no upscale — none needed, all under 1448px already) → committed.

**New jobs, two new slugs:**
- `images/wraps/satin-black-cadillac-ct5v-blackwing/` — 4 photos. **A genuine matching-angle
  before/after pair** (-02 before, -03 after, same camera angle) plus a hero after shot (-01)
  and an in-progress rear shot (-04). ⚠️ **-01's source photo had a fully readable plate
  (`9WDP248`) — blurred before processing.** Check any future CT5-V photo for the same before
  it goes anywhere public; this is the first job where a plate was actually in frame.
- `images/wraps/satin-black-cadillac-escalade/` — 1 photo, in-progress only (silver → satin
  black). **A different vehicle from `nardo-gray-cadillac-escalade`** — do not conflate the
  two Escalade jobs. No before or after shot yet for this one.

**vinyl-wrap.html:** new section between the finishes grid and services, `.transform-section` —
CT5-V before/after pair side by side, then a "The Process" panel using the Escalade in-progress
shot with 3–5 day install copy. New CSS is scoped (`.transform-*`), reuses existing tokens and
`.reveal` classes, responsive rules added at both breakpoints. **The original 4-card finishes
grid was left untouched** — this is an addition, not a replacement, so all three real jobs
(Tesla, Nardo Gray Escalade, CT5-V) are now visible on the hub, just in two different sections.
Verified: balanced `<section>` tags (10/10), all 10 new image files exist at their referenced
paths, `git diff --stat` shows only the intended insertions.

⚠️ **Git identity note for future sessions:** the device VM's `~/.gitconfig` does not persist —
`git commit` will fail with "Author identity unknown" until `user.name`/`user.email` are set
for the session. Every commit in this repo's history is authored `Ali Hojat
<ali@firstclassexotics.com>` — match that, don't introduce a different author identity.

---

## 0. FIRST THING, EVERY SESSION
**Connect the folder.** Each Cowork session starts in a fresh cloud container with no access
to Ali's Mac. Nothing works until this is done.

**This is what Ali pastes to start a session — it works, do not ask him for more:**
```
Read HANDOFF.md — it's the full context for my business.
First: request folder access to
/Users/firstclassexotics/Desktop/First Class Exotics
(you won't have it in a new session), then read HANDOFF.md
from there.
Start with item 1 in section 10.
```
Call `device_request_folder_access` with that exact path, then read `HANDOFF.md`.
**Do not ask him to paste the file** — it is 54KB and the mount makes it unnecessary.

⚠️ **Folder grants last one session only.** Request again every time. Other folders, only
when the task needs them — ask once, for the minimal set:
- `/Users/firstclassexotics/Desktop/FC videos` — all video work and the Higgsfield prompts (§13)
- `/Users/firstclassexotics/Downloads` — his iPhone exports
Repo lives at `/Users/firstclassexotics/Desktop/First Class Exotics`.

⚠️ **Run git read commands with `--no-optional-locks`** (e.g. `git --no-optional-locks status`).
Without it the sandbox leaves a `.git/index.lock` it cannot delete, and Ali's next push fails.
Keep `rm -f .git/index.lock` in every push command as a belt-and-braces measure.

⚠️ **Anything you write to `/tmp` on the device VM is wiped between sessions and even across a
few idle hours.** A verification sweep that "passes" silently because the script vanished is
worse than no sweep — always confirm the script actually ran.

---

## 1. Current state

**HEAD `72a0e34` — committed AND pushed.** Verified 19 Aug: `origin/main == HEAD`, working tree
clean, Netlify deploy `6a8652a1…` state **ready/current**.

### Seven commits landed 19 Aug
```
72a0e34  Schema: address/geo/image/hours/priceRange/sameAs on 15 business blocks (26 files)
84ce5df  Handoff: mark fleet colour labels closed
6ad07d9  Fleet cards: real colour instead of "Available Colors" (5 cards)
94c28b8  Handoff 19 Aug
94e27f9  Sitemap: lastmod from real git dates (49 entries)
2c53dfe  JSON-LD: 37 url/item fields off .html (31 pages)
4230d60  Five audit defects
```

| Check | Result |
|---|---|
| Fleet | **48 cars** — 48 cards, 48 distinct `data-car`, all matched to dropdown, 0 dupes |
| Google reviews | **90** — schema and visible text agree, verified live |
| Sitemap | **49 entries** (was 51; `/privacy` + `/terms` removed, they are `noindex`) |
| `.webp` files | 371 |
| Images: missing file / no `.webp` / no `<picture>` / no alt | **0 / 0 / 0 / 0** (347 imgs + 300 gallery refs) |
| Internal links: `.html` / broken / hitting a 301 | **0 / 0 / 0** |
| Multi-hop redirect chains | **0** |
| `.html` inside JSON-LD | **0** (was 37) |
| Top-level business blocks missing `address` | **0** (was 15) |
| JSON-LD parse errors | 0 |
| Titles >60 / descs >160 / duplicates | 0 / 0 / 0 across 52 pages |
| Canonical wrong / `og:url` mismatch | 0 / 0 |
| Orphan pages | 0 |
| Fleet cards saying "Available Colors" | **0** (was 5) |

---

## 2. ⚠️ CONVENTIONS — read before editing anything

### Every image needs a `.webp` sibling and a `<picture>` wrapper
```html
<picture><source srcset="path/name-01.webp" type="image/webp"><img width="800" height="533" loading="lazy" src="path/name-01.jpg" alt="..." data-gallery="..." onerror="this.style.background='#1C1C1C'"></picture>
```
WebP at **quality 82, identical pixel dimensions**. Never upscale. **The rule covers
`data-gallery` too, not just `src`** — grepping `src=` alone misses ~300 gallery refs.

### Internal links must point at the SERVED URL, never `.html`
`href="/gift"` not `href="gift.html"`. Applies to hrefs, canonical, `og:url`, sitemap —
**and JSON-LD `url` / `item` / `@id` / `mainEntityOfPage`** (that surface was missed until
19 Aug; see §3).
Never rewrite these five: `404.html`, `blog-publisher.html`, `agreement.html`,
`google49d716d460298fda.html`, `google8cf0ce3903a867e7.html`.

### Fleet card ↔ dropdown must match exactly
A card's `data-car`, the `<option>` value and its visible label must be the identical string
(entities decode fine — `&mdash;` and `—` compare equal in the DOM). The JS at index.html
~2311 does `o.value === car`; a mismatch means Reserve Now silently selects nothing or the
wrong car. The car `<select>` lives in **`index.html` only**.
⚠️ **A parser that only reads `<option value="...">` will undercount** — most options carry no
`value` attribute and inherit their text. Two false alarms came from this.

### Review count changes in two places, together
`"reviewCount"` in the JSON-LD (index.html ~line 78) and the visible `"N Google reviews"` text
(~line 1937). **Never one without the other.**

### Only mark up schema for content a visitor can actually see
Business identity (address, geo, phone, hours, socials) is fine everywhere — it describes the
same business. **`aggregateRating` and `review` are NOT** — they belong only on the homepage,
which actually displays them. Adding ratings to pages that don't show them risks a manual
action. This is why the 15 blocks enriched on 19 Aug deliberately got no `aggregateRating`.

---

## 3. What was fixed 19 Aug

A full audit ran first — 52 pages, 647 image refs, 80 redirect rules, every JSON-LD block
parsed. Report saved as `SITE-AUDIT-2026-08-19.md`. **Eleven items found; nine closed.**

### The five broken things (`4230d60`)
1. **`blog/mclaren-w1.html` had a dead `og:image`** (`fleet_mclaren_720s.jpg`, no such file).
   Repointed to `images/fleet/mclaren-750s-spider-orange/…-01.jpg` (1595×986 — the only
   landscape McLaren; the others are portrait and crop badly in link previews).
2. **Both McLaren 750S cards shared `data-car="McLaren 750S Spider"`**, so the orange car's
   Reserve Now sent a lead naming the wrong car and the `2026 … — Orange` option was
   unreachable. Ali confirmed **two 750S Spiders: white, and the new 2026 orange.**
   White card + option → `McLaren 750S Spider — White`; orange card → `2026 McLaren 750S
   Spider — Orange`.
3. **`/privacy` and `/terms` were in `sitemap.xml` despite `noindex,follow`** — GSC reports
   this as *Submitted URL marked 'noindex'*. Removed; 51 → 49. This is also why `/terms` sat
   in "Discovered – not indexed": a real defect, not the harmless signal the 17 Aug handoff
   assumed.
4. **The Ferrari 458 Italia card carried `data-car="Custom Request"`**, dumping customers into
   the custom-request option instead of selecting the 458. Now `Ferrari 458 Italia`.
   (The audit draft wrongly called this a *missing card* — the card exists at ~line 1600.)
5. **`/irvineluxurycarrental` double-hopped** via `/exotic-car-rental-irvine.html`. Now points
   straight at the extensionless URL, matching every other legacy Wix rule.

⚠️ **#2 and #4 were live conversion bugs** — every Reserve Now click on the orange 750S or the
458 sent Ali a lead naming the wrong car, and logged the wrong `vehicle` in GA4.

### JSON-LD `.html` cleanup (`2c53dfe`)
**37 fields across 31 pages.** ⚠️ **Ali believed this was already done, and it was not.**
Commit `ce982ab` ("Point all 1029 internal links at served URLs") rewrote **only `<a href>`
tags** — it touched **0** `application/ld+json` lines, and the `.html`-in-schema count was 37
both at `ce982ab` and at HEAD before this fix. Two different surfaces, same-sounding job.
Affected every `rent-*`, every `vinyl-wrap-*`, 4 location pages and every blog post
(`BreadcrumbList.item`, `Article`/`Service.url`, `mainEntityOfPage`).

2 knowingly left alone: `blog/lamborghini-temerario-the-huracan-era-is-ending.html` self-refs.
That page 301s before it is ever served, so Google never reads its schema.

### Sitemap `lastmod` (`94e27f9`)
48 of 51 entries said `2026-07-24` although the WebP work and the link rewrite had touched them
since. Now set from each file's real last-commit date: 17 → `2026-08-13`, 1 → `2026-08-14`,
31 → `2026-08-19`.

### Fleet colour labels (`6ad07d9`)
Five cards said "Available Colors" instead of a colour. Ali gave plain colours — **his explicit
call, do not "upgrade" them**:
SF90 Stradale → **RED** · 296 GTB → **WHITE** · 750S Spider → **WHITE** ·
911 Carrera 4S → **RED** · Corvette Z06 → **BLACK**.
The other 42 cards use specific paints (Bianco Icarus White, Grigio Titans Silver, Giallo
Belenus Yellow…). Ali was asked whether to flatten those too and declined — **leave them.**

### LocalBusiness / AutoRental schema (`72a0e34`) — 26 files
15 skeletal blocks (7 `exotic-car-rental-*`, 8 `rent-*-orange-county`) had only
name/url/telephone/areaServed/description. Each now also carries `address`, `geo`, `image`
(that page's own og:image), `email`, `openingHours`, `priceRange`, `sameAs`.
Plus: `addressCountry` added to the 10 vinyl-wrap `provider` addresses; `url` added to 8
nested `Offer.seller` objects; `priceCurrency`/`availability` added to 2 Offers.

Verified by semantic diff: **every change is an addition** — zero removals, zero value changes,
no non-schema HTML touched. The commit shows 34 insertions / 254 deletions purely because the
10 vinyl-wrap `Service` blocks were pretty-printed across ~25 lines each and got re-serialised
onto one line, matching every other block in the repo.

⚠️ Two findings the first audit got wrong, corrected here:
- The **10 vinyl-wrap city pages already had an address**, nested inside `provider`. The audit
  only inspected top-level blocks.
- The `Offer.seller` objects on the `Car` blocks are **references, not listings** — they do not
  need a full address, and one was not added.

---

## 4. Search Console — read 19 Aug (data stamped 8/16/26)

**60 indexed / 56 not indexed.** Trajectory: 49 (13 Aug) → 59 (18 Aug) → **60**.
⚠️ This data **predates** the 18 Aug indexing requests and **everything shipped 19 Aug**.
Do not re-read before early September and expect movement.

**The 56 breaks down — most of it is correct behaviour, not a backlog:**

| Reason | Pages | Verdict |
|---|---|---|
| Page with redirect | 16 | ✅ correct — legacy Wix + `.html` forms 301ing |
| Alternate page with proper canonical | 5 | ✅ correct (was 9 on 13 Aug) |
| Excluded by 'noindex' | 2 | ✅ correct — `/privacy`, `/terms` |
| Discovered – currently not indexed | **13** | the real target (was 21 on 13 Aug) |
| Crawled – currently not indexed | 13 | mostly dead Wix ghost URLs, stale |
| Duplicate, Google chose different canonical | 2 | worth a look, small |
| **Not found (404)** | **5** | ⚠️ **UNRESOLVED — see below** |
| Redirect error | 0 | — |

### ✅ RESOLVED 21 Aug — the 5 "Not found (404)" URLs
Ali supplied them. **Only 2 of the 5 were real; 3 were stale GSC entries.** Each was tested
against production rather than trusted from the report — do the same next time.

| URL | Last crawled | Rule existed | Live result | Action |
|---|---|---|---|---|
| `/book-online` | 9 Jul | ✅ line 416 | **works**, 301→`/#booking` | none — GSC stale |
| `/shop` | 12 Jul | ✅ line 476 | **works**, 301→`/` | none — GSC stale |
| `/copy-of-bmw-m3-competition-g80` | 21 Jul | ✅ line 482 | **works**, 301→`/#fleet` | none — GSC stale |
| `/exoticcarrentalcostamesa` | 13 Aug | ❌ | real 404 | ✅ **301 added** → `/exotic-car-rental-costa-mesa` |
| `/exoticlinx` | 8 Aug | ❌ | real 404 | ✅ **deliberately left 404ing** |

⚠️ **Three of the five were already fixed weeks ago** — their "last crawled" dates all predate
the commits that added their rules. GSC keeps reporting a 404 until Google recrawls. **A URL in
this report is not evidence it is currently broken. Curl it before writing a rule.**

**`/exoticlinx` must stay a 404 — do not "fix" it.** Ali: it was a one-off collab with his
jeweler (Goldlinx) and is over. A dead page *should* 404; Google drops it naturally. Redirecting
an unrelated page to the homepage is worse than a 404 — Google commonly treats an irrelevant
redirect as a soft 404 anyway.

**Safety note for future `netlify.toml` work:** all rules are **exact paths — zero splats or
placeholders**. A new rule for a path that appears nowhere else therefore cannot shadow an
existing route. Verify with `grep -n 'from = ".*\*\|from = ".*:' netlify.toml` (must return
nothing) before adding anything, and re-check after.

**Request Indexing is DONE — queue empty since 18 Aug. Do not submit anything else.**
Never submit `/terms` or `/privacy`; both are `noindex` by design.
**63 of 980 clicks go to a different company** — a "First Class Exotics" in Daytona Beach FL.
Unwinnable; exclude it when measuring.

---

## 5. Still open from the audit (1 of 11)

| # | Item | Detail |
|---|---|---|
| ~~9~~ | ~~Article `image` / `publisher.logo`~~ | ✅ **CLOSED 20 Aug.** 21 `publisher.logo` blocks (not 22 — 6 of the 27 hits were Google/Yelp review publishers on `index.html` and correctly left alone). 14 Article `image` fields added, each also written to that page's `og:image` + `twitter:image`. ⚠️ The handoff's claim that "the images already exist on the pages" was **wrong** — the 14 posts' only in-page hero is an Unsplash/Pexels stock photo, and their `og:image` was a legacy **800×600** root file, under Google's 1200px bar. Ali approved 14 owned 1600px fleet photos from a contact sheet. |
| ~~10~~ | ~~`twitter:card` on 50 pages~~ | ✅ **CLOSED 20 Aug.** `summary_large_image` + title/description/image added to exactly 50 pages, mirroring each page's own `og:` values and matching its quote/self-closing style. **52 of 52 real pages** now have it. Deliberately skipped: `404.html`, `blog-publisher.html` (noindex admin), and the two `google*.html` verification files. |
| 11 | **~115 external stock photos across 24 pages** | **60 Unsplash + 55 Pexels.** Includes all four homepage hero slides (index.html:297-300), the four occasion cards, the vinyl-wrap hero, and a photo captioned "Premium vinyl wrap installation luxury car OC". Four problems: authenticity (48 owned cars, 268 real photos); LCP is a cross-origin request; bypasses all the WebP work; third-party dependency. **Needs Ali's decision, not an agent's — do not start unilaterally.** ⚠️ The first audit pass only grepped Unsplash and missed Pexels — grep both. |

### Other open items (not from the audit)

- ~~**Address string mismatch**~~ ✅ **CLOSED 21 Aug — confirmed against GBP.**
  **The canonical address is `2060 Placentia Ave Ste A4, Costa Mesa, CA 92627` — NO comma
  between "Ave" and "Ste", and "Ste" not "Suite".** Ali screenshotted the Google Business
  Profile; that is what Google has. All 40 occurrences across 30 files now match exactly,
  including all 28 JSON-LD `streetAddress` fields. Zero outliers.
  ⚠️ **How this was nearly gotten wrong — read before touching the address again.** The site
  had three forms: 34× `Ave, Ste A4`, 3× `Ave, Suite A4` (privacy/terms), and 1× `Ave Ste A4`
  (index.html JSON-LD). Majority-rules reasoning said "fix the 1 outlier to match the 30" —
  **and that was backwards.** The lone outlier was the only correct one. It was flipped the
  wrong way in `bd9c9eb` and corrected immediately after Ali produced the GBP screenshot.
  **NAP is decided by what Google Business Profile shows, never by what most files say.**
- ~~**Three fleet numbers**~~ ✅ **CLOSED 21 Aug.** Ali's call: all three say **48**, matching
  the 48 real cards. `index.html` stat box `46+`→`48+`, fleet subtitle `45+`→`48+`, and
  `blog/porsche-911-carrera-4-gts-satin-grey.html` `46+`→`48+`. Verified: no `4[567]+` fleet
  claim remains anywhere in the repo.
- **Minor**: `FC_LOGO.png` (256×256) has no `width`/`height` on 55 pages — free CLS win.
  78 images lack dimensions, 95 lack `loading`. Booking form is `data-netlify="true"` with no
  honeypot.

**The 6 orphan fleet directories are confirmed safe to delete** (~18.7 MB): duplicate image sets
under an alternate slug. Live cards use `miami-blue-2019-mclaren-570s/`,
`silver-2024-mclaren-artura-coupe/`, `black-2025-mclaren-artura-spider/` etc., while
`mclaren-570s-miami-blue/`, `mclaren-artura-coupe-silver/`, `mclaren-artura-spider-black/`,
`mercedes-amg-g63-silver/`, `mercedes-brabus-800-gwagon-black/`,
`mercedes-maybach-gls-600-white/` are unreferenced. Not the only copies.

---

## 6. 🟢 REVIEWS — still the main business workstream

**90 reviews, 5.0, #2 in the local map pack.**

⚠️ **CORRECTED 21 Aug — the old competitor line named the wrong business.** It read "Mango
Exotics is #1 with 187." **Mango Exotics does exist — Ali says they are not a competitor that
matters and should not be tracked.** The actual #1 is **Monza** Exotics. Verified in an
incognito search for *lamborghini rental in orange county*, 21 Aug:

| # | Business | Rating | Reviews | Location |
|---|---|---|---|---|
| 1 | **Monza Exotics** | 5.0 | **409** | Huntington Beach |
| 2 | **First Class Exotics** | 5.0 | **90** | Costa Mesa |
| 3 | **Jungle Exotic Rentals** | 5.0 | **648** | Newport Beach |

🟢 **Read this the right way: FCE ranks #2 while sitting BELOW a competitor with 648 reviews.**
Review count is one input among proximity, relevance and engagement — it is not the ranking.
The profile is performing well above its review count, and "catch up on reviews" is the wrong
frame. Reviews compound and are worth doing; they are not the reason for the current position.

### 🔴 THE REAL COMPETITIVE GAP IS PAID ADS, NOT REVIEWS
Same incognito search, expanded local finder. **All three competitors run Google Ads. FCE does
not.** The page reads:

```
SPONSORED  Monza Exotics          410
SPONSORED  Peacock Rentals        170   (4.5 stars — worse rating than FCE)
SPONSORED  Jungle Exotic Rentals  648
─────────────────────────────────────
ORGANIC    Monza Exotics          409
ORGANIC    First Class Exotics     90   ← FCE
ORGANIC    Jungle Exotic Rentals  648
```

Monza and Jungle each appear **twice** — paid and organic. Peacock buys placement above FCE
with a **4.5** rating. FCE is #2 organically but sits **fifth on the page**. The visible
dominance is bought slots, not review count.

💰 **Ali has an unused $500 Google Ads credit** (spend $500, get $500) showing on the GBP
dashboard as of 21 Aug.
⚠️ **This is a spend decision, not an SEO task — Ali's call, and he has not made it.** Do not
start a campaign. Exotic rental is an expensive keyword vertical and these are high-intent
terms three funded competitors already bid on; $500 buys a test, not a campaign. Whether the
math works depends on his close rate per lead and revenue per rental — numbers only he has.

⚠️ **Do not accuse competitors of buying reviews without evidence.** 409 and 648 are ordinary
for a higher-volume shop with a systematic ask over 4–5 years. FCE has ~470 contracts since
2022 and asked essentially nobody until 21 Aug — that alone explains the gap. Real fake-review
signals are burst timing, single-review reviewer accounts, generic text, and out-of-area
profiles; a raw count proves nothing.
Trajectory: 81 (11 Aug) → 84 (13) → 88 (14) → 89 (17) → **90 (18)**.
Review link: `https://g.page/r/CQ_Rg94B1MthEBM/review` — verified working.

**Where the customer list came from:** every Adobe Sign contract generates a Gmail
notification. Query `from:adobesign.com subject:"is Signed and Filed"`. The subject holds the
customer name, `toRecipients` the email — drop `ali@firstclassexotics.com` and group by the
remaining address. **No Adobe login needed. No Adobe Sign connector exists.**

⚠️ **CORRECTED 21 Aug — the old scope was wrong.** The query returns **~470 threads going
back to Oct 2022**, not "~300, Nov 2024 → present". `resultCountEstimate` reports **201 and
that is a lie** — it is an estimate. Page with `nextPageToken` until it is absent. The old
109-person list was built from the short window and therefore missed roughly **250 additional
one-time renters** from 2022–2024.

**Deliverables:** `FCE-Review-Ask-List.xlsx` (5 tabs) and the Cowork artifact
**`fce-review-ask-list`**. ⚠️ **Both are now stale** — they predate the full-history pull and
know nothing about the 21 asks sent 21 Aug. The artifact also **cannot be read from a cloud
session** (no `list_artifacts` tool on this device bridge). Rebuild from Gmail instead; it
takes one paginated query and is authoritative.

### ✅ FIRST 21 ASKS SENT — 21 Aug 2026, 10:49am PT
Before this, **zero** review asks had ever gone out — the list had been built and corrected
three times and then stalled. Ali sent all 21 himself from Gmail drafts. Verified in
`in:sent`; **zero bounces**.

**Do not ask these 21 again** (most-recent one-time renters, Apr–Aug 2026):
Wilson T · Tarunjeet Bajwa · Rita & Dylan Patel · Keith Davis & Jewel King · Lara Davis ·
Jack Yen · Adrian Perez · Omari Grandberry · Hassan Bakhshi · Lucas Johanson · Hayden G ·
Joerge Ogihara · Hooman Honary · Jesse Torres · Jennifer Lin · Daniel G · Andres Mendez ·
Garrett Weston · Shelby Seal · Rebecca Putt · Cullen Brasfield

⚠️ **Email addresses are deliberately NOT stored in this file — see §11.** The authoritative
record of exactly who was asked is Gmail itself:
`in:sent subject:"Quick favor" newer_than:1y` — that query returns the address of every person
already contacted. Diff any new batch against it before sending.

**Wording Ali approved — reuse verbatim for batch 2.** Subject `Quick favor, <First>?`; body
is four short lines: thanks + the month they rented, "30 seconds, a Google review would go a
long way", family-run out of Costa Mesa, the `g.page` link, then "appreciate the business,
reach out whenever". Signed `Ali` / `First Class Exotics`.

### ✅ BATCH 2 BUILT BY HAND 25 AUG — 26 DRAFTS EXIST, UNSENT
The 24 Aug scheduled task (`trig_01EZohwfDeYA5ArH2RWqk9p8`) fired, reported success and created
**zero** drafts. Rebuilt interactively on 25 Aug instead. **26 drafts now sit in Gmail**,
verified with `list_drafts` query `subject:"Quick favor"` — 26 returned, one per name below.
Wording is byte-identical to the 21 Ali sent on 21 Aug (checked against the Lara Davis thread).

⚠️ **Ali has NOT sent these yet, and should not until he reports the live Google review
count.** It was 90 on 21 Aug. §6's gate stands: 0–1 new reviews from batch 1 means the channel
needs rethinking before spending more names.

**The pull that produced them:** `from:adobesign.com subject:"is Signed and Filed"`, paginated to
exhaustion — **489 threads, Oct 2022 → Aug 2026**. `resultCountEstimate` said 201 and then 39 on
the last page; both are lies, page until `nextPageToken` is absent.

**Cohort:** one-time renters only, working backwards from batch 1's window. Batch 1 covered
Apr–Aug 2026 signings; batch 2 covers **Sep 2025 – Mar 2026**. Repeat customers deliberately
excluded per §6 lesson 1.

**Batch 2 — 26 names (emails deliberately not stored here, see §11):**
Taranpreet Bhatti · Ekonkar Singh · Rahul Jaggi · Ming Feng · Marcervin Pineda ·
Nathanael Van der Walt · Dominic Williams · Nate Reyes · Christian Segura · Jeffrey Overall ·
Umar Mansuri · Billy Ha · Dane Carter · Colton Whitney · Brett Murray · Salman Siddiqui ·
Karen De Paz · Yuliyan Zhiryada · Joseph Lewallen · Yara Aljouni · Dhananjay Rawal ·
Sayed Hashemeyan · John Means III · Robert Smith · Chris Wells · Yinghao Cai

**Excluded from this window and why:**
- **Repeat customers** (Ali asks these in person): Miles Ortiz, Anthony Fletcher, Joel Haro,
  Jeremy York (3× in 2026), Chad Hoppe, Steven Arriaga, Chris Danielsen, Eden Nguyen,
  Husein Hadi, Nikko Viray, Mohammad Farooqi (5×), CJ Jacinto, Alvin Yono, Dennis Derieg,
  Juan Ortiz / Juan Aldana, Maliya Saephanh, Edmund Coutan.
- **Already reviewed:** Lincoln Kienholz, Ameen / Said Hofioni.
- **Dropped by Ali:** Miguel Zuniga.
- **Not customers:** Kevin Hernandez / Partners Direct, Patrick Thomas / Acrisure (insurance),
  Mark Andrew Nones (co-op partner).

✅ **ALL FOUR JUDGEMENT CALLS ANSWERED BY ALI 10 SEP. Batch 2 is 25 names, not 26.**
- **Siqi Cao** — *leave it, one booking.* Yinghao gets the ask, Siqi does not. No draft added.
- **"lol lol" / "SK"** — *skip both.* Not worth chasing. Stay out of batch 2.
- **John Means III** — *skip him.* Too likely to land wrong (`tiffanythuy…`, different name).
  **His draft was moved to Gmail Trash on 10 Sep** — recoverable with `untrash_message`
  (messageId `1a03b062afba32c5`) if Ali changes his mind. **Batch 2 is now 25 drafts.**
- **Rajesh (rvshah)** — *leave it, one ask per group.* Dhananjay gets the ask, Rajesh does
  not. Same logic as the Kienholz household. No draft added.

The original four, for reference:
1. **Rajesh (rvshah)** and **Dhananjay Rawal** signed two contracts two minutes apart, cross-CC'd
   — one group, two cars. Only Dhananjay was drafted, same logic as the Kienholz household.
2. **Siqi Cao** and **Yinghao Cai** signed 39 seconds apart on 5 Sep 2025 — almost certainly one
   booking. Only Yinghao was drafted.
3. **`aleeassadian@…`** signed as **"lol lol"** (15 Jan 2026) and **`moevamos@…`** as **"SK"**
   (11 Jan 2026). No usable first name, so no draft. Ali will know who these are.
4. **John Means III** signed from an address in a different name (`tiffanythuy…`). Drafted to
   "John" as the contract reads; worth a glance before sending.

### ✅ ANSWERED 29 AUG — THE COUNT WAS 91
Ali screenshotted the Google Business Profile on **Sat 29 Aug**: **91 reviews, 5.0 stars,
1,411 customer interactions.** It was 90 on 21 Aug.

⚠️ **Superseded — see the 7 Sep read below.**

**Read against §6's pre-set table: 91 lands in the "91–92 / marginal but real" row → send
batch 2, reassess after.** That gate was set before the data came in; it is being honoured
rather than re-argued.

⚠️ **But be honest about the size of the signal.** 21 asks sent 21 Aug produced **+1 review in
8 days — roughly 5% conversion, against the 10–25% the plan assumed.** And that +1 is not
even confidently attributable: FCE gets some organic review flow, and the one reply received
(Andres Mendez) was from an already-existing reviewer, not a new one.

**What this implies if 5% holds:** the remaining ~250 names would yield roughly 12 reviews, not
the 25–60 the optimistic case suggested. Worth having, but it is not a growth lever — and at
**91 reviews / 5.0 stars the marginal value of review #92 is far lower than #10 was.**

**Decision:**
- ✅ **Send the 26 batch-2 drafts.** They are already written and cost nothing further. A
  47-name sample measures the channel far better than 21 does.
- ⛔ **Do NOT build batches 3+ for the 2022–2024 cohorts until batch 2 reports.** That is ~250
  names and a fresh round of list-building on a channel converting at 5%.
- ⏳ **Give batch 2 at least 14 days, not 8.** Review asks lag — people agree, then do it a
  fortnight later. The 8-day read on batch 1 may undercount.
- 💬 **Reply to the new review.** The profile is showing a "You have a new 5-star review"
  prompt. Google favours profiles that respond, and it costs a minute.

⚠️ **Ali sends them himself from Gmail drafts.** Hard rule, §8: never send on his behalf.

⚠️ **An agent cannot get this number.** The Chrome extension has not responded since 19 Aug
(`tabs_context_mcp` times out), and WebFetch produced three false readings in one day on
21 Aug — do not report a count from it. **Only Ali can read the Google Business Profile.**

**How to read the answer when he gives it:**
| Count | What it means | Do |
|---|---|---|
| 93+ | ~3 of 21 converted; the 10–25% assumption holds | send batch 2, then work the 2022–24 cohorts |
| 91–92 | marginal but real | send batch 2, reassess after |
| still 90 | 0-for-21 in 5+ days | **do not send the same email to 250 colder names.** Rethink the channel first |

### ✅ ANSWERED 7 SEP — THE COUNT IS 92. BATCH 1 IS CLOSED AT 2-FOR-21.
Ali screenshotted the Google Business Profile on **Mon 7 Sep, 11:34am PT**: **92 reviews,
5.0 stars, 1,234 customer interactions.** 90 on 21 Aug → 91 on 29 Aug → **92 on 7 Sep**.
This is the **17-day read** §6 said to wait for, so batch 1 is now measured, not sampled.

**Result: +2 reviews from 21 asks over 17 days — ~9.5% conversion.** Roughly double the 5%
the 8-day read implied, still below the 10–25% the plan assumed. It lands in the pre-set
**"91–92 / marginal but real"** row and in §10 item 1's **92** row. Both say the same thing.

**Decision — honour the gate, do not re-argue it:**
- ✅ **Send the batch-2 drafts — now 25, not 26.** Verified in Gmail 7 Sep (`list_drafts`,
  `subject:"Quick favor"` → 26 returned, all names matched §6's list, all unsent, wording
  byte-identical to batch 1). John Means III was pulled 10 Sep on Ali's call, leaving **25**.
  Re-verified 10 Sep: **batch 2 had still not gone out** (`in:sent subject:"Quick favor"`
  returns only the 21 from 21 Aug). They cost nothing further and take the sample 21 → 46.
- ⛔ **Then STOP. Do not build batches 3+ for the 2022–24 cohorts.** ~250 names at ~9.5%
  is ~24 reviews for a fresh round of list-building — and at 92 reviews / 5.0 the marginal
  value of review #93 is far below what #10 was. Revisit only if batch 2 beats 15%.
- ✅ **Two new reviews — replied 7 Sep.** Ali handled them himself in the GBP app.

⚠️ **Ali sends the 26 drafts himself from Gmail. Never send for him (§8).**

### Batch 1 result so far — 3 days in
21 sent 21 Aug · **1 reply** (Andres Mendez: "I dropped a review for yall a while back") · 0
bounces · no other replies. That one reply was an **already-reviewed** customer, not a new
review. Ali has not reported a new Google count. **Do not draw conclusions yet** — but if the
count is still 90 by end of month, email asks to cold one-time renters are not converting and
the channel needs rethinking before spending the remaining ~250 names.

⚠️ **MEASURE BATCH 1 BEFORE SENDING BATCH 2.** 90 reviews at send time. If this batch returns
2–5, the ~10–25% assumption holds and the 2022–2024 cohorts are worth working. If it returns
0–1, rethink the channel before spending 250 more names on it. A review ask two years after
the rental converts far worse than one two months after.

### Hard-won lessons — do not repeat
1. **Do NOT sort by loyalty.** Repeat customers are the ones Ali already asked in person.
   The untapped pool is the **82 one-time renters**. Sorting repeat-first was wrong twice.
2. **Name matching against Google reviewers is unreliable.** ~20 reviewers use handles
   (Patriot FKS, El Compa, akaJnx, 0xBurnz, WE POPPIN TV, JT, Ara, K, UM…). A "thanks, already
   did" reply is normal, not an error.
3. **Ali's memory is the correction layer.** Show him names in batches; don't rebuild the file
   one name at a time.

### Manual corrections applied (do not undo)
- **Miguel Zuniga** (12 rentals) — DROPPED, Ali no longer deals with him
- **Lincoln Kienholz** — already reviewed; two emails, same person
- **Ameen / Said Hofioni** — same person, already reviewed
- **Faith Schmidt** — two emails, same person; reviewed 17 Aug
- **Excluded, not customers:** Kevin Hernandez / Partners Direct, George Wood / Falconstone,
  Patrick Thomas / Acrisure (all insurance), `al…@…com [redacted]` (Ali),
  `al…@…com [redacted]` (test), Mark Andrew Nones (co-op partner)
- **Possible dupes NOT merged — ask Ali:** Edmund Coutan (`kumquatlife` / `kumquatsolar`),
  Thomas & Tanya Farmakis Tolmasoff, Rita & Dylan Patel
- **Kacy Kienholz** (`ka…@…com [redacted]`) — on Lincoln Kienholz's contract, same
  household. **Deliberately skipped** on 21 Aug; Lincoln already reviewed and asking the same
  household twice reads badly.
- **Adrian Perez** — `ad…@…com [redacted]` (Jul 2026) vs `ad…@…com [redacted]`
  (May 2024). Possibly one person, which would make him a repeat. **Unconfirmed — ask Ali.**
  He was asked on 21 Aug as a one-time renter.
- **Carlos Ruelas** — three addresses (`carlosruelas1226@`, `carlosruelas1227@`,
  `ca…@…com [redacted]`). Almost certainly one person with many rentals. Not merged.
- **Miles Ortiz** (`mi…@…com [redacted]`) — flagged as "new" on 20 Aug, but the full
  history shows him as a **long-standing repeat** (2023→2026). Another artifact of the old
  short-window pull.

### ⚠️ BEFORE ANY TEXTING
The list has **emails only** — phone numbers live inside the signed PDFs.
**TCPA exposure is $500–$1,500 per unsolicited text.** The `fce-os` rental agreement has **no
SMS consent clause**. Email carries no equivalent problem (CAN-SPAM needs accurate headers and
an opt-out). Not legal advice — Ali should confirm with his attorney before an SMS push.
**Do NOT start the Google Workspace trial** — it repoints MX records and Ali's email runs
through Wix.

---

## 7. Mistakes made — do not repeat

### 7a. Judging a page by its filename instead of its served URL
The 8 root-level `blog-*.html` files are **live posts** served at `/blog/<slug>` via
**status-200 rewrites** in `netlify.toml`. `/blog/lamborghini-temerario-the-huracan-era-is-ending`
is a **retired duplicate** that 301s.
**Rule: follow the redirect chain to the end before calling any page dead.** 80 rules,
first-match-wins, including 200-rewrites that make root files serve at nested URLs.

### 7b. Trusting a parser over the live page (19 Aug, twice)
An audit script reported the booking dropdown had **5 cars vs 48 fleet cards** — a false alarm.
The regex only matched `<option value="...">`; most options carry no `value` attribute. A live
fetch showed all 48 present in 13 `<optgroup>`s.
Separately, a scan flagged 9 business blocks as address-less; they were nested `Offer.seller`
references that legitimately don't need one.
**Verify a shocking finding against production before reporting it.**

### 7c. Grepping for one stock-photo host and declaring a total
First pass found 60 Unsplash refs and reported that as the total. A later look found **55 more
from Pexels**. Enumerate hosts, don't assume one.

### 7d. Reporting a verification that never ran
The audit scripts lived in `/tmp` on the device VM and were wiped during a 3-hour gap. A
"regression sweep" printed nothing and nearly got reported as clean. **Check the script exists
and produced output before believing it.**

### 7e. Insurance wording — RESOLVED 14 Aug (`f99e085`, `cdd2477`)
Old text asserted a customer's coverage. Now makes no claim about the customer's policy and
states a real operational fact Ali confirmed: **FCE calls the customer's insurer at booking,
verifies the policy, and confirms the specific vehicle is covered — every rental, without
exception.**
⚠️ **"every rental, without exception" is a public promise.** If it ever becomes "usually",
soften it.

### 7f. Blog Publisher security — FIXED 14 Aug (`6bb5b0a`)
Password now lives only in Netlify env var **`BLOG_PUBLISHER_PASSWORD`** (Production, secret,
Functions scope). Server **fails closed** with 500 if unset — no fallback, and none should ever
be added. Compare is `crypto.timingSafeEqual`. Page carries `noindex`.
⚠️ **If the publisher returns 500 "BLOG_PUBLISHER_PASSWORD not configured", re-add the env var
in Netlify — do NOT reintroduce a hardcoded default.** The old password is in git history
forever and must never be reused.

### 7g. `/privacy` + `/terms`
JSON-LD deliberately **not** added — both are `noindex`, so structured data can never be used.
Open Graph + Twitter tags **were** added, since those drive link previews regardless.

---

## 8. Environment

- Repo `github.com/ahojat45/firstclassexotics`, branch `main`
- Local path `/Users/firstclassexotics/Desktop/First Class Exotics` — **mount it first**
- Netlify site_id `fbd7706b-a7f3-471d-a38e-9583a11dbcca`, auto-deploys on push to `main`.
  The Netlify MCP `get-project` call returns `currentDeploy.state` — use it to confirm a push
  actually deployed. This worked reliably all day.
- **80 redirect rules** in `netlify.toml`, first-match-wins, **no `/*` catch-all**
- GA4 property `542892966`, measurement ID `G-E655N33GPP`. `generate_lead` and `contact_click`
  are Key Events and receiving data
- Connectors live: Google Drive, Gmail, Calendar, Chrome, Netlify

### ⛔ WebFetch REACHES the site but CANNOT BE TRUSTED TO VERIFY IT
It resolves `firstclassexotics.com`, but on 21 Aug it gave **three separate false readings**
and nearly caused three wrong conclusions. **Never confirm a deploy with WebFetch alone.**

| What happened | Truth |
|---|---|
| Reported `/exoticcarrentalcostamesa` as **404** right after the redirect deployed | Rule was working; it replayed a **cached** pre-deploy response (~15 min TTL) |
| Reported `HANDOFF.md?cb=1` as **still serving the document** | The **query string** stopped the redirect matching. The bare URL correctly 404s |
| Reported the **old business hours** across **four** different cache-busting URLs for ~15 min after the deploy went `ready` | Ali's browser showed the new hours immediately. Netlify confirmed a fresh deploy the whole time |

Also: it converts to markdown, so **`<script>` contents are invisible** — JSON-LD cannot be
checked this way — and its summarizer miscounts (reported 50 sitemap entries for a 49-entry file).
And since `robots.txt` gained `Disallow: /*.md$`, WebFetch now refuses those URLs entirely
(`ROBOTS_DISALLOWED`).

**How to actually verify a deploy:**
1. `git rev-parse HEAD` == `origin/main`, and `git show HEAD:<file> | grep …` to prove the
   committed file contains the change.
2. Netlify `get-project` → `currentDeploy.state` is `ready` **and** the deploy **id changed**.
   (This API returned Cloudflare 502s repeatedly on 21 Aug — just retry after ~60s.)
3. **Ask Ali to hard-refresh (⌘⇧R) and screenshot.** He is the ground truth. Do this rather
   than reporting a failure WebFetch invented.

⚠️ **The Chrome extension did not respond at all on 19 Aug** — `tabs_context_mcp` timed out
repeatedly across the whole session. Two browsers are connected ("Browser 1" / "Browser 2") and
`select_browser` succeeds, but every subsequent call times out. **Ali should check the
extension's side panel for a pending permission prompt.** Until then, GSC data must be
screenshotted by Ali rather than read directly.

### Hard rules
- **Never touch Wix DNS.** Wix is live only for email MX records.
- **Never send email or texts on Ali's behalf. Drafts only, always.**
- Netlify primary domain stays `www.firstclassexotics.com`; apex 301s to `www`.
- Never redirect or block `google49d716d460298fda.html`, `google8cf0ce3903a867e7.html`,
  `404.html`, `blog-publisher.html`, `fce-os/`, `agreement.html`.
- Only mark up schema for content a visitor can actually see (see §2).
- More than one agent works in this repo — confirm the tree is yours before committing.
- **Never enter passwords or API keys into forms on Ali's behalf.** He types them himself.

### Workflow
Claude edits files directly once the folder is mounted. **Claude cannot push.** Ali pushes from
**Terminal.app** (never the VS Code terminal):
```
cd '/Users/firstclassexotics/Desktop/First Class Exotics' && rm -f .git/index.lock && git add -u && git commit -m "..." && git push origin main
```
Use `git add -A` only when new files are genuinely intended — name the files explicitly instead
(e.g. `git add HANDOFF.md HANDOFF-2026-08-19.md`).

Ali pastes terminal screenshots to confirm pushes. **Read the commit hash in the screenshot.**

### Site conventions
- Fleet images `images/fleet/<slug>/<slug>-NN.jpg` **+ matching `.webp`**, NN from `01`
- `-01` must be an exterior front three-quarter; interiors last
- 1600px q82 progressive where the source allows — **never upscale**
- Blog URLs `/blog/<slug>`. Canonical copy: "12+ years", "since 2014", and **"48+"
  everywhere a fleet size is stated** — fleet subtitle, the Fleet Access Network stat box, and
  the blog copy. Updated 21 Aug from the old mixed `45+`/`46+`; do not reintroduce those.
  ⚠️ **48 is the live card count.** If cars are added or sold, re-count with
  `grep -o 'data-car="' index.html | wc -l` and update all three places together.
- **Hours are `Open Daily 8am–10pm`** (schema `Mo-Su 08:00-22:00`). Changed 21 Aug from
  `Mon–Fri 8am–6pm · Sat 9am–6pm · Sun 9am–5pm`. Ali confirmed he genuinely answers that late —
  he is a one-man operation and "open" means reachable to book, not a staffed storefront.
  ⚠️ **Hours live in 24 places: 16 JSON-LD `openingHours` arrays, 1 `openingHoursSpecification`
  block (index.html), and 8 visible strings** across index, gift, terms and privacy. Change all
  of them together or you reintroduce a mismatch. ⚠️ **index.html's `openingHours` is
  pretty-printed across multiple lines** while the other 15 are single-line — a one-line
  find/replace silently misses it. It did on the first pass 21 Aug.
  **Also update the Google Business Profile — the site and GBP must agree.**
  Why it changed: competitors close later and were showing as *Open* while FCE showed *Closed*
  during the evening booking window. Monza 10pm, Peacock 10pm, Jungle 7pm, FCE was 6pm.
- Address is **"2060 Placentia Ave Ste A4, Costa Mesa, CA 92627"** — **no comma before
  "Ste", and "Ste" never "Suite"** — in visible copy *and* in JSON-LD `streetAddress`. This is
  verbatim what the Google Business Profile shows (confirmed 21 Aug). All 40 occurrences match.
  Check with `grep -rn 'Placentia Ave, \|Suite A4' --include='*.html' .` — that must return
  nothing. Two footer instances use a `·` separator before the city; that is a deliberate
  design choice and is fine.

### Scheduled tasks (all on the iMac, only run while the app is open)
| Task | Schedule |
|---|---|
| fce-lead-calendar-sync | every 2 hours |
| fce-sync-watchdog | 9am / 2pm / 7pm |
| fc-exotics-inbox-monitor | 8am / 6pm |
| bioaminex-inbox-monitor | 8am / 6pm |

**If Ali works from the MacBook, these stop running.**

---

## 9. How Ali works
- Concise and direct. Short answers, no padding. Gets frustrated with process overhead when he's
  asked for something specific — **bias toward doing**.
- **Verify against production. Never say something is fixed without checking.**
- He is not a developer. Give exact copy-paste commands and say where to paste them
  (**Terminal**, never Ace, never the VS Code terminal). He will ask "am I pasting this?" if a
  code block is shown as evidence — **label evidence as evidence.**
- **Distinguish broken from optimization every time.**
- **Show, don't assert, on anything visual.** Stage the actual image and send it to him — that
  is how the 750S and the colour questions got resolved in one round each.
- He often misremembers which of two similar tasks was completed — as with the JSON-LD work
  (§3). **Check before agreeing or disagreeing, and show the receipt.** He accepts evidence
  readily; he does not accept assertion.
- **He is usually right about his own business.** He corrected the review list three times and
  the 750S question once, and was right each time. When he contradicts the data, believe him
  and re-check the data.
- He prefers plain language over jargon — he pushed back on paint-code specificity with
  "you don't need to get so technical."
- Own mistakes plainly and move on. Do not over-apologize.

---

## 10. Suggested next session

**Most of what follows is blocked on Ali or on time. Do not invent site work to fill the gap —
§10's closing line still stands. The ONE live workstream is wrap SEO, item 1.**

1. 🔵 **VINYL WRAP SEO — IN PROGRESS 10 Sep. Hub done, city pages + pricing next.**
   **Done 10 Sep:** ✅ audit (pages are sound, not doorways) · ✅ hub has real photos,
   0 stock · ✅ tint + ceramic added to site **and** GBP · ✅ GBP wrap category + 6 services
   · ✅ 2 GBP posts live with Learn-more buttons · ✅ **pricing section + FAQPage schema
   live** · ✅ cross-links from 7 rental city pages · ✅ GSC diagnosed (wrap pages ARE
   indexed).
   **Still owed by Ali:** GSC **Performance** screenshot filtered to `/vinyl-wrap`
   (Queries tab, last 3 months) — this is the BASELINE and has been asked for three times;
   more wrap photos, **especially BEFORE shots** (red Tesla, black Escalade) plus tint and
   ceramic jobs; and four content facts (film brands stocked besides 3M, wrap warranty
   length, realistic ceramic lifespan, what the customer does for the 3–5 days).
   **Still owed by Ace:** city-page photo swap (all 10 are still 100% stock — the last
   real gap), 2 blog posts, sitemap/lastmod hygiene. Brief: `ACE-PROMPT-WRAP-SEO.md`.
   ⚠️ **Do not re-audit, re-request-index, or rebuild the pricing/FAQ sections.** The
   remaining upside is photos on the city pages and the two blog posts, nothing else.
   📌 **Measurement plan:** wrap-quote form submissions (Pushover alerts on Ali's phone)
   are the real scoreboard — baseline is **ZERO genuine leads, 15 May → 15 Sep** (corrected
   15 Sep; the old "1 genuine lead" was Ali's own test — see §WHAT-HAPPENED item 4).
   Secondary: GSC Performance on `/vinyl-wrap` in **early Oct** vs the baseline screenshot.
   ✅ **GSC DIAGNOSED 10 SEP EVENING — ALL 11 WRAP PAGES ARE INDEXED.** Neither
   not-indexed bucket contains a single extensionless wrap URL (only the redirecting
   `vinyl-wrap-dana-point.html` variant appears — harmless). Wrap problem = demand/
   conversion, NOT indexing; do not Request-Index them. The actually-unindexed content is
   **9 blog posts** (8 never crawled — weak internal linking; link Ace's 2 wrap posts
   prominently from the hub) plus dead Wix ghosts. 404 report (6): 4 stale (rules exist),
   `/exoticlinx` deliberate, `/luxurycarrentallosangeles` was real → 301 → `/exotic-car-rental-lax`
   added 10 Sep. Also added: cross-links from all 7 rental city pages to wrap pages.
   Original context below still applies:
   **11 wrap pages exist:** `vinyl-wrap.html` (hub) plus 10 city pages — corona-del-mar,
   costa-mesa, dana-point, huntington-beach, irvine, laguna-beach, mission-viejo,
   newport-beach, san-clemente, yorba-linda. All served without `.html` (§2).
   ⚠️ **Before optimising anything, establish the baseline — do not assume these pages are
   underperforming.** They may simply be new. Ask Ali for a **Search Console screenshot**
   filtered to `/vinyl-wrap` (impressions, clicks, avg position, queries) — §8 says an agent
   cannot read GSC and WebFetch lies about this site.
   ⚠️ **The city pages are near-duplicates of each other** — that is the most likely real SEO
   problem (thin/templated doorway pages), not tags. Check before touching titles.
   ⚠️ **Wrap is a different business from rentals.** Confirm with Ali who the wrap customer is
   and whether he actually wants volume here before investing in it.
   ✅ **The wrap-quote form now pushes a phone alert (§16)** — so any traffic won is captured.

2. ✅ **REVIEW COUNT RE-CHECKED 7 SEP — 92.** Screenshotted by Ali, 11:34am PT (90 → 91 →
   92; 2-for-21 over 17 days, ~9.5%). See §6. **The action is now: Ali sends the 26 batch-2
   drafts himself from Gmail, then the workstream stops** — no 2022–24 cohorts. The two new
   reviews were replied to 7 Sep. Next count re-check: **14+ days after batch 2 goes out**,
   not before. ⚠️ **Log the date batch 2 actually goes out — the 14-day clock starts there.**
3. ✅✅ **BATCH 2 SENT BY ALI — 10 SEP 2026, 11:17am PT. All 25.** Verified in `in:sent`
   (`subject:"Quick favor" newer_than:2d` → 25 threads, 18:17–18:18 UTC) and **zero drafts
   remain**. All four judgement calls were settled first: Rajesh — leave it; Siqi — leave it;
   "lol lol"/"SK" — skip both; John Means III — skip, draft trashed.
   **The review workstream is now WAITING ON TIME, not on work or on Ali.**
   🔴 **NEXT ACTION — do not check before 24 Sep.** §6 says give it 14 days minimum; batch 1's
   honest read came at 17 days. **Best comparison date is 27 Sep** (17 days, like-for-like).
   Then ask Ali for the live Google count — an agent cannot read it — and score it:
   | Count on ~27 Sep | Means | Do |
   |---|---|---|
   | 96+ | >15% conversion, beats batch 1 | the 2022–24 cohorts (~250 names) become worth building |
   | 93–95 | ~5–12%, in line with batch 1 | **stop.** Channel is real but not a growth lever |
   | still 92 | 0-for-25 | **close the workstream.** Put the effort into customer content (§15) |
   ⚠️ **Batch 1 baseline for the comparison: 21 asks → +2 reviews in 17 days (~9.5%). The count
   was 92 on 10 Sep when batch 2 went out.**
4. ~~💰 **Andreas Kunz — 11 rentals, silent 14 months**~~ ✅ **CLOSED 27 Aug.** Ali confirmed
   he **is** Andy Koontz, his Alpha Solar partner (§14). Not a customer win-back — do not
   email him a review ask or a "we miss you" note.
5. ✅ **404 check CONFIRMED 7 Sep — first time since the rule scheme was built.** Ali opened
   the bare `https://www.firstclassexotics.com/HANDOFF-2026-09-07.md` in Chrome and got the
   branded 404 page. Screenshotted. The `force = true` rule scheme is proven working
   end-to-end: new file → rule added → pushed → deployed → 404 live. **Nothing to do here;
   repeat this check for each new snapshot.**
6. **Review the 12s continuous-take 720S video** (§15). It is the newest recipe and Ali has
   not judged it. One question decides everything: **does the woman stay continuous from the
   moment the car enters frame to the moment she walks off?** If yes, the recipe is locked and
   applies to any of the 48 cars. If no, drop the exit beat entirely.
7. **Fleet photo authenticity** (§15). Ali confirmed the Maybach S580 photos are **not his
   car**. The satin-black 720S photos share the **same generated villa-and-coastline
   background**. A chunk of the fleet gallery is probably stock or AI, not his inventory.
   This is audit item #11 and it is bigger than "stock photos" — it is a claim about what he
   owns. **Ali's decision, do not start unilaterally.**
8. **`og:image` under 1200px on 34 pages** — the only real optimization left. Not broken.

### Minor, non-urgent
- ⚠️ **GBP address now reads `2060 Placentia Ave Unit A4`, the site says `Ste A4`.** Spotted
  in the 7 Sep screenshot. §8 fixed the site's 40 occurrences to `Ste A4` on 21 Aug precisely
  because that was verbatim what GBP showed then; GBP has since drifted (or was edited). NAP
  strings should match exactly. **Cheaper to change GBP back to `Ste A4` than to touch 40
  files — Ali's call, one edit in the profile.** Not broken, no ranking evidence, low priority.
- `images/fleet/2024-maserati-mc20-cielo-black/-01.jpg` is an **interior** shot. §8 conventions
  say `-01` must be an exterior front three-quarter, interiors last. `-06` or `-02` is correct.
  Card renders fine; cosmetic only.

**Do not invent site work.** The remaining upside is narrow and named: (1) real photos onto
the 10 wrap city pages, (2) the 2 wrap blog posts, (3) reviews on their own clock, (4) the
fleet stock-photo decision (§10 item 7), which is still Ali's call. Everything else is done.

### 📸 The habit that beats any SEO task — tell Ali this, it is the real lever
Every job that leaves the shop = **3 photos (before, in-progress, after) + 1 GBP post**.
The 10 Sep Tesla and Escalade took ~20 minutes total and produced the first real proof the
wrap pages have ever had. Ali has the phone, the cars and the shop; the bottleneck was never
the website. **Before shots are the highest-value asset he can produce** — a red-to-satin-black
before/after outperforms any copy change on the page. Photos go to `images/wraps/_raw/`
(gitignored) and get processed per §2.

### 10.8 — 🟢 16 SEP: THE FIRST WRAP REVIEW LANDED. COUNT AT 94.
Ali screenshotted the GBP Reviews tab 16 Sep. **5 stars from "Eric", posted ~15 Sep**, and it is
the **first review in the business's history that is about a wrap rather than a rental**:
*"I just got my car wrapped by these guys... communication was great, sent me pictures and kept
me updated every step of the way."* **Three customer photos attached** (white/silver Escalade).

**Why this matters more than the star:** §10.7 named "all 92 reviews are rental reviews, zero
wrap social proof" as the biggest gap for wrap queries — Google reads what reviews are *about*.
That gap is now open by one. Customer-attached photos also count toward the GBP gallery, which
had no wrap work in it, so the photo gap is no longer at zero either.

⚠️ **COUNT WAS 94 ON 16 SEP — this is NOT the batch-2 read.** 92 on 10 Sep → 94 on 16 Sep.
Eric came from a wrap job, not the email ask list, so he must not be scored against batch 2.
The §10 item 3 gate (27 Sep, like-for-like vs batch 1's 2-for-21) still stands on its own.

📝 **Reply drafted 16 Sep, NOT confirmed posted.** Picks up his own point about communication,
says "wrap" once naturally, names the vehicle and Costa Mesa. Check whether it went up — an
unreplied review is a missed signal, and Google favours profiles that respond.
→ **The standing ask: every wrap customer gets asked for a review that uses the word "wrap".**
Ten of those beat anything left in this repo for "car wrapping irvine".

### 10.7 — 🔴 15 SEP: GSC PERFORMANCE BASELINE CAPTURED. IT IS A RANKING PROBLEM.
Read directly from Search Console in Ali's Chrome (Browser 1) — **the property is a
URL-prefix property, `https://www.firstclassexotics.com/`, NOT `sc-domain:`** (the domain
form returns "you don't have access"). Filter: Page custom regex `~/vinyl-wrap`, 3 months,
**14 Jun → 13 Sep 2026**. This is the baseline §10 asked for four times. Do not re-request it.

| Metric | Value |
|---|---|
| Total clicks | **5** |
| Total impressions | **1.76K** |
| Average CTR | **0.3%** |
| Average position | **12.8** |

**Top 10 of 77 queries — every one at ZERO clicks:**

| Query | Impr. | Kind |
|---|---|---|
| luxury car rental orange county | 137 | ❌ rental |
| first class exotics daytona beach fl | 64 | ❌ the FL namesake (§4) |
| exotic car rental newport beach | 26 | ❌ rental |
| exotic car wraps | 25 | ✅ wrap |
| car vinyl wrapping irvine | 20 | ✅ wrap |
| newport beach car graphics | 16 | ✅ wrap |
| car wrapping irvine | 16 | ✅ wrap |
| orange county luxury car rentals | 15 | ❌ rental |
| newport beach vehicle wraps | 15 | ✅ wrap |
| orange county luxury car rental | 14 | ❌ rental |

🔴 **THE CORRECTED DIAGNOSIS — this overturns the 10 Sep "demand/proof problem" call.**
1. **Demand is real and already reaching the pages.** "car vinyl wrapping irvine", "car
   wrapping irvine", "newport beach vehicle wraps", "newport beach car graphics" are exactly
   the local commercial queries this business wants. People ARE searching.
2. **The pages rank on page 2.** Average position **12.8**. Page 2 gets almost no clicks —
   5 clicks on 1,760 impressions is what position 12.8 looks like, not a page defect.
3. **Zero form fills is DOWNSTREAM of 5 clicks, not a conversion failure.** You cannot
   diagnose a form from 5 visits. §10.6's "zero real leads" stays true but stops being
   evidence about the form or the copy.
4. **~74% of the top-10 impressions are wasted** — 192 on rental queries, 64 on the Daytona
   Beach namesake. Google is still unsure these are wrap pages.

⚠️ **So the lever is RANK, not more page content.** The remaining handoff tasks (city-page
photos, 2 blog posts) are fine but they are not what moves 12.8 onto page 1 for a local
service query. Ranking for "car wrapping irvine" is driven mostly by the Google Business
Profile and by topical proof:
- **GBP is the main lever and it is already moving** — the Vehicle wrapping service category
  + 6 services were added 10 Sep. Photos and ~weekly posts compound from there.
- **All 92 reviews are rental reviews. There is zero wrap social proof anywhere.** For wrap
  queries this is the biggest single gap — ask every wrap customer for a review that says
  the word "wrap".
- Real photos on the 10 city pages still help, but rank them below the two items above.

⚠️ **THE WINDOW PREDATES THE GBP WORK — read the table accordingly.** It covers
14 Jun → 13 Sep. Ali's GBP changes (Vehicle wrapping category + 6 services, 2 posts) landed
**10 Sep**, three days before the window closes, and category changes take weeks to move local
rank. **Position 12.8 is the OLD profile's number.** Nothing here measures the GBP work; that
is the point of a baseline. First honest read on whether it moved: **mid-to-late Oct**.

📌 **Re-read this same filter in early Dec** (3 months out) against the table above.

### 10.6 — ✅ 15 SEP: the two missing BEFORE shots are in (Tesla + Escalade)
Ali had them in `~/Downloads` all along. Both previewed and matched against the existing
after-shots before filing (per the §10.2 rule — identify by sight, never by filename):
- **Red Tesla Model 3 → satin black.** Before shot is at the FCE unit (A4 door + FC logo
  visible), 1448×1086 — the exact same frame size as the existing `-01` after shot, so the
  pair sits perfectly in the grid. Filed as `satin-black-tesla-model-3-05`.
- **Gloss black Escalade → Nardo Gray.** Matched to `nardo-gray-cadillac-escalade` by the
  wheels (identical black-and-machined multi-spoke), body generation and trim. Filed as
  `nardo-gray-cadillac-escalade-04`. ⚠️ **This is the Nardo Gray truck, NOT
  `satin-black-cadillac-escalade`** (the silver→satin-black one in the Process panel). The
  two Escalade jobs stay separate — §10.2 warned about exactly this.
No plates visible in either, so no blurring needed. Processed per §2 (q82 jpg+webp, no
upscale — neither needed it).

**`vinyl-wrap.html`:** two new before/after pairs in `.transform-section`. The Tesla pair is
placed **first**, ahead of the CT5-V — §10's closing note calls red-to-satin-black the
highest-value asset on the page, so it leads. The Escalade pair sits between the CT5-V and
the Huracan. Existing pairs and the Process panel untouched.
Verified: `<section>` balance 10/10, all **36** referenced wrap images exist on disk, hub
still has **0** stock photos, `git status` shows only the 2 intended files + 4 new images.
⚠️ The Escalade pair is **not a matching-angle pair** (before is a front three-quarter, after
is a profile) — honest before/after of the same truck, but don't describe it as same-angle
the way the CT5-V pair can be.

### 10.3 — ✅ 11 SEP: Huracan chrome wrap added (commit `e46bac0`, pushed and live)
Ali AirDropped 6 more photos same session (2 white before, 4 chrome after). All confirmed real
by Ali directly, including the dry-lakebed shot (flagged first per the §15 authenticity lesson
— Ali confirmed it's a real photo they took, not stock). `images/wraps/chrome-lamborghini-huracan/`
now has 6 processed photos. Hub's transform-section now carries per-car labels since it holds
two jobs (CT5-V + Huracan), plus a small unlabeled 2-up strip ("Out In Orange County") for the
outdoor-lot and dry-lakebed shots. Two background plates (a different car in frame in two shots,
not the subject) blurred same as before.

### 10.4 — ✅ 11 SEP: hero background swapped to the chrome Huracan (commit `e7692a9`, pushed and live)
Ali asked to swap the `/vinyl-wrap` hero background off the Tesla and onto the chrome Huracan
("looks so good"). One CSS rule changed — `.wrap-hero-bg` now points at
`chrome-lamborghini-huracan-01.jpg`. Nothing else touched: `og:image`/`twitter:image` meta tags
and the finishes-grid Tesla card still reference the Tesla photos — worth revisiting if the
Tesla card ever gets swapped for something else.

### 10.5 — ✅ 11 SEP: McLaren 570S custom livery wrap added
Ali AirDropped 4 more photos (2 white before, 2 after — a custom black/white livery with a
fade-dot stripe and red pinstripe accents, shot in the FCE showroom). No plates visible in any
of the four, so no blurring needed this time. Processed into
`images/wraps/custom-livery-mclaren-570s/` (4 photos). Added a third car label to the
transform-section — "McLaren 570S — Custom Livery" — with two before/after rows (one per shot
angle) since both angle pairs were genuinely before/after, not just bonus shots. This is the
third real job on the hub now (CT5-V, Huracan, McLaren) — worth considering whether the section
needs a "view more" collapse if a fourth job comes in.

---

## 13. ✅ 26 AUG — THE HIGGSFIELD COPYRIGHT FILTER IS SOLVED

§12 said *"never write a brand name in a Higgsfield prompt."* **That was necessary but not
sufficient.** Two MC20 prompts were rejected on 25 Aug that already contained
*"no badges, no emblems, no logos"*. The MC20 finally generated on 26 Aug once two things
changed together:

### The recipe — reuse this for every car
1. **De-badge the reference images.** Higgsfield inspects the ATTACHED IMAGES, not just the
   prompt text — its upload panel says *"Protected content is not allowed."* Blur every
   visible badge, script and plate before uploading.
2. **Drop replication language.** *"match its … precisely. Do not redesign the car."* reads as
   intent to reproduce a protected design. Use instead:
   *"Use the attached images as the visual reference for the car in this film."*
3. Still never write the marque or model name. Describe the form.

⚠️ **The 25 Aug guidance recommended attaching `-04`, which is the photo with "Maserati" in
large red script across the rear.** Check what is actually IN a photo before recommending it.

### Deliverables — all in `Desktop/FC videos/`, NOT the repo
| Path | What |
|---|---|
| `MC20-HIGGSFIELD-PROMPT.md` | MC20 prompt v2 + full rejection diagnosis + escalation order |
| `HURACAN-HIGGSFIELD-PROMPT.md` | pink Huracán LP 580-2 at a white mansion, cliff view |
| `MC20_refs_debadged/` | 5 de-badged MC20 references |
| `Huracan_refs_debadged/` | de-badged `IMG_2972` (gold bull on the nose blurred) |

**Do not put these in the repo folder** — every root `.md` is publicly served until a
`netlify.toml` rule is added (§11). These have no reason to be on the web.

### Gotchas found 26 Aug
- **The device VM cannot decode HEIC.** `ffmpeg` fails on `.HEIC`. Stage to the cloud
  container and convert with `pillow-heif` (`pip install pillow-heif --break-system-packages`),
  then commit back. His iPhone photos are HEIC.
- **`~/Downloads` was granted this session only.** Folder grants do not persist — request again.
- **Do not attach `IMG_2969`** (pink Huracán): GOLDLINX signage, a wall TV and framed artwork
  in frame. Visible third-party text and logos are exactly what the filter catches.
- **Credits: Generate quoted 126 on 26 Aug**, down from 330. A 55%-off promo was running.
- **`SendUserFile` → `device_commit_files` can 404** ("org-scoped file"). Re-send to get a
  fresh `file_uuid` and retry; it worked on the second attempt.
- **Pink drifts warm.** Golden hour pushes bubblegum pink toward salmon — pin the hue in the
  prompt, or switch to "bright overcast, soft even light".
- **"Cliff view" invites an aerial**, which is the documented failure mode (§12). Ban drone
  pull-backs explicitly in the negative line.

### ⚠️ Unresolved: the original 720S prompt is gone
Ali asked for "the prompt you did for the black 720S." **It was never saved to a file** — the
`ACE-PROMPT-*.md` files in the repo are Ace *site-build* tasks, not video prompts. It was
reconstructed from `hf_20260824_181259_7cd70e62….mp4` by pulling frames. **Save every prompt
that works to `FC videos/` from now on.**

---

## 14. ✅ ANDREAS KUNZ = ANDY KOONTZ — RESOLVED 27 AUG. NOT A CUSTOMER.

Asked 26 Aug: *"how many rentals from Andreas Kunz?"* Verified by direct Gmail query
`from:adobesign.com subject:"is Signed and Filed" to:<his address>` → **11 threads.**

2025: Jul 2 · May 14 · Apr 30 · Apr 18 · Feb 5 · Jan 11
2024: Dec 8 · Nov 9 · Aug 1 · Jun 7 · Apr 26

Eleven signings, then nothing since 2 Jul 2025 — roughly 14 months. On paper one of the
heaviest repeat customers in the book.

### ✅ ANSWERED 27 AUG — Ali: *"he is the same person, he is my partner at alpha."*
**"Andreas Kunz" (`andy.kunz.ventures@…`) is Andy Koontz, Ali's partner in Alpha Solar CA.**
The name spelling differs on the Adobe Sign contracts; it is one person.

**What this changes:**
- ❌ **No win-back campaign.** The 14-month gap is a partner's usage pattern, not churn. Ali
  talks to him already; an agent-drafted "we miss you" email would be embarrassing.
- ❌ **No review ask, ever.** A partner reviewing the business is not an arm's-length review.
  He was correctly excluded from both batches under the repeat rule — keep him excluded, now
  for a second and stronger reason.
- ⚠️ **Do not count his 11 signings as customer revenue** in any future analysis of repeat
  customers or lifetime value. They are partner usage. The same caution applies to anyone else
  on the Adobe Sign list who turns out to be a partner or vendor — §6 already excludes
  Kevin Hernandez, Patrick Thomas and Mark Andrew Nones on the same grounds.

⚠️ **Lesson: the Adobe Sign contract list is not a customer list.** It is a list of everyone who
ever signed a rental agreement — partners, co-op contacts and Ali himself included. Every
cohort built from it needs Ali's eyes before anything is sent. This is the fourth name the pull
surfaced that turned out not to be a customer.

---

## 15. 🎬 HIGGSFIELD VIA MCP — 27 AUG – 7 SEP. THE UPLOAD BLOCKER IS GONE.

§12 said the container cannot get images into Higgsfield, so image-to-video had to go through
Ali's browser. **That is no longer true for anything already on the website.**

### ✅ THE UNLOCK: `media_import_url`
Higgsfield fetches an HTTPS URL **server-side**. The entire fleet is already public at
`https://www.firstclassexotics.com/images/fleet/<slug>/<slug>-NN.jpg`, so **any of the 48 cars
can be used as a video reference with zero uploading and nothing for Ali to do.**
Verified 7 Sep on the satin-black 720S — imported, accepted, generated, no copyright rejection.

Flow: `media_import_url` → returns `media_id` → pass in `generate_video` with
`mode: "omni_reference"` and `medias: [{role: "image_references", value: <media_id>}]`.

### ✅ The whole Higgsfield MCP works from a cloud session
`balance`, `models_explore`, `generate_image`, `generate_video`, `jobs_wait`,
`show_generation_by_ids`, `media_import_url`, `get_workflow_instructions` all respond.
**The dead Chrome extension (§8) is not needed for any of it.**

### ⛔ What still does not work: getting the file back
`d8j0ntlcm91z4.cloudfront.net` is **blocked by egress from BOTH the cloud container and the
device VM** (`curl` → 403 from proxy). An agent can generate and display a video but **cannot
download it, rename it, put it in `FC videos`, or AirDrop it.**
**Ali downloads from Higgsfield History in Chrome, then AirDrops from Finder.** Do not promise
otherwise — this was tried both ways on 7 Sep and failed both ways.

### 💰 Real costs — preflight with `get_cost: true`, which submits nothing
| What | Credits |
|---|---|
| `nano_banana_pro` still image | **2** |
| `seedance_2_5` video, 10s, 720p | **65** |
| `seedance_2_5` video, 10s, 1080p | **90** |
| `seedance_2_5` video, 12s, 1080p | **108** |

⚠️ **`resolution` defaults to 720p — pass it explicitly or you silently ship 720p.**
⚠️ **A still is 2 credits: 32 stills for the price of one video.** Test any risky beat as a
still before committing to a generation. This is the single best way to protect his credits.
**Balance: ~88 credits as of 7 Sep** (445 at the start of the session).

### 🔴 Four hard-won lessons — do not repeat
1. **A numbered shot list makes people teleport.** Numbered beats read as separate scenes with
   no continuity, so a person appears from nowhere. **For anything with a human in it, write
   `ONE CONTINUOUS UNBROKEN SHOT` and describe a single camera move.** This was Ali's exact
   complaint and it is a prompt-structure bug, not a model limit.
2. **`no badges` in the negative line does NOT stop invented badge text.** The Maybach garage
   video came back with **"M430L"** stamped on the trunk. Text suppression does not work.
   **The only reliable fix is framing — never put the badge area in shot.** Add an explicit
   rule: *"the camera never travels behind the rear wheel."*
3. **Higgsfield tries to hijack prompts with presets.** A moody night prompt triggered a
   "use the IN THE DARK preset?" response and **submitted nothing.** Presets replace the whole
   shot structure. Decline with `declined_preset_id: <id>` and resubmit.
4. **Never spend credits on a compromise without saying so first.** 90 credits went on a 720S
   video generated with no reference images, because uploads were assumed impossible. It came
   back as a generic supercar and Ali rightly rejected it. The import path existed the whole
   time. **Say what the compromise is BEFORE spending, not after.**

### Generated this session — all in Higgsfield History, none downloaded
| Video | Verdict |
|---|---|
| Maybach S580, parking garage, 720p | ❌ invented "M430L" badge text |
| Maybach S580, hotel pickup at night, 720p | ✅ Ali: "the video is good" |
| 720S restaurant arrival, no refs, 1080p | ❌ Ali: "not one of my cars" |
| 720S restaurant arrival, imported refs, 1080p | not judged |
| **720S, one continuous take, woman drives in and gets out, 12s 1080p** | **unreviewed — §10 item 5** |

### The strategic point Ali should keep hearing
AI lifestyle video works only with **faceless people** — from behind, silhouette, cropped.
Faces and hands break, and for a business whose pitch is *family-run, Costa Mesa, 12+ years*,
obviously-AI people spend the trust that is his actual differentiator.
**The real lifestyle content is his 489 signed contracts** — weddings, proposals, birthdays.
That footage already exists on customers' phones, costs nothing, has real faces, and he is
already emailing that exact list for reviews. **If the review channel closes (§10 item 1), a
"send us your photos" ask to the same list is the natural replacement.**

### Prompt file
`FC videos/S580-HIGGSFIELD-PROMPT.md` — the Maybach garage prompt plus the de-badging checklist
and escalation ladder. ⚠️ **`FC videos` is NOT the repo — never put video in the repo folder.**

---

## 16. 🔴 OPEN 10 SEP — LEAD **TEXT** ALERTS STOPPED; EMAIL STILL ARRIVES

**Ali's report:** a website rental lead used to reach him as **both an email and a text**.
The email still arrives. The text does not. He cannot remember what the old text looked like
or what number it came from, so the source has to be found in configuration.

### ✅ Established 10 Sep — it was never the site
Grepped the whole repo for `twilio|sms|textbelt|clicksend|messagebird|telnyx`. **No SMS
sending code exists anywhere**, and none ever did — every `sms:` hit is an outbound
*"Text Us"* link for the customer (173 tel: / 27 sms: links, §8 GA4). The lead path is:

```
booking form  →  Netlify Forms  →  (a) Netlify email notification  →  Ali's inbox
                                →  (b) netlify/functions/submission-created.js
                                       → createCustomerAndLead()  → Supabase / FCE OS
```
`submission-created.js` only writes the lead to FCE OS. `subscribe.js` only pushes the popup
contact to **Brevo** (list 2, with a `SMS_CONSENT` attribute) — **it sends nothing to Ali**.
So the text came from **outside the repo**: a recipient configured in Netlify's notification
settings, or an external automation (Zapier / Make / Twilio).

⚠️ **`booking` form is alive** — 76 submissions, last one **8 Sep 18:06 UTC**. So leads are
landing; only the text leg is dead.

### ✅ CONFIRMED 10 SEP BY SCREENSHOT — IT WAS A CARRIER EMAIL-TO-TEXT GATEWAY
Ali sent the old thread from his iPhone Messages app. **The sender handle is
`formresponses@netlify.com`** — Netlify's own form-notification address — rendering as an SMS
thread. Body is the raw Netlify notification: *"(Form submission from booking form: Hendrik)
First Name: … Phone: … Email: …"*. **Last text in the thread: Sun 16 Aug, 12:06 AM.**

That is definitive: Netlify was emailing a **carrier email-to-SMS gateway address**
(`<number>@vtext.com` or similar) listed as a form-notification recipient, and the carrier
delivered it to Messages showing the *email* as the sender. Nothing else produces that thread.
**So the break is at the carrier, not in Netlify, not in the repo, and not anything Ali did.**
The email leg of the same notification still works, which is why only the text went quiet.

### 🎯 Why it died — the gateway theory, now the confirmed mechanism
Netlify form notifications support **email, Slack and webhooks — never SMS**. The standard
way people get "a text" out of Netlify is to add a carrier gateway address
(`9492945958@vtext.com`, `@txt.att.net`, `@tmomail.net`) as a *second email recipient*.
**Verizon, AT&T and T-Mobile have all been retiring these gateways**, which fits the symptom
exactly: the real email recipient still works, the gateway recipient silently stopped.
This needs no change on Ali's side to break — which is why "nothing changed and it stopped".

### ⛔ DEAD, PROVEN 9 SEP — VERIZON REJECTS BOTH GATEWAYS
Two test drafts were created and **Ali sent them himself** (§8 hard rule honoured) at 6:11 PM:

| To | Result |
|---|---|
| `9492945958@vtext.com` | **bounced** — `552 5.2.0 rejected AUP#POL` |
| `9492945958@vzwpix.com` | **bounced** — `552 5.2.0 rejected AUP#POL` |

`AUP#POL` is Verizon refusing on Acceptable-Use-Policy grounds — the gateway is switched off at
their end, not misconfigured at ours. **Ali is on Spectrum Mobile, an MVNO riding Verizon's
network**, so Verizon's retirement takes Spectrum customers with it.
**There is no setting on Ali's side, in Netlify, or in the repo that brings the old texts back.**
Do not spend time re-testing gateway addresses — this is settled.

### 🔎 The real problem underneath: the email alert is invisible
Ali's inbox shows **8,466 unread**. The Netlify email notification still arrives perfectly —
it just drowns. Any fix has to be a **separate channel with its own alert**, not another email.

### ⛔ Not yet read — the Netlify recipient list needs his login
The Netlify **API does not expose notification settings** (`get-forms-for-project` returns
forms and fields only). Tried reading the UI through the Chrome extension on 10 Sep — the
extension **responded fine** (first time since 19 Aug, §8 is stale on this) but that Chrome
profile is **not logged in to Netlify**, and per §8 hard rules Claude does not log in for him.

**What Ali needs to do — one page, one screenshot:**
`https://app.netlify.com/projects/firstclassexotics/configuration/notifications`
→ **Form submission notifications**. Screenshot the recipient list.
- A recipient ending in `@vtext.com` / `@txt.att.net` / `@tmomail.net` → **gateway theory
  confirmed**, and the fix is a real SMS relay, not a Netlify setting.
- Only his normal address → the text came from an external automation; check Zapier / Make
  for a disabled or task-capped zap.

### ✅ BUILT 9 SEP — PUSHOVER, ALI'S PICK. CODE DONE, AWAITING HIS KEYS.
`netlify/functions/submission-created.js` now fires a **Pushover** push before it touches
Supabase. Backup of the original at `~/submission-created.js.bak` on the iMac VM (ephemeral).

**What changed:**
- `notifyPushover(title, message)` — POSTs to `api.pushover.net/1/messages.json`,
  `priority: 1`, `sound: 'persistent'`, deep-links to `/fce-os/`. **Wrapped in try/catch and
  never throws** — a Pushover outage cannot stop a lead being created.
- **Alerts fire on all three lead forms** — `booking` ("NEW RENTAL LEAD"), `gift-request`
  ("GIFT CARD REQUEST"), `wrap-quote` ("WRAP QUOTE"). Previously the function ignored the
  latter two entirely. **FCE OS lead creation is still booking-only, unchanged.**
- **Alert runs BEFORE `createCustomerAndLead`** deliberately: if Supabase is down Ali still
  gets the lead on his phone.
- **Missing env vars = silent skip**, so the code is safe to deploy before the keys exist.

**Tested 9 Sep** in a scratch harness with a stubbed `fce-os-utils` and a fake `fetch`:
booking / wrap-quote / non-lead form / malformed body / keys-absent all behave correctly,
`node --check` clean. **Not yet tested against the live Pushover API** — that needs the keys.

⚠️ **Two Netlify env vars still needed — Ali enters these himself, §8 hard rule:**
`PUSHOVER_TOKEN` (application token) and `PUSHOVER_USER` (his user key).
Netlify → Project configuration → Environment variables. **Then redeploy.**
🔑 **Keys NEVER go in a file — the repo root is publicly served (§11).** Env vars only.
**Do not record either key in this handoff or any repo file.**

**🔴 PICK UP HERE — Pushover setup, stopped 9 Sep 6:40 PM. Three steps, ~10 minutes.**
1. ✅ **Account created and e-mail VERIFIED** (`ali@firstclassexotics.com`). Done.
2. ✅ **iOS app installed, device registered as `iphone` (9:51 AM).** 30-day trial started;
   $4.99 one-time after that. **The phone side is proven** — the app's own welcome push
   arrived. Two snags on the way, both resolved, note them if this is ever redone:
   - App Store demanded his **Apple ID password**; he reset it.
   - First launch, iOS **denied notification permission** — "This device cannot receive push
     notifications". Fixed by reinstalling and tapping **Allow**. ⚠️ With permission denied
     the Pushover API still returns *success* and nothing arrives; always confirm on-device.
3. ⏳ **No application token yet.** He has only the *user key*. `pushover.net/apps/build`
   → type **Application**, name "First Class Exotics" → yields `PUSHOVER_TOKEN`.

**Then:** add both env vars in Netlify → redeploy → submit the booking form on the live site as
a test. **First real end-to-end proof is that test — until it runs, this is unverified.**

## ✅✅ WORKING END-TO-END — PROVEN 10 SEP 10:54 AM
Ali submitted the live `wrap-quote` form at `/vinyl-wrap-costa-mesa`. **The Pushover alert
arrived on his iPhone in the same second (10:54:48)** — title `WRAP QUOTE: ali Hojat`, High
Priority, phone / email / vehicle / finish / best-time all rendered, `Open FCE OS` link live.
Netlify deploy `6aa20251ce70510008d554b9` ready/current, commit `34c662c`.
**The dead-SMS-gateway problem is solved. Lead alerts reach his phone again.**

✅ **LOCK-SCREEN DELIVERY CONFIRMED 10 SEP ~11:10 AM.** Alert + sound on the locked phone.
**Nothing is outstanding on lead alerts.**

**Why the first two pushes were silent — for the record, do not re-diagnose this:**
1. The **first install denied iOS notification permission**, so the app could only show
   messages when opened. The Pushover app flags this with a **red ⚠️ triangle in its header**
   and the text *"This device cannot receive push notifications."* **That triangle is the
   single fastest diagnostic — check it before touching any iOS setting.**
2. Fixed by **delete app → reinstall → tap Allow on the first-launch prompt** → re-register
   the device as `iphone`. The permission prompt appears **once per install**, so a denial is
   sticky and no Settings toggle recovers it.
3. After the triangle cleared, the remaining silence was simply that **the app was open in the
   foreground** — iOS suppresses the banner and sound in that case. Always test with the app
   swiped closed and the phone locked.
4. Also set **Banner Style → Persistent** (was Temporary, which flashes by in ~2s).

### Still worth doing
- **`zdt2xuoyjk@pomail.net` is Ali's Pushover e-mail alias** — anything mailed there becomes a
  push. Adding it as a Netlify form-notification recipient is a **zero-code backup path** that
  replicates the old vtext architecture with an endpoint that actually works. Not needed now
  that the function works, but it is the fallback if the function ever breaks.
- ✅ **DEAD GATEWAY DELETED 10 SEP.** Netlify → Project configuration → Notifications →
  Form submission notifications listed exactly two recipients:
  `ali@firstclassexotics.com` and **`9492945958@vtext.com`** — the vtext one confirming the
  diagnosis outright. The vtext row was deleted; **only `ali@firstclassexotics.com` remains**,
  which is the intended paper-trail copy. No more bounces on every submission.
- ⛔ **api.pushover.net is NOT reachable** from either the Cowork cloud container or
  `device_bash` on the iMac (both return `HTTP_CODE=000`). **Claude cannot test the Pushover
  API directly** — only Netlify's function can reach it. Diagnose from Netlify function logs
  or a live form submission, not curl.
⚠️ His user key appeared in a chat screenshot. Harmless without the app token, but if he wants
it clean he can regenerate it in Pushover Settings — **then the Netlify var must be updated.**

### Fix options that were considered — for the record, do not revisit
1. 🟢 **FREE STOPGAP, 2 MINUTES, NO CODE — do this regardless.** iPhone Mail → add
   `formresponses@netlify.com` to **VIP**, give VIP a loud custom alert tone. The email he
   already gets then buzzes the lock screen like a text. Solves the 8,466-unread problem
   without touching anything.
2. ⭐ **CHOSEN AND BUILT — Pushover wired into `submission-created.js`.** $5 one-time (iOS app),
   no monthly fee, **no carrier and no A2P registration**, alert lands in ~2 seconds with its
   own sound. ~15 lines in the existing function plus two Netlify env vars
   (`PUSHOVER_TOKEN`, `PUSHOVER_USER`). The function already fires on every booking and
   already has the lead's name, phone, email and car — nothing new to plumb.
3. **Real SMS via Twilio.** Actual texts, but US law now requires **A2P 10DLC registration**
   even to text yourself: ~$1.15/mo number + ~$2/mo campaign + one-time brand fee, and
   **days to weeks of approval before the first message sends**. Right answer only if Ali
   insists on a literal SMS.
4. **Brevo transactional SMS** — rejected. Brevo is already wired (`subscribe.js`) and the
   `BREVO_API_KEY` is in Netlify env, but US SMS through Brevo hits the same 10DLC/sender-ID
   wall as Twilio with less control. No advantage over option 3.
⚠️ **This is Ali texting himself, so the TCPA/consent problem in §6 does not apply.**

---

## 11. ⚠️ THE REPO ROOT IS PUBLICLY SERVED — NO CUSTOMER DATA IN MARKDOWN
Discovered 21 Aug. Netlify publishes the repo root and **nothing blocks `.md`**, so every
markdown file here is live on the open web:
`https://www.firstclassexotics.com/HANDOFF.md` returns this document in full. `robots.txt`
says `Allow: /` for everything except `/blog-publisher.html` and `/fce-os/`.

**How it happened:** the 21 Aug handoff listed all 21 review-ask customer email addresses as a
do-not-re-ask record. That published 21 customers' addresses. All third-party addresses across
`HANDOFF.md`, `HANDOFF-2026-08-17.md`, `-08-19.md` and `-08-21.md` were redacted the same day.

### Rules
- **Never write a customer email, phone number, or home address into any `.md` file in this
  repo.** Reference the Gmail query that produces the data instead.
- Names alone are acceptable. Contact details are not.
- The same applies to secrets — env var *names* are fine, values never.

### ✅ CLOSED 21 Aug — all 19 root docs now return 404
`netlify.toml` gained **19 explicit rules**, one per root `.md` file, each
`to = "/404.html"`, `status = 404`, **`force = true`**.
⚠️ **`force = true` is mandatory here.** Without it Netlify serves the real file *before*
consulting redirects, and the rule does nothing. If a doc ever becomes readable again, that
flag is the first thing to check.
⚠️ **One rule per file — no wildcard.** Netlify splats must sit at the **end** of a path, so
`from = "/*.md"` does **not** reliably match. **Any new `.md` added to the repo root is public
until a rule is added for it.** Either add the rule or keep new docs out of the repo.
`robots.txt` also gained `Disallow: /*.md$` — crawl hygiene, not a control.

⚠️ **TWO TRAPS WHEN VERIFYING THIS — both hit on 21 Aug:**
1. **Never test with a query string.** `…/HANDOFF.md?cb=1` **returns the document**; the query
   string stops the redirect matching, and it reads as "the rule failed." The bare
   `…/HANDOFF.md` correctly returns the 404 page. Test the bare URL.
2. **`WebFetch` can no longer reach these URLs at all** — it obeys the `robots.txt` line we
   just added and returns `ROBOTS_DISALLOWED`. A cloud session therefore **cannot verify this
   itself**. Ask Ali to open the URL in Chrome; do not try to route around robots.

✅ Confirmed live 21 Aug: `firstclassexotics.com/HANDOFF.md` returns the branded 404 page
(Ali screenshotted it).
✅ **Confirmed again 7 Sep** on `HANDOFF-2026-09-07.md` — bare URL, branded 404, screenshotted.
The full add-rule → push → deploy → verify loop is proven; deploy id changed
`6a8e1dca…` → `6a9efd55…` before the check. Homepage, booking form, fleet (48+), and the `/blog/mclaren-w1`
status-200 rewrite all still resolve normally.

Verified before push: 81 → 100 well-formed rules, zero duplicate paths, every pre-existing rule
still present in its original order, **119 insertions / 0 deletions**, and none of the
never-touch paths (`404.html`, `blog-publisher.html`, `agreement.html`, the two `google*.html`
verification files) or any `fce-os/` path caught by a new rule.

### ⚠️ STILL EXPOSED — not markdown
- **`fce-os/db/migrations/*.sql`** — three database schema files under the published root.
  `robots.txt` disallows `/fce-os/`, so Google will not index them, but robots is not access
  control and a direct fetch still works. **Deliberately not blocked:** §8 says never redirect
  or block `fce-os/`, and breaking that app was not worth the trade without Ali's say-so.
  **Ask him.** If the app does not read them at runtime — it almost certainly does not, they
  are migrations — three more `force`d 404 rules close it.
- `package.json`, `package-lock.json`, `vercel.json` (a leftover), `scripts/test-analytics.mjs`
  are also served. Harmless, but `vercel.json` is dead weight and could simply be deleted.
- ✅ Confirmed NOT exposed: `.claude/`, `.vscode/`, `.gitignore` — Netlify does not serve
  dot-directories. `https://www.firstclassexotics.com/.claude/settings.local.json` returns 404.

---

## 12. 🎬 CONTENT & VIDEO — new workstream, 22–24 Aug
Ali wants Instagram Reels of the fleet. Two routes were tested end to end. **Read this before
touching video work — it will save a day and a lot of his Higgsfield credits.**

### ✅ What works: cut his real footage with ffmpeg
`ffmpeg 6.1.1` is installed **on the device VM**, where the files already live — no staging
needed. Process the footage in place and only send the small finished file back.

**Delivered:** `FCE_Huracan_Reel_v2.mp4` — 15.00s, 1080×1920, 30fps, H.264 High + AAC, in
`Desktop → FC videos`. Push-ins on every static shot, accelerating cut rhythm, real engine
audio under a 6.6s drive-off. Ali's verdict on v1 was "ok"; v2 (motion + pacing + audio) landed.

**The working method — reuse it:**
1. `ffprobe` every clip for dimensions, duration, fps, rotation.
2. Pull ~6–10 stills per clip with **fast seek** (`-ss` BEFORE `-i`), tile them with
   `ffmpeg … tile=`, stage the sheets, and **actually look at the frames** before choosing cuts.
3. Cut each segment separately to a normalised mp4, then `concat`.
4. Verify duration, then send.

⚠️ **Device-VM gotchas, all hit on 22 Aug:**
- `device_bash` has a **45-second timeout**. Decoding 4K HEVC blows it instantly. One or two
  segments per call, never a loop over all of them.
- **Do not run many ffmpeg jobs in parallel** — 22 concurrent 4K decodes got OOM-killed.
  Small serial batches.
- Fast seek (`-ss` before `-i`) is the difference between 2 seconds and a timeout.
- iPhone clips report `3840x2160` but are **vertically shot** — ffmpeg auto-rotates on decode,
  so the real display frame is 2160×3840. **Already 9:16. Never crop them.**
- `SendUserFile` caps at **30 MB**. Encode a lighter preview copy for chat; the full-quality
  file is already on his Mac anyway.

### ⛔ What does NOT work: Higgsfield for editing
- **Shorts Studio** takes **one** video and **AI-restyles** it into generated clips. It does not
  cut footage together.
- **Personal Clipper** accepts **YouTube URLs only**.
- There is **no multi-clip timeline anywhere in the product.** It is a generation tool.
- The container **cannot upload to Higgsfield** — its S3 host is outside the egress allowlist
  (connection reset). Uploads must go through Ali's browser via `media_upload_widget`.

### 🔴 The copyright filter — this killed a generation
Higgsfield **rejects prompts that name a car marque or ask for its badge.** A Ferrari 296
prompt came back **"Rejected due to copyright restrictions"** (credits refunded). The upload
panel likewise says *"Protected content is not allowed."*

**Never write a brand name in a Higgsfield prompt.** Describe the car's *form* instead —
"compact mid-engine supercar, Kamm-tail rear, aero bridge, high central exhaust" — and add
`no badges, no emblems, no manufacturer logos, unbranded design` plus a hard negative line.

### Prompt patterns that actually hold up
- **Structure that works:** subject description → numbered shot sequence → lighting → style
  (camera/lens/grade/fps) → a long explicit `Negative:` line.
- **10–12s at 1080p, then Upscale.** 15s at 4K cost 330 credits and looked worse.
- ⚠️ **No wide aerials.** A coastal-drive generation produced a road that forked, dead-ended and
  U-turned into itself. These models hold no global scene map — long thin structures seen from
  altitude always break. Keep the camera **low, close, and moving with the car**, and let the
  road exit frame.
- ⚠️ **Cars float and slide.** Ali spotted this unprompted. Counter it explicitly: tires in firm
  contact, wheel rotation matching forward travel, car moves only where the wheels steer, body
  dips under braking. Put it near the **top** of the prompt — buried it gets ignored.
- **Satin/matte black needs rim light**, or it renders as a flat black shape. Say so.
- **Interiors break worst** — hands melt, controls deform. Keep interior beats as *details*
  (stitching, door sill, looking outward), never a driver POV with hands on the wheel.

### Image-to-video is the only way to get HIS car
Text-to-video always invents a lookalike. Attaching his own photos as references keeps the real
paint, wheels and interior. ⚠️ **Uploading to the Uploads tab does NOT attach them** — Ali lost
time here. Attach via the **media slot** in the left panel, or type **`@`** in the prompt box
(the field's own placeholder says "Use @ to reference assets").

### 💰 Credits
**Plus plan. 445 credits remaining, checked directly via the Higgsfield MCP on 27 Aug.**
(Started at 1200; the 24 Aug "over 90% used" note was wrong or has since been topped up.)
At ~126 per generation that is roughly **3 more runs**. Warn him before spending.
Failed and copyright-rejected generations are refunded.

⚠️ **The Higgsfield MCP works from a cloud session — `balance`, `get_workflow_instructions`,
`show_medias` and the `generate_*` tools all respond.** This is the way to check credits and
drive generation; the Chrome extension has been dead since 19 Aug and is not needed for it.
**Uploads still cannot go through the container** (§12 — S3 host outside the egress allowlist);
reference images must be uploaded from Ali's browser, but once uploaded they are addressable by
media ID via `show_medias`.

### 📋 The shot list — the real fix
The gap between his footage and a lifestyle shoot is **shooting**, not editing. A twelve-shot
iPhone field guide is published as an artifact he opens on his phone at the car:
**https://claude.ai/code/artifact/a3b97159-996e-445e-820e-317d514e735b**
~20 min per car. The two rules that matter: **move at half the speed that feels right**, and
**one camera move per shot**. Update it by republishing that same URL.

### Where the files are
`Desktop → FC videos` (granted via `device_request_folder_access`, **not** a default mount —
request it each session). Contains the 5 source iPhone clips (`IMG_2734/35/37/38/40.MOV`, 4K60
vertical), `FCE_Huracan_Reel_v1.mp4` and `_v2.mp4`, older fleet clips, and Higgsfield outputs
named `hf_2026*.mp4`. Scratch dirs `_sheets/` and `_cut/` are safe to delete.
⚠️ **Never put video in the `First Class Exotics` folder — that is the git repo.**
