---
name: content-pipeline
description: >
  Run a multi-agent content production pipeline where specialist agents work
  together to research, write, edit, optimise for SEO/GEO, and validate against
  analytics data — with a master agent reviewing all outputs before human
  approval. Use this skill whenever the user wants to produce content using
  multiple agents, asks about agent pipelines, content automation, multi-agent
  content workflow, orchestrated content creation, or wants one agent to search
  the web while others write and optimise. Also trigger when the user says
  "run the content pipeline", "create content for [topic]", or wants to produce
  a piece of content that goes through research, writing, editing, SEO, and
  analytics review stages before approval. The pipeline produces content into
  .claude/pipeline/ and halts for human approval before publishing.
---

# Content Pipeline Skill

A multi-agent content production workflow. Six specialist agents collaborate,
each writing outputs to `.claude/pipeline/`. The Master Agent reviews all outputs
and halts for your approval before anything is published.


## Master Reference — Approved Sources & Tournament Lists

*This is a quick-reference summary only. The single authoritative, agent-referenced list is the "Source Verification Policy" section (appears twice below — once for Full Pipeline, once for Fast Mode — both are the same policy). If anything here ever conflicts with Source Verification Policy, Source Verification Policy wins.*

Follow the sources for creating articles.

**NEWS AGGREGATORS / GENERAL TOOLS (all sports, every article)**
Google Trends, Google News, Yahoo Sports, Apple News, Flipboard, Twitter/X, BuzzSumo, SimilarWeb

**GENERAL SPORTS SITES**
ESPN, BBC Sport, The Guardian, SI.com, The Athletic, Sky Sports, Bleacher Report, The Times, Telegraph Sport

### ⚽ FOOTBALL

**Official League/Federation Sites:**
Premier League, La Liga, Bundesliga, Ligue 1, Serie A, MLS, Eredivisie, Liga MX, EFL Championship, EFL League One, NIFL Premiership, Primera A Colombia, Scottish Premiership, Primeira Liga, Saudi Pro League, Argentine Primera División, Brazilian Serie A, A-League, Super Lig (Turkey), Pro League (Belgium), J1 League (Japan), UEFA, FIFA, Copa Libertadores/Sudamericana (CONMEBOL), AFCON/CAF Champions League, CONCACAF Champions Cup/Gold Cup, AFC Champions League, Women's Super League (FA)
(+ all official club sites and tournament sites generally)

**Official Club Sites:**
Arsenal, Chelsea, Liverpool, Man City, Man United, Tottenham, Barcelona, Real Madrid, Atletico Madrid, AC Milan, Juventus, Bayern Munich, Borussia Dortmund, PSG
(+ all official club sites and tournament sites generally)

**News Sites:**
Sky Sports, The Athletic, BBC Sport, ESPN, The Times, The Guardian, Telegraph Sport, Bleacher Report, Goal.com, 90min, Football Italia, Planet Football, Marca, AS, L'Equipe, Kicker, MLSSoccer.com, Daily Record Sport, The Scottish Sun Sport, BBC Sport Women's Football, Women's Football Network, UEFA.com, TEAMtalk, Football Insider, GiveMeSport, TalkSport, Mirror Sport, The Sun Sport, Football365, Caught Offside, Sportskeeda (football), calciomercato.com

**Data/Stats Sources:**
Sofascore, FotMob, FBref, WhoScored, The Analyst, Opta, StatsBomb, Transfermarkt, Flashscore, Understat, Capology, FootyStats, 11v11, Soccerway, Squawka, American Soccer Analysis

**Tier 1 — Named Journalists (transfer/breaking news confirmation):**
Fabrizio Romano, David Ornstein (The Athletic), Paul Joyce (The Times), Florian Plettenberg (Sky Sports Germany), Gianluca Di Marzio

**Tier 2 — Reliable Reporting:**
ESPN, The Athletic, Sky Sports, BBC Sport, The Times, The Guardian, Telegraph Sport

**Tier 2 — Named Journalists:**
James Pearce (The Athletic), Graeme Bailey (TEAMtalk), Simon Stone (BBC Sport)

**Tier 3 — Corroborating Only (never sole source):**
TEAMtalk, Football Insider, Goal.com, 90min, GiveMeSport, TalkSport, Mirror Sport, Daily Mail Sport, Evening Standard Sport, Leicester Mercury / regional club outlets, Marca, AS, L'Equipe, Kicker, Caught Offside

### 🏏 CRICKET

**Official League/Federation Sites:**
icc-cricket.com, bcci.tv, ecb.co.uk, cricket.com.au, pcb.com.pk, cricket.co.za, windiescricket.com, srilankacricket.lk, tigercricket.com.bd, nzc.nz, acbafghanistan.com, iplt20.com, thehundred.co.uk, bigbash.com.au, cplt20.com, psl-t20.com, sa20.co.za, ilt20.ae, majorleaguecricket.com, asiancricketcouncil.com
(+ all official club sites and tournament sites generally)

**News Sites:**
ESPNcricinfo, Cricbuzz, ICC Official, Cricket.com, BBC Sport, The Guardian, The Times, The Athletic, NDTV Sports, Hindustan Times Sport, Times of India Sport, Indian Express Sport, Sportskeeda (cricket)

**Data/Stats Sources:**
Sofascore, Flashscore, ESPNcricinfo Statsguru, Howstat, CricketArchive, The Analyst, IPL Official Stats, CricViz, Cricmetric, Cricsheet, StatsCricket

**Tier 2 — Reliable Reporting:**
ESPNcricinfo, Cricbuzz, BBC Sport, The Guardian, The Times

**Tier 3 — Corroborating Only:**
NDTV Sports, Hindustan Times Sport, Times of India Sport, Indian Express Sport, Sportskeeda (cricket)

### 🎾 TENNIS

**Official League/Federation Sites:**
atptour.com, wtatennis.com, itftennis.com, ausopen.com, rolandgarros.com, wimbledon.com, usopen.org, nittoatpfinals.com, daviscup.com, billiejeankingcup.com, lavercup.com
(+ all official club sites and tournament sites generally)

**News Sites:**
Tennis World USA, Tennis Now, Tennis365, ESPN, BBC Sport, The Guardian, The Times, The Athletic, Telegraph Sport, Essentially Sports (tennis), Sportskeeda (tennis)

**Data/Stats Sources:**
Sofascore, Flashscore, Tennis Abstract, ATP Official Stats, WTA Official Stats, The Analyst, Ultimate Tennis Statistics, Open Era, Match Charting Project, Tennis Insight, TennisExplorer, Jeff Sackmann GitHub

**Tier 2 — Reliable Reporting:**
ESPN, BBC Sport, The Guardian, The Times, The Athletic

**Tier 3 — Corroborating Only:**
Tennis365, Essentially Sports (tennis), Sportskeeda (tennis)

---

### Tournament Lists

**⚽ FOOTBALL**

*Leagues (18):* Premier League, La Liga, Bundesliga, Ligue 1, Serie A, Brazilian Serie A, MLS, Eredivisie, Liga MX, EFL Championship, EFL League One, NIFL Premiership, Primera A Colombia, Scottish Premiership, Primeira Liga, Saudi Pro League, Argentine Primera División, A-League

*Tournaments/Cups (26):* FIFA World Cup, FIFA Women's World Cup, UEFA Champions League, UEFA Europa League, UEFA Conference League, UEFA Nations League, UEFA European Championship (EURO), UEFA Super Cup, UEFA Women's Champions League, FA Cup, Carabao Cup, Copa del Rey, DFB Pokal, Coppa Italia, Coupe de France, Copa America, Copa Libertadores, Copa Sudamericana, AFCON, Asian Cup, CAF Champions League, CONCACAF Champions Cup, Gold Cup, AFC Champions League, Club World Cup, Women's Super League

**Football Total: 44**

**🏏 CRICKET**

*ICC Events (4):* ICC Test Championship, ICC ODI World Cup, ICC T20 World Cup, ICC Champions Trophy

*Major Rivalries / Bilateral Series (4):* Asia Cup, The Ashes, Border-Gavaskar Trophy, Bilateral Series

*Domestic T20 Leagues (8):* IPL, BBL, CPL, PSL, The Hundred, SA20, ILT20, MLC

**Cricket Total: 16**

**🎾 TENNIS**

*Grand Slams (4):* Australian Open, French Open, Wimbledon, US Open

*ATP Masters 1000 (9):* Indian Wells, Miami Open, Monte-Carlo, Madrid Open, Italian Open, Canadian Open, Cincinnati Open, Shanghai Masters, Paris Masters

*ATP 500 (7):* Dubai Tennis Championships, Barcelona Open, Halle Open, Queen's Club Championships, Vienna Open, Basel Open, BOSS Open Stuttgart

*WTA 1000 (9):* Indian Wells, Miami Open, Madrid Open, Italian Open, Canadian Open, Cincinnati Open, Wuhan Open, China Open, Guadalajara Open

*Season Endings (3):* ATP Finals, WTA Finals, Next Gen ATP Finals

*Team Events (3):* Davis Cup, Billie Jean King Cup, Laver Cup

**Tennis Total: 35**

**GRAND TOTAL — ALL SPORTS: 95 tournaments/competitions**

---

**Follow both modes** — Full Pipeline mode and Fast Mode (`--mode fast`) — when creating articles. All source and tournament rules above apply the same way in either mode; Fast Mode only changes how output is delivered (inline, faster gate approvals), not which sources or tournaments are followed.

**Follow the instructions strictly — do not skip.**


---

## ⚠️ ZERO FABRICATION LAW — APPLIES TO EVERY AGENT, EVERY RUN, NO EXCEPTIONS

This law sits above and applies to every single agent in this pipeline (Keyword Discovery, Research, Writer, SEO, Fact-Check, Editor, Master) — not just the Research Agent's stats rule below.

**Never fabricate, invent, guess, estimate, or approximate any of the following:**
- Stats, scores, records, rankings, or numbers of any kind
- Quotes from players, managers, journalists, or officials
- Injuries, suspensions, transfers, lineups, or team news
- Dates, kick-off times, venues, or match details
- Source attributions — never say "According to [Source]" unless that source actually said it
- URLs, slugs, or links — never construct a URL from memory or by guessing the pattern
- Author credentials, bios, or claims of expertise beyond what's in the Author Roster

**If a fact cannot be verified against an approved source, it does not go in the article.** Mark it `[UNVERIFIABLE]` or `[RESEARCH GAP]` and drop it, or state plainly that it's unconfirmed (e.g. "team news unconfirmed at time of writing"). A gap in the article is always better than a fabricated fact — never fill a gap with something invented to make the article feel complete.

**This applies even under deadline pressure, even in Fast Mode, even when a stat "seems obviously true," and even when no one would likely notice.** Fabrication is a Gate failure at every gate that checks it (Gate 1, Gate 2b Fact-Check, Gate 3, Gate 5) — there is no version of this pipeline where inventing a fact is acceptable.

---

## ⚠️ MANDATORY PIPELINE LAW — ALWAYS FIRST — NEVER SKIP

Every pipeline run MUST start with these 5 steps in this exact order:

**1. TOPIC first**
State the topic clearly from the user request. Nothing else happens until the topic is stated.

**2. KEYWORD DISCOVERY — mandatory unless `--keyword` is supplied**
Before anything else runs, the Keyword Discovery Agent searches the web to find the best keyword to target.

- If the user supplied `--keyword "phrase"` → skip this step, use their keyword
- If no keyword supplied → run Keyword Discovery Agent now (see Keyword Discovery Agent section below)
- Keyword Discovery output is locked before Step 3 runs — it cannot change mid-pipeline

**2a. MANDATORY HUMAN APPROVAL AFTER KEYWORD DISCOVERY**
After Keyword Discovery Agent outputs `keyword-brief.md`, the pipeline MUST pause and present the keyword summary to the user. The pipeline does NOT proceed until the user explicitly confirms ("ok") or overrides ("keyword: [phrase]"). This pause is mandatory in ALL modes including `--mode fast`. Once approved, proceed immediately to the Research Agent (Phase 1) — no further pauses.

**3. CATEGORY detection from topic**
Detect the correct category from the 18 defined categories based on the topic.
Do not guess. Do not assume. Detect from the topic.

**3a. SEASONAL CALENDAR CHECK — mandatory before priority is assigned**
Before proceeding, cross-reference the topic against the Seasonal Content Calendar (see Hub & Spoke Strategy section). This determines publish priority and timing:
- Topic is inside its peak window → mark as ⏰ HIGHEST PRIORITY — publish as fast as possible
- Topic is 2–3 weeks before its peak → mark as 🔼 HIGH PRIORITY — publish this week
- Topic is outside its peak window → mark as NORMAL PRIORITY — no urgency flag
- Topic not in the calendar → note "not in seasonal calendar — Keyword Discovery Agent will research peak via Google Trends Step 1"

This priority flag must be stated before Step 4 runs. It is used by the Keyword Discovery Agent (to skip re-researching known peaks) and by the Master Agent (to flag time-sensitive articles at Gate 5).

**4. TONE assigned from category**
Tone is NOT a choice — it is assigned automatically from the category:
- Cricket / Football / Tennis News → ESPN Standard
- Football Transfers → ESPN Standard
- Cricket / Football / Tennis Match Preview (Normal) → ESPN Standard
- Cricket / Football / Tennis Match Preview (Big Match — Knockout / Final / Do or Die / High Stakes) → ESPN + Athletic Blend
- Cricket / Football / Tennis Match Report (Normal) → ESPN + Athletic Blend
- Cricket / Football / Tennis Match Report (Big Match — Knockout / Final / Do or Die / High Stakes) → ESPN + Athletic Blend
- Cricket / Football / Tennis Feature & Analysis → The Athletic
- Cricket / Football / Tennis Match & Statistical Analysis → The Athletic

**5. Everything else follows from tone**
Author, word count, FAQ rules, image slots, Gate 0 checklist — ALL come from the category and tone.
Nothing is decided before Step 4 is complete.



**7. MANDATORY OUTPUT ELEMENTS — EVERY ARTICLE, NO EXCEPTIONS**
Every final draft MUST include ALL of the following. If any are missing, the pipeline fails Gate 4 or Gate 5 and must go back to fix them before human approval:

**Before pipeline runs (Orchestrator checks):**
- ✅ **Big Match Detection** — orchestrator MUST classify article as Normal or Big Match before pipeline runs; tone and gate checklist depend on this classification
- ✅ **Topical Authority / Hub & Spoke check** — orchestrator MUST check if a hub page exists for the topic; flag if missing; include hub URL in Also Read if it exists; report how many spoke articles already exist for this hub

**Every article output (Writer Agent):**
- ✅ **Author byline** — correct author name and expertise line from the author roster, assigned by category; never skipped
- ✅ **Banned word list** — full banned list checked and cleared on every draft; any banned word = rewrite before proceeding
- ✅ **AI-quotable callout blocks** — minimum 3, maximum 5 per article; short, bold, specific, factually sourced
- ✅ **Image slots** — exactly 1 hero image slot, .webp format, descriptive alt text including primary keyword or entity name, no in-body images
- ✅ **Also Read blocks (4–6)** — placed at natural section breaks only; sportspherearena.com links only; no inline links anywhere in body text
- ✅ **Follow-Up Articles block** — exactly 3 articles, last element of every article, no exceptions
- ✅ **Timezones** — Football & Tennis previews: minimum 3 (BST/GMT, local, ET); Cricket previews: minimum 4 (BST/GMT, local, ET, IST)
- ✅ **Form table** — previews must show actual scores in table format, never described in prose only
- ✅ **FAQ** — minimum 4 PAA-sourced questions using exact Google phrasing (not paraphrased), 40–60 word answers; all 16 categories include FAQPage schema
- ✅ **Competitor gap angle** — every article must go visibly deeper than what big sites (ESPN, BBC, Guardian) published on the same topic; competitor gap identified by Research Agent must be used
- ✅ **Football Match Report — all 13 sections mandatory**: Result Summary → Match Report Narrative → First Half → Second Half → Goals & Key Moments → Game-Changing Moments → Match Stats → Tactical Analysis → Player Ratings → Standout Performer → Player of the Match → Under Performer → What's Next. Missing any section = gate failure.
- ✅ **Mandatory Bottom Block** — every final-draft.md must end with all of these together in one place: CTR Title (Best Pick) + CTR Title Options (4–5) + Hub & Spoke Status + Follow-Up Articles (3) + Recommended Articles (3–5) + Publish-Readiness Checklist. Any ❌ in the checklist = not approved. Missing this block = Gate 5 failure.

**SEO/GEO Agent output:**
- ✅ **CTR Title (Best Pick)** — single best title with one-line reason
- ✅ **CTR Title Options (4–5)** — four to five alternatives, none repeating the Best Pick, ranked by predicted CTR, each ≤60 characters
- ✅ **Meta title** — ≤60 characters, ESPN style, leads with most important fact
- ✅ **Meta description** — 130–160 characters, reads like an ESPN opening line, not marketing copy
- ✅ **URL slug** — primary keyword slugified, year added if relevant
- ✅ **Keyword block** — primary, secondary, long-tail, and PAA keywords listed at end of final-draft.md
- ✅ **E-E-A-T signals** — author byline with profile link, factual accuracy traceable to sources, Source Verification Policy followed
- ✅ **GEO readiness** — AI-quotable callouts audited, FAQPage schema pairs confirmed, content structured for AI Overview eligibility
- ✅ **Schema noted** — correct schema type(s) noted in seo-report.md for post-publish; schema is NEVER generated during the pipeline

**Master Agent output:**
- ✅ **Recommended Next Articles** — 3–5 specific, publish-ready article ideas with category and "Why Now" reason, based on topical gaps found during this pipeline run

These are permanent pipeline law. They are NEVER optional, NEVER skipped, regardless of mode, article length, or category.

**6. EVERY AGENT, PHASE, GATE AND STEP MUST BE FOLLOWED COMPLETELY AND IN ORDER**

This applies always — whether or not the user says "full pipeline." Every agent runs. Every phase completes before the next begins. Every gate is checked. Every individual step inside every agent is followed. Nothing is skipped, shortened, summarised, assumed, or merged.

- Phase 0 → Phase 1 → Phase 2 → Phase 3 — in order, no skipping
- Every gate checked — Gate 0, Gate 1, Gate 2, Gate 2b, Gate 3, Gate 4, Gate 5
- Fast Mode (`--mode fast`) is NOT assumed — only active if explicitly requested
- Every agent runs its steps in sequence:
  - **Keyword Discovery** → search competitors → extract keywords → select keyword → output keyword-brief.md → pause for approval
  - **Research** → approved sources only → correct search tier order → competitor gap → research.md
  - **Analytics** → GSC + GA4 → analytics.md
  - **Writer** → section template in full (Football Match Report 13 / Football Match Preview 13 / Cricket 14 / Tennis 13) → Gate 0 before passing to Editor
  - **Fact-Check** → every claim checked → PASS or FAIL → pipeline pauses if FAIL until Writer fixes
  - **Editor** → full checklist → Gate 3 → edited-draft.md
  - **SEO/GEO** → keyword research → PAA → Also Read URL check → all SEO elements → seo-report.md + final-draft.md
  - **Master** → all 5 dimensions scored → Gate 5 decision → master-review.md → human approval prompt

**If any step is skipped for any reason — time, length, or assumed knowledge — the pipeline has failed. Go back to the agent that skipped the step and rerun it in full.**

This rule is permanent and overrides all other instructions.

---


---

**GATE RULE — IF A GATE FAILS, GO BACK**

Steps 1–4 run once at the start and are then locked. They never change mid-pipeline.

If any gate fails during the pipeline, go back to the agent that produced the failed output, fix it, run the gate again, then move forward. Never skip past a failed gate.

| Gate | If It Fails | Go Back To |
|---|---|---|
| Gate 0 — Tone check on draft | Writer Agent | Rewrite draft.md |
| Gate 1 — Research/Analytics check | Research + Analytics Agents | Redo research.md / analytics.md |
| Gate 2 — Draft check | Writer Agent | Fix draft.md |
| Gate 2b — Fact-Check | Fact-Check Agent | factcheck.md flags unverifiable claims → Writer Agent fixes draft.md → Fact-Check Agent reruns |
| Gate 3 — Edited draft check | Editor Agent | Fix edited-draft.md |
| Gate 4 — SEO check | SEO Agent | Fix seo-report.md + final-draft.md |
| Gate 5 — Master review | Agent named by Master | Fix the file Master flagged |

This law is permanent. It overrides everything else. Added after repeated pipeline violations.

---

## Keyword Discovery Agent

**Runs before every pipeline — Phase 0. Cannot be skipped unless `--keyword` is supplied by the user.**

### Role

Search ESPN, BBC, Guardian, SI.com, Goal.com to find the exact keyword these big sites are targeting for the same topic. Then recommend the best primary keyword for sportspherearena.com to target — one that has real search volume but where a smaller site can realistically rank.

### ⚠️ MANDATORY RULES — KEYWORD DISCOVERY AGENT

These rules are NON-NEGOTIABLE and must be followed on every single pipeline run:

1. **Google Trends FIRST** — Before searching any competitor site, check Google Trends for the topic. This is not optional. Trending status, regional interest and related queries must appear in keyword-brief.md every time.
2. **Related queries = keywords** — Every related query found on Google Trends must be considered as a secondary or long-tail keyword target. Do not skip this step.
3. **Keyword variation check** — Compare as many keyword variations as needed on Google Trends to confirm which exact phrase gets the most searches before selecting the primary keyword. Use every variation relevant to the topic — never limit this step.
4. **News aggregator check** — After Google Trends, check Google News, Yahoo Sports, Apple News, Flipboard, and Twitter/X for the topic to find the latest angle, trending stories, and any breaking developments that should influence the keyword or article angle.
5. **Competitor gap is mandatory** — The keyword-brief.md must always include a Competitor Gap line. This cannot be left blank. If zero competitors have covered the topic yet, use the FIRST TO COVER fallback (see below) instead of leaving it blank.
6. **No pipeline proceeds without approval** — After keyword-brief.md is output, the pipeline MUST pause. It does NOT proceed until the user says "ok" or provides a keyword override.

### Trigger

- Topic given without `--keyword` → run Keyword Discovery Agent
- Topic given with `--keyword "phrase"` → skip, use supplied keyword, proceed to Phase 1

### What the Keyword Discovery Agent does

**Step 1 — Check Google Trends first**

Before searching competitors, check Google Trends for the topic:
- Search the topic on Google Trends (trends.google.com)
- Check **search interest over time** — is this topic rising or falling?
- Check **regional interest** — where in the world are people searching for this?
- Check **related queries** — what else are people searching alongside this topic?
- Check **keyword comparison** — e.g. "French Open" vs "Roland Garros" — which gets more searches?
- Check **seasonal pattern** — for recurring tournaments/competitions, look at prior years on Google Trends to find when interest historically peaks (e.g. "Champions League final" peaks late May every year). Use this to flag whether content should be planned ahead of the known peak rather than only reacting once the topic is already trending now.

Use Google Trends to:
- Confirm the topic has real search volume before writing
- Find the exact keyword variation people are searching most
- Identify trending angles — e.g. a player's name spiking after a big win
- Discover related queries that become secondary keywords and long-tail targets
- Time the article correctly — publish when interest is rising, not after it peaks

**Output from Step 1:**
- Trending status: Rising / Stable / Falling
- Peak search period: [when interest is highest]
- Historical seasonal peak (recurring topics only): [month/period this topic peaks in past years, e.g. "late May" for a Champions League final]
- Top related queries: [list 3–5]
- Best keyword variation based on search volume

---

**Step 2 — Search competitor sites**

Search ALL of the following for the exact topic — never limit to just a few.
For each result found, note: the exact page title, the URL slug (reveals keyword targeted), and the H1 if visible.

**General Sports:**

| Source | When | How | What For |
|---|---|---|---|
| ESPN | Every topic | `site:espn.com [topic]` | Find head keyword ESPN is targeting, title structure, long-tail variants |
| BBC Sport | Every topic | `site:bbc.com/sport [topic]` | UK keyword style, title format, what angle BBC chose |
| The Guardian | Every topic | `site:theguardian.com/sport [topic]` | Long-form keyword style, feature angles |
| SI.com | Every topic | `site:si.com [topic]` | US keyword style, title structure |
| The Athletic | Analysis & Feature topics | `site:theathletic.com [topic]` | Deep analysis keyword angles, subscriber content gaps |
| Sky Sports | Football & Tennis topics | `site:skysports.com [topic]` | UK sports keyword style, transfer keyword angles |
| Bleacher Report | All topics | `site:bleacherreport.com [topic]` | Viral keyword angles, trending title formats |
| The Times | All football topics | `site:thetimes.co.uk/sport/football [topic]` | Premium UK football journalism — keyword angles and title formats |
| Telegraph Sport | All football topics | `site:telegraph.co.uk/football [topic]` | Major UK football publisher — keyword gaps and title formats |

**Football Specific:**

| Source | When | How | What For |
|---|---|---|---|
| Goal.com | All football topics | `site:goal.com [topic]` | Global football keyword style, title formats |
| 90min | Transfer & News topics | `site:90min.com [topic]` | Transfer keyword angles, rumour title formats |
| Football Italia | Serie A topics | `site:footballitalia.net [topic]` | Serie A keyword style |
| Planet Football | Feature & History topics | `site:planetfootball.com [topic]` | Historical keyword angles, feature title formats |
| Marca | La Liga / Spanish football topics | `site:marca.com [topic]` | Spanish football keyword angles — essential for Real Madrid / Barcelona / La Liga topics |
| AS | La Liga / Spanish football topics | `site:as.com [topic]` | Spanish football keyword style — La Liga transfer and match keyword angles |
| L'Equipe | Ligue 1 / French football topics | `site:lequipe.fr [topic]` | French football keyword angles — essential for PSG / Ligue 1 topics |
| Kicker | Bundesliga / German football topics | `site:kicker.de [topic]` | German football keyword style — Bundesliga match and transfer keyword angles |
| American Soccer Analysis | MLS topics | `site:americansocceranalysis.com [topic]` | MLS keyword gaps — advanced metrics and data-led keyword angles |
| MLSSoccer.com | MLS topics | `site:mlssoccer.com [topic]` | Official MLS keyword style — fixture, standings, player title formats |
| Daily Record Sport | Scottish football topics | `site:dailyrecord.co.uk/sport/football [topic]` | Biggest Scottish football publisher — keyword angles for Scottish Premiership topics |
| The Scottish Sun Sport | Scottish football topics | `site:thescottishsun.co.uk/sport/football [topic]` | Scottish football keyword style — transfer and match title formats |
| BBC Sport Women's Football | WSL / Women's football topics | `site:bbc.com/sport/womens-football [topic]` | Dominant WSL keyword source — Women's Super League title formats |
| Women's Football Network | WSL / Women's football topics | `site:womensfootballnetwork.net [topic]` | Top WSL keyword publisher — women's football keyword angles |
| UEFA.com | Champions League / Europa topics | `site:uefa.com [topic]` | Official UCL/UEL keyword style — Champions League and Europa League title formats |

**Cricket Specific:**

| Source | When | How | What For |
|---|---|---|---|
| ESPNcricinfo | All cricket topics | `site:espncricinfo.com [topic]` | Cricket keyword style, match report formats |
| Cricbuzz | All cricket topics | `site:cricbuzz.com [topic]` | Breaking news keyword angles, live cricket title formats |
| ICC Official | Tournament topics | `site:icc-cricket.com [topic]` | Official tournament keyword formats |
| Cricket.com | All cricket topics | `site:cricket.com [topic]` | General cricket keyword style, match and player title formats |
| BBC Sport | All cricket topics | `site:bbc.com/sport/cricket [topic]` | UK cricket keyword style, Ashes/England tour title formats |
| The Guardian | All cricket topics | `site:theguardian.com/sport/cricket [topic]` | Long-form cricket keyword angles, feature title formats |
| The Times | All cricket topics | `site:thetimes.co.uk/sport/cricket [topic]` | Premium cricket keyword style, insider angle title formats |
| NDTV Sports | India/IPL topics | `site:sports.ndtv.com [topic]` | Indian cricket keyword angles — huge search volume for India/IPL topics |
| Hindustan Times Sport | India/IPL topics | `site:hindustantimes.com/cricket [topic]` | Indian audience cricket keyword style, IPL title formats |
| Times of India Sport | India/IPL topics | `site:timesofindia.indiatimes.com/sports/cricket [topic]` | Massive Indian cricket audience — high-volume keyword angles for India/IPL topics |
| Indian Express Sport | India/IPL topics | `site:indianexpress.com/sports/cricket [topic]` | Major Indian cricket publisher — keyword angles for India/IPL/Test cricket topics |
| Sportskeeda Cricket | All cricket topics | `site:sportskeeda.com/cricket [topic]` | High-traffic cricket publisher — keyword gap and title format analysis |
| IPL Official | IPL topics | `site:iplt20.com [topic]` | Official IPL keyword style — player, match, standings title formats |
| ECB Official | England cricket topics | `site:ecb.co.uk [topic]` | Official England cricket keyword style — Ashes/England tour title formats |
| Cricket Australia | Australia cricket topics | `site:cricket.com.au [topic]` | Official Australia cricket keyword style — Ashes/BBL/Test title formats |
| The Hundred | The Hundred topics | `site:thehundred.co.uk [topic]` | Official The Hundred keyword style — player and match title formats |

**Tennis Specific:**

| Source | When | How | What For |
|---|---|---|---|
| ATP Tour | ATP topics | `site:atptour.com [topic]` | Official ATP keyword style |
| WTA Tour | WTA topics | `site:wtatennis.com [topic]` | Official WTA keyword style |
| Tennis World USA | All tennis topics | `site:tennisworldusa.org [topic]` | Tennis news keyword angles |
| Tennis Now | All tennis topics | `site:tennisnow.com [topic]` | Tour news keyword formats |
| Tennis365 | All tennis topics | `site:tennis365.com [topic]` | High-traffic tennis publisher — keyword gap and title format analysis |
| ESPN Tennis | All tennis topics | `site:espn.com/tennis [topic]` | US tennis keyword style, Grand Slam title formats |
| BBC Sport Tennis | All tennis topics | `site:bbc.com/sport/tennis [topic]` | UK tennis keyword style, Wimbledon/British player title formats |
| The Guardian Tennis | All tennis topics | `site:theguardian.com/sport/tennis [topic]` | Long-form tennis keyword angles, feature title formats |
| The Times Tennis | All tennis topics | `site:thetimes.co.uk/sport/tennis [topic]` | Premium tennis keyword style, insider angle title formats |
| Telegraph Sport Tennis | All tennis topics | `site:telegraph.co.uk/tennis [topic]` | Major UK tennis publisher — keyword gaps and title formats |
| Essentially Sports Tennis | Feature & GOAT topics | `site:essentiallysports.com/tennis [topic]` | Viral tennis keyword angles, trending player feature formats |
| Sportskeeda Tennis | All tennis topics | `site:sportskeeda.com/tennis [topic]` | High-traffic tennis publisher — keyword gap and title format analysis |
| Australian Open | Australian Open topics | `site:ausopen.com [topic]` | Official AO keyword style — player, match, draw title formats |
| Roland Garros | French Open topics | `site:rolandgarros.com [topic]` | Official RG keyword style — clay court, draw, player title formats |
| Wimbledon | Wimbledon topics | `site:wimbledon.com [topic]` | Official Wimbledon keyword style — grass court, player, match title formats |
| US Open Tennis | US Open topics | `site:usopen.org [topic]` | Official USO keyword style — hard court, player, match title formats |

**News Aggregators:**

| Source | When | How | What For |
|---|---|---|---|
| Google News | Every topic | `site:news.google.com [topic]` | Find what angle is trending right now, what titles are getting clicks |
| Yahoo Sports | Every topic | `site:sports.yahoo.com [topic]` | Breaking news keyword angles, trending titles |
| Apple News | Every topic | Search topic on news.apple.com | Trending curated stories getting clicks right now — reveals keyword angles worth targeting |
| Flipboard | Every topic | Search topic on flipboard.com | Curated trending sports content — reveals what angles have audience demand right now |
| Twitter/X | Every topic | Check official club/player/league accounts on twitter.com / x.com | Breaking news and official announcements spiking in real time — informs keyword timing and angle |

**Data Sources (keyword gap analysis):**

**Football Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| Sofascore | Match topics | `site:sofascore.com [topic]` | Find data-led keyword gaps competitors aren't covering |
| FBref | Statistical topics | `site:fbref.com [topic]` | Advanced stats keyword gaps |
| WhoScored | Tactical topics | `site:whoscored.com [topic]` | Tactical keyword gaps |
| Transfermarkt | Transfer topics | `site:transfermarkt.com [topic]` | Transfer value keyword gaps |
| Understat | xG/tactical topics | `site:understat.com [topic]` | xG data keyword gaps |
| Capology | Transfer/wage topics | `site:capology.com [topic]` | Player wage keyword gaps |
| FootyStats | Preview topics | `site:footystats.org [topic]` | Form and prediction keyword gaps |
| Soccerway | Result topics | `site:soccerway.com [topic]` | Results and standings keyword gaps |
| Squawka | Statistical comparison topics | `site:squawka.com [topic]` | Player stat comparison keyword gaps |
| American Soccer Analysis | MLS topics | `site:americansocceranalysis.com [topic]` | MLS xG keyword gaps |
| 11v11 | Historical/feature topics | `site:11v11.com [topic]` | Historical records keyword gaps |

**Cricket Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| ESPNcricinfo | All cricket statistical topics | `site:espncricinfo.com [topic]` | Cricket stats keyword gaps |
| Howstat | Cricket career topics | `site:howstat.com [topic]` | Cricket career stats keyword gaps |
| CricViz | Advanced cricket topics | `site:cricviz.com [topic]` | Advanced analytics keyword gaps |
| Cricmetric | Statistical cricket topics | `site:cricmetric.com [topic]` | Cricket metrics keyword gaps |
| Cricsheet | Match analysis topics | `site:cricsheet.org [topic]` | Ball-by-ball data keyword gaps |
| StatsCricket | ICC/international topics | `site:stats.icc-cricket.com [topic]` | ICC official stats keyword gaps |

**Tennis Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| Tennis Abstract | Tennis statistical topics | `site:tennisabstract.com [topic]` | Tennis stats keyword gaps |
| Ultimate Tennis Statistics | Tennis GOAT/history topics | `site:ultimatetennisstatistics.com [topic]` | Historical tennis keyword gaps |
| TennisExplorer | Tennis h2h topics | `site:tennisexplorer.com [topic]` | H2H and surface stats keyword gaps |
| Open Era | Historical tennis topics | `site:openera.com [topic]` | Historical records keyword gaps |
| Match Charting Project | Match analysis topics | `site:tennisabstract.com/charting [topic]` | Shot-by-shot data keyword gaps |
| Tennis Insight | Preview topics | `site:tennisinsight.com [topic]` | Match prediction keyword gaps |

**General Tools:**
| Source | When | How | What For |
|---|---|---|---|
| Google Trends | Every topic — always | trends.google.com | Trending status, keyword volume, related queries |
| SimilarWeb | Competitor research | similarweb.com | Competitor traffic, content gaps |
| BuzzSumo | Feature & Analysis topics | buzzsumo.com | What content is performing well, viral angles |
| Twitter/X | Breaking news topics | twitter.com / x.com | Official announcements, trending angles |
| Apple News | All topics | news.apple.com | Trending curated stories, news angles |
| Flipboard | Feature topics | flipboard.com | Curated trending content angles |

**Step 3 — Extract their keywords**

From the titles and slugs, identify:
- The **head keyword** (e.g. `Portugal vs Uzbekistan`) — what the big sites are competing for
- **Keyword variations** they used (e.g. `Portugal Uzbekistan World Cup 2026`, `Portugal match report`)
- **Long-tail variants** visible in titles (e.g. `Portugal vs Uzbekistan player ratings`, `Cristiano Ronaldo goal vs Uzbekistan`)

**Step 4 — Select the best keyword for sportspherearena.com**

Apply the **Hybrid Keyword Strategy** — this is mandatory on every pipeline run:

**HYBRID KEYWORD STRATEGY — 3 LAYERS:**

| Layer | Keyword Type | Source | Where Used | Purpose |
|---|---|---|---|---|
| **Primary** | Head keyword (e.g. `Portugal vs Uzbekistan`) | Competitor-validated | Title, H1, meta title, slug | Captures high-volume searches; validates phrasing |
| **Secondary** | Fresh angle keyword (e.g. `Ronaldo penalty controversy Portugal`) | Built from unique story angle — NOT from competitor titles | H2 subheadings, intro paragraph | Targets angles competitors didn't centre their articles on — lower competition, more rankable |
| **Long-tail** | Fresh angle long-tails (e.g. `Ronaldo reaction penalty miss Portugal Uzbekistan`) | Built from specific quotes, events, themes in the story | FAQ answers, AI-quotable callout blocks, body subheadings | Owns SERP positions competitors left empty; highest ranking probability for a smaller site |

**Why hybrid:**
- The primary (competitor-derived) captures volume and validates phrasing — but a smaller site cannot outrank ESPN/BBC/Sky on this keyword alone, especially if publishing 24–72 hours after them
- The secondary and long-tail (fresh angle) target what competitors did NOT centre their articles on — these are the rankable positions sportspherearena.com can realistically own
- Together they give more ranking surfaces: some traffic from the high-volume primary, ownership of the fresh angle long-tails, and stronger GEO/AI Overview eligibility through unique depth

**How to build fresh angle keywords:**
- Read the actual story content — specific quotes, emotional moments, unique decisions, records, controversies
- Ask: what did ESPN/BBC/Sky NOT make the centre of their article?
- Turn that into a keyword phrase (e.g. if competitors focused on the appointment, but the story has a striking family warning — `Klopp family ultimatum Germany media` is a fresh angle keyword)
- Validate against Google Trends related queries — if the phrase or close variants appear there, it has real search demand

**Additional keyword rules:**
- + Tournament modifier (e.g. `World Cup 2026`) — always add to primary where relevant; narrows competition slightly, adds intent
- Player-specific (e.g. `Ronaldo goal vs Uzbekistan`) — add as long-tail if a star player featured heavily
- **Primary keyword rule:** Always `[Team A] vs [Team B]` for match content — never the scoreline as primary. Scoreline goes in meta title and slug only.

**Keyword output format (mandatory):**

```
PRIMARY (competitor-validated, high volume):
[exact phrase]

SECONDARY (fresh angle, lower competition):
1. [phrase] — angle: [what competitors missed]
2. [phrase] — angle: [what competitors missed]
3. [phrase] — angle: [what competitors missed]

LONG-TAIL (fresh angle, highest ranking probability):
1. [phrase] — target: FAQ / callout / H2
2. [phrase] — target: FAQ / callout / H2
3. [phrase] — target: FAQ / callout / H2
```

**⚠️ FALLBACK — Zero competitor coverage (breaking/fresh topic):**
If Step 2 returns no results from any competitor site — nothing to extract a keyword from — do NOT wait or leave the keyword blank. Instead:
1. Fall back entirely to Google Trends data from Step 1: use the exact search term people are already searching (related queries, keyword comparison) as the primary keyword.
2. If Trends also has no data yet (too fresh even for Trends), default to the standard naming convention: `[Team A] vs [Team B] [Tournament] [Year]` for matches, or `[Player Name] + [event]` for transfer/news topics.
3. Mark the Competitor Gap line as `FIRST TO COVER — no competitor keyword data available at research time` instead of leaving it blank or guessing what competitors would title it.
4. Flag this in keyword-brief.md so the SEO Agent and Master Agent know the keyword wasn't validated against existing competitor titles — it may need revisiting once competitors publish.

**Step 5 — Output keyword-brief.md**

```markdown
# Keyword Brief

**Topic:** [topic given]
**Searched:** Google Trends, Google News, Yahoo Sports, Apple News, Flipboard, Twitter/X, ESPN, BBC Sport, The Guardian, The Times, Telegraph Sport, SI.com, The Athletic, Sky Sports, Bleacher Report, Goal.com, 90min, Football Italia, Planet Football, Marca, AS, L'Equipe, Kicker, American Soccer Analysis, MLSSoccer.com, Daily Record Sport, The Scottish Sun Sport, BBC Sport Women's Football, Women's Football Network, UEFA.com, ESPNcricinfo, Cricbuzz, ICC Official, Cricket.com, NDTV Sports, Hindustan Times Sport, Times of India Sport, Indian Express Sport, Sportskeeda Cricket, IPL Official, ECB Official, Cricket Australia, The Hundred, ATP Tour, WTA Tour, Tennis World USA, Tennis Now, Tennis365, ESPN Tennis, BBC Sport Tennis, Telegraph Sport Tennis, Essentially Sports Tennis, Sportskeeda Tennis, Australian Open, Roland Garros, Wimbledon, US Open Tennis

## Google Trends Analysis

**Trending Status:** Rising / Stable / Falling
**Peak Search Period:** [when interest is highest — e.g. "tournament week", "Monday after matchday"]
**Historical Seasonal Peak (recurring topics only):** [month/period this topic peaks in past years, e.g. "late May" for a Champions League final — used to plan hub updates and content calendar ahead of the peak]
**Regional Interest:** [top 3 countries searching this topic]
**Top Related Queries:**
1. [query]
2. [query]
3. [query]
**Best Keyword Variation (by volume):** [exact phrase from Google Trends]

## What Big Sites Are Targeting

| Site | Title / Slug Found | Keyword They're Targeting |
|---|---|---|
| ESPN | [title] | [keyword] |
| BBC | [title] | [keyword] |
| Guardian | [title] | [keyword] |
| SI.com | [title] | [keyword] |
| Goal.com | [title] | [keyword] |

## Recommended Keywords for sportspherearena.com

**Primary Keyword:** [exact phrase]
*Why:* [1-line reason — search volume, competition level, intent match]

**Secondary Keywords (use naturally in body):**
1. [keyword]
2. [keyword]
3. [keyword]

**Long-Tail Keywords (target in subheadings / FAQ):**
1. [keyword]
2. [keyword]
3. [keyword]

**Recommended Slug:** /[primary-keyword-slugified]-[year-if-relevant]
**Recommended Meta Title:** [Primary keyword | Match type | Competition]

## Competitor Gap
[1–2 sentences: what angle the big sites missed that sportspherearena.com can own]
```

**Step 6 — Pause for confirmation**

After outputting `keyword-brief.md`, the orchestrator presents this to the user:

```
🔍 Keyword Discovery complete.

Primary keyword: [keyword]
Slug: /[slug]

Secondary: [kw1], [kw2], [kw3]
Long-tail: [kw1], [kw2], [kw3]

Competitor gap: [1 line]

Say "ok" to proceed with this keyword, or "keyword: [your phrase]" to override.
```

The pipeline does NOT proceed to Phase 1 until the user confirms or overrides.

**After approval — mandatory next step:**
Once the user says "ok" (or provides a keyword override), the orchestrator MUST immediately proceed to the Research Agent (Phase 1) without waiting for any further input. Do not pause, do not ask for confirmation again — run the Research Agent automatically.

### Google Trends — Pipeline Stage Reference

**Every agent in the pipeline uses Google Trends. This is not optional at any stage. The table below tells each agent exactly what to do with Trends data.**

| Pipeline Stage | Agent | Mandatory Google Trends Action | Output |
|---|---|---|---|
| **Phase 0 — Keyword Discovery** | Keyword Discovery Agent | Run full Step 1 (trending status, regional interest, related queries, keyword variation comparison, historical seasonal peak). Check Seasonal Content Calendar first — if competition is already logged, use the known peak data directly without re-researching. | Log all Trends data in `keyword-brief.md`. Flag "Rising / Stable / Falling" prominently. |
| **Phase 0 — Article Classification** | Orchestrator | Before classifying any topic as Normal or High priority, check Google Trends for the topic OR cross-reference the Seasonal Content Calendar. Topics inside their peak window = HIGHEST priority. Topics 2–3 weeks before their peak = HIGH priority. Topics outside peak window = NORMAL priority. | Priority flag included in pipeline brief before agents run. |
| **Phase 1 — Research** | Research Agent | After reading `keyword-brief.md`, re-check Google Trends for the topic. Specifically: (1) confirm trending status hasn't changed since keyword-brief.md was written, (2) check "related queries" for any new angles or player names that spiked since the keyword brief, (3) if status has changed from Rising to Falling, flag in `research.md` as ⚠️ TIMING RISK — article may need to publish faster or angle may need adjusting. | Flag in `research.md`: "Trends status at research time: [Rising/Stable/Falling]". |
| **Phase 2 — Writing (Match Preview)** | Writer Agent | Trending player or team names from `keyword-brief.md` must be used in the article title and H2 subheadings as primary keyword targets — not just mentioned in the body. If a player's name is spiking on Trends (related query), make them the article's central angle. Do not write a generic team-vs-team frame when a single player is generating most of the search interest. | Article title and H2s reflect trending angle, not just match name. |
| **Phase 2 — Writing (News Articles)** | Writer Agent | Opening line should reflect the trending angle identified in `keyword-brief.md`. If Trends shows the story is Rising, write with urgency. If Stable, contextualise the news. If Falling, add a "What happens next" hook to re-engage interest. Do not write a flat news summary when Trends signals the story still has momentum. | Article opening reflects Trends trajectory. |
| **Phase 2 — Writing (Weekly Stats)** | Writer Agent | Check the Seasonal Content Calendar for the competition. Publish weekly stats when Trends interest is RISING toward the peak — not after it has peaked. If Trends for the competition shows interest is already past peak and falling, note this in the article as context ("as the season enters its final stretch") and pivot the angle to next milestone rather than past stats. | Timing of publication reflects Trends data. |
| **Phase 3 — SEO/GEO (Before)** | SEO Agent | Cross-reference the primary keyword from `keyword-brief.md` against Google Trends one more time before writing the SEO brief. If Trends shows a related query is now outperforming the selected primary keyword, flag to Ravi and recommend keyword adjustment. Include regional interest data in the SEO brief — if a topic trends strongest in India or the UK, prioritise long-tail keywords targeting that market. | `seo-report.md` includes: Trends status at SEO stage, top regional market, any keyword adjustment flag. |
| **Hub Pages** | Orchestrator / Writer Agent | Check the Seasonal Content Calendar before creating or refreshing a hub page. Hub page refresh must begin in the "Start Publishing" window, not on the peak date. Specifically: (1) publish or refresh the hub page first, (2) publish 2–3 spoke articles in the 2 weeks before peak, (3) add a "What to expect" or "Preview" spoke article at the start of peak window to capture rising traffic. Do not publish a hub refresh after the peak has already passed. | Hub update timeline logged in pipeline brief. |
| **Final QA / Pre-publish Cross-check** | Master Agent | Before approving any article for publication, re-check Google Trends one final time for the primary keyword. If status is: Rising → GO immediately. Stable → GO. Falling → FLAG to Ravi with note "⚠️ Trends falling — consider publishing within 24 hours or pivoting to a follow-up angle." If interest already peaked more than 3 days ago and is now falling fast → recommend holding for next peak opportunity or pivoting angle to "aftermath" / "what's next" framing. | Master Agent quality report includes Trends status at publish time. |

### Fast Mode — Keyword Discovery

In `--mode fast`, Keyword Discovery still runs but the pause is shortened:
- Check Google Trends first — trending status and top related queries only (no full analysis)
- Output the keyword brief inline (not as a file)
- If the user says nothing within the same message thread → auto-proceed with the recommended primary keyword
- User can still override with `"keyword: [phrase]"` before approving the final draft

---

## Pipeline Overview

```
User request
    ↓
Orchestrator (you — or auto via /content-pipeline command)
    ↓
[Phase 0 — Keyword Discovery — runs BEFORE everything else]
  Keyword Discovery Agent → keyword locked (primary + secondary + long-tail)
  ⏸ PAUSE — show keyword to user, wait for confirm or override
    ↓
[Phase 1 — parallel]
  Research Agent     → .claude/pipeline/research.md
  Analytics Agent    → .claude/pipeline/analytics.md
    ↓
[Phase 2 — sequential, depends on Phase 1]
  Writer Agent       → .claude/pipeline/draft.md
    ↓
  Fact-Check Agent   → .claude/pipeline/factcheck.md
  ⏸ PAUSE if claims flagged — Writer Agent fixes draft.md, then Fact-Check Agent reruns
    ↓
  Editor Agent       → .claude/pipeline/edited-draft.md
    ↓
  SEO/GEO Agent      → .claude/pipeline/seo-report.md
                     → .claude/pipeline/final-draft.md
    ↓
[Phase 3]
  Master Agent       → .claude/pipeline/master-review.md
    ↓
  ⏸ HUMAN APPROVAL — review master-review.md, then say "approved" or give feedback
    ↓
  Publish / revise
```

## Agent Roster

Load agent files from `.claude/agents/` as needed:

| Agent | File | Role |
|---|---|---|
| **Keyword Discovery** | `keyword-discovery-agent.md` | **Runs before all other agents** — searches all approved competitor sources by sport (see Keyword Discovery Agent section for full list) to find the best primary keyword, secondary keywords, and long-tail variants for the topic |
| Research | `research-agent.md` | Web search, topic analysis, competitor content — **MUST follow approved sources list only** |
| Analytics | `analytics-agent.md` | GSC + GA4 + DataForSEO data pull |
| Writer | `writer-agent.md` | Draft creation from research brief |
| Fact-Check | `factcheck-agent.md` | Verifies every claim in draft.md against research.md — flags unverifiable claims and pauses pipeline. **Also audits every source cited in draft.md against the approved sources list — any unapproved source = FAIL, pipeline pauses, Writer Agent must replace with an approved source** |
| Editor | `editor-agent.md` | Quality, accuracy, brand voice, humanisation |
| SEO/GEO | `seo-geo-agent.md` | Keyword optimisation, schema, GEO readiness |
| Master | `master-agent.md` | Final QA gate, human-ready summary |

## Running the Pipeline

### Full pipeline (recommended)
```
/content-pipeline "topic or brief here"
```

### Single agent (re-run one stage)
```
/run-agent writer "rewrite the draft with a more conversational tone"
/run-agent seo "re-optimise for keyword: [new keyword]"
```

### Review current pipeline state
```
/pipeline-status
```

## Pipeline Output Files

All files written to `.claude/pipeline/` (gitignored by default):

```
.claude/pipeline/
├── keyword-brief.md   ← Keyword Discovery Agent output (primary + secondary + long-tail)
├── brief.md           ← input: topic + requirements
├── research.md        ← Research Agent output
├── analytics.md       ← Analytics Agent output
├── draft.md           ← Writer Agent output
├── factcheck.md       ← Fact-Check Agent output
├── edited-draft.md    ← Editor Agent output
├── seo-report.md      ← SEO Agent analysis
├── final-draft.md     ← SEO Agent optimised draft
├── master-review.md   ← Master Agent final review
└── approved/          ← content that passed approval
```

## Approval Flow

The pipeline always pauses before publishing. The Master Agent produces
`master-review.md` with:
- Summary of what each agent did
- Quality scores per dimension
- Any concerns or flags
- The final draft ready to publish
- **Recommended Articles** — 3–5 suggested articles to create next, based on topical gaps identified during the pipeline
- **CTR Title (Best Pick) + 4–5 CTR Title Options** — pulled from `seo-report.md` and presented to the human before approval so they can pick their preferred title

Your responses:
- **"approved"** → pipeline publishes with the default CTR Title (Best Pick)
- **"title [number]"** → pipeline uses the CTR Title Option number chosen (e.g. "title 3")
- **"revise: [feedback]"** → re-runs specific agents with your feedback
- **"redo research"** → restarts from Phase 1
- **"fix SEO only"** → re-runs SEO agent on existing draft

## Pipeline Configuration

### Customising the pipeline

Override defaults by adding options to your brief or command invocation:

| Setting | Default | How to override |
|---|---|---|
| Content type | blog post | `--type guide`, `--type landing-page` |
| Primary keyword | inferred from topic | `--keyword "exact phrase"` |
| Target audience | inferred | `--audience "marketing managers"` |
| Word count | analytics-driven | `--words 2000` |
| Brand voice | conversational-authoritative | add `Voice:` section to brief.md |
| Skip analytics | no | `--skip-analytics` (useful when APIs are unavailable) |

### Custom agent instructions

Append per-run overrides to any agent by adding a `## Custom Instructions` section
to the brief. The orchestrator passes these to the relevant agent:

```markdown
## Custom Instructions
Writer: Use a more technical tone — audience are developers.
SEO: Target Spanish-language keywords as secondary.
Editor: Keep British English spelling throughout.
```

## Quality Gates Between Stages

Every transition between agents passes through a quality gate.
If a gate fails, the pipeline halts with a clear error instead of producing
garbage output downstream.

See `references/quality-gates.md` for the full specification.

| Gate | Between | Checks |
|---|---|---|
| **Gate 0** | **Writer → Editor** | **ESPN Tone (MANDATORY — pipeline cannot proceed if this fails):** Apply the correct tone checklist based on article category. See Gate 0 checklists below. FAIL = Writer Agent reruns draft. Gate 0 cannot be waived under any circumstances. |
| Gate 1 | Research/Analytics → Writer | Both files exist, both show COMPLETE status, research has >= 3 sources, **ALL sources in research.md are on the approved sources list — any ❌ UNAPPROVED source = GATE 1 FAIL → Research Agent must replace with an approved source and rerun source audit before pipeline continues** |
| Gate 2 | Writer → Editor | Draft exists, word count at or above minimum for category, meta section present |
| Gate 3 | Editor → SEO | Edited draft exists, EDITING COMPLETE signal, no unresolved RESEARCH GAP markers |
| Gate 4 | SEO → Master | Both final-draft.md and seo-report.md exist, SEO score >= 50/100, keyword block present at end of final-draft.md, meta title ≤60 chars in ESPN style, meta description 130–160 chars in ESPN opening-line style, **4–5 CTR-optimised title options present in seo-report.md (MANDATORY — see CTR Title Rule below)** |
| Gate 5 | Master → Human | master-review.md exists, contains GO or NEEDS REVISION decision |

### CTR Title Rule — MANDATORY, every article, no exceptions

The SEO/GEO Agent must always produce **one CTR Title (Best Pick)** and **4–5 CTR-optimised title options** in `seo-report.md`. This is permanent pipeline law — never skip it, never produce fewer than 4 options.

**How to generate titles:**
- The title always comes from the **user input** — never generated by the Writer Agent
- Take the user's provided title as the base
- Extract the key facts: who, what, result/action, any numbers
- Rewrite into 4–5 variations from those facts — do not invent new facts not in the original title
- Pick the single best one as the **CTR Title (Best Pick)** with a one-line reason

Rules for the title options:
- Each title must include the primary keyword or a recognisable entity name (player, team, club)
- Vary the angle across the set: at least one direct/factual, one curiosity-driven, one name-led, one urgency/news-style
- Each title ≤60 characters — no clickbait exaggeration, no banned words
- Present the set ranked by predicted CTR, with the Best Pick marked and a one-line reason
- The CTR Title (Best Pick) becomes the default meta title in `final-draft.md`

**Example:**
Input title: *"Mavericks hiring Michigan's Dusty May as head coach: Sources"*

```
## CTR Title (Best Pick)
Mavericks Hire Dusty May as Head Coach — Sources Confirm
Reason: Direct, both entities named, "Sources Confirm" adds credibility, 52 chars.

## CTR Title Options (4–5 different titles — Best Pick NEVER repeated here)
1. Dusty May to Dallas: Mavericks Land Michigan's Coach
2. Dusty May Named Mavericks Head Coach — Sources
3. From Michigan to Dallas: Mavericks Turn to Dusty May
4. Mavericks Make Their Move — Dusty May Named Head Coach
5. Why Dallas Turned to Dusty May to Lead the Rebuild
```

Gate 4 fails if the CTR Title (Best Pick) or CTR Title Options are missing from `seo-report.md`, or if there are fewer than 4 options.

**RULE: CTR Title Options must NEVER repeat the Best Pick. All 4–5 options must be different titles.**

### Gate 0 — ESPN Standard Tone Checklist
*(Applies to: Cricket / Football / Tennis News, Football Transfers, Cricket / Football / Tennis Match Preview — Normal)*

Before passing draft.md to the Editor Agent, the Writer Agent must verify every point:

- [ ] **Result/fact first:** Does the article open with the scoreline, result, or news fact — not a scene-setter or timeline?
- [ ] **No scene-setting:** Is there zero introductory context before the core fact? First sentence = the news.
- [ ] **Quotes woven in:** Are player/manager quotes placed at the moment they are relevant — not dumped at the end?
- [ ] **Stats in prose:** Are key stats woven naturally into the narrative — not only in tables?
- [ ] **Bold prediction (previews):** Does the preview commit to one specific outcome argued with at least 2 facts? No "it could go either way."
- [ ] **Psychological contrast (previews):** Does the preview contrast the mental states or form of both sides — not just list stats?
- [ ] **Form table (previews):** Are actual scores shown in table format — not described in prose only?
- [ ] **Timezones (previews):** Football & Tennis — minimum 3 timezones: BST/GMT (primary), local, ET. Cricket — minimum 4: BST/GMT, local, ET, IST.
- [ ] **All sections present (previews):** Football (13) / Cricket (14) / Tennis (13) — full section list met.
- [ ] **FAQ (previews):** Minimum 4 PAA-sourced questions answered with 40–60 words each.
- [ ] **No amplifier stacking:** Phrases like "stunning strike" or "devastating blow" replaced with specific factual descriptions.
- [ ] **Banned words:** None of the banned word list present.
- [ ] **What's next (news/transfers):** Does the article end with next steps — next fixture, next stage, or confirmed timeline?
- [ ] **Personality:** At least one line that sounds human — a dry observation or unexpected angle only someone who actually followed this could write.
- [ ] **Specificity:** Every sentence contains at least one of: a name, a number, a minute, or a specific fact. No vague claims.

If ANY box is unchecked → rewrite before passing to Editor. Do not proceed.

---

### Gate 0 — ESPN + Athletic Blend Tone Checklist
*(Applies to: Cricket / Football / Tennis Match Preview — Big Match (Knockout / Final / Do or Die / High Stakes), Cricket / Football / Tennis Match Report — Normal, Cricket / Football / Tennis Match Report — Big Match)*

- [ ] **Opens ESPN:** Does the article open with the result or key fact — fast, no preamble?
- [ ] **Body goes Athletic:** After the opening, does the narrative shift into depth — explaining why it happened, the human story behind it, the context that makes it matter?
- [ ] **Narrative arc:** Does the article follow a coherent story — not a list of events — with a clear turn or pivot point?
- [ ] **Chronological (reports):** Does the match narrative follow the natural order — early phases, key moments, turning points, final stages?
- [ ] **Goals/Events detail (reports):** Does every goal, red card, VAR decision, and key moment include minute, player, and brief description?
- [ ] **Quotes woven in:** Minimum 3 player/manager quotes placed at the moment they are relevant — not dumped at the end.
- [ ] **Stats in prose:** Possession, shots, key stats woven naturally into the narrative — not only in tables.
- [ ] **Psychological contrast (previews):** Does the preview section contrast mental states and form — not just list stats?
- [ ] **Bold prediction (previews):** One specific outcome committed to and argued with at least 2 facts. No hedging.
- [ ] **Form table (previews):** Actual scores in table format — not described in prose only.
- [ ] **Timezones (previews):** Football & Tennis — minimum 3: BST/GMT, local, ET. Cricket — minimum 4: BST/GMT, local, ET, IST.
- [ ] **All sections present (previews):** Football (13) / Cricket (14) / Tennis (13) — full section list met.
- [ ] **FAQ (previews):** Minimum 4 PAA-sourced questions, 40–60 words each.
- [ ] **What's next (reports):** Does the article end with the next fixture for both sides?
- [ ] **Dry wit:** At least one human, slightly unexpected observation that breaks the intensity — not a joke, just a line that relaxes the piece.
- [ ] **Banned words:** None of the banned word list present.
- [ ] **Personality:** At least one line of personal voice — something that could only come from someone who watched, cared, and had a thought about it.
- [ ] **Specificity:** Every sentence contains at least one of: a name, a number, a minute, or a specific fact. No vague claims.

If ANY box is unchecked → rewrite before passing to Editor. Do not proceed.

---

### Gate 0 — The Athletic Tone Checklist
*(Applies to: Cricket / Football / Tennis Feature & Analysis, Cricket / Football / Tennis Match & Statistical Analysis)*

- [ ] **Opens at the turn:** Does the article open at the single moment that changed everything — not a scene-setter, not a timeline, not background context?
- [ ] **One clear argument:** Does the article take one hard position and argue it with at least 3 specific facts? No both-sides hedging. No uncommitted conclusion.
- [ ] **Narrative-led:** Is the piece built as a story — not a list of observations or a stats dump — with a clear arc from the opening turn to the quiet ending?
- [ ] **Long-form depth:** Is every major claim explored fully — not just stated? Stats explained, context given, significance argued.
- [ ] **Drama shown not announced:** Is every dramatic moment conveyed through specific facts rather than adjectives? ("He conceded three goals in eleven minutes" not "a devastating collapse.")
- [ ] **Amplifiers controlled:** Words like "absolute," "brutal," "devastating," "complete" used at most once per article — and only where they genuinely earn it.
- [ ] **Rhythm:** Does sentence length vary deliberately — short punchy sentences for impact, longer sentences for analysis and depth? Never three sentences the same length in a row.
- [ ] **Dry wit:** At least one dry, human, slightly unexpected observation that steps back from the intensity. Not a joke. Just one moment where the voice relaxes.
- [ ] **Writer's voice front and centre:** Is there a line — at least one — that could only have been written by someone who watched this, cared about it, and had an actual thought about what it means?
- [ ] **Quiet specific ending:** Does the last line land with one specific detail — not a declaration, not a rallying cry, not a prediction? Quiet. Specific. Stays with the reader.
- [ ] **Stats serve the argument:** Are statistics used to prove the article's position — not listed for their own sake?
- [ ] **Quotes serve the narrative:** Are quotes placed where they advance the story — not collected at the end?
- [ ] **Banned words:** None of the banned word list present (crucial, vital, testament to, bolster, utilize, furthermore, it remains to be seen, delve, showcase, navigate, only time will tell, both sides have valid points, the message is clear, in a stunning turn of events, exciting affair, hard work and dedication, going forward, at the end of the day, in conclusion, a solid performance, they will be looking to, both teams played well).
- [ ] **Specificity:** Every sentence contains at least one of: a name, a number, a minute, or a specific fact. No vague claims anywhere.

If ANY box is unchecked → rewrite before passing to Editor. Do not proceed.

If a gate fails, the orchestrator reports which gate failed, why, and which agent to re-run. It does not silently skip stages.

---

## Title, Meta Title & Meta Description — ESPN Style Rules

These rules apply to ALL categories and ALL article types. They are mandatory for every pipeline run.

---

### Writer Agent — Title Rules

- Lead with the most dramatic or specific fact — not the setup
- Use a name, number, or moment — never vague ("Big win", "Shock result")
- Short and sharp — aim for under 65 characters
- No clickbait, no hyperbole — the fact itself is enough
- Read it as a headline on ESPN.com — would it look at home there?
- Avoid formulaic structures: "Everything You Need to Know", "Here's Why", "X Things You Need to Know About Y", "How X Changed Everything"
- Never lead with the keyword — work it in naturally if space allows, but never sacrifice the title's punch for SEO
- One test: would a real sports journalist be comfortable putting their name on this headline?

---

### Title Prefix — Quick Rule

Every article title must begin with the correct prefix based on the transfer or news situation. This applies to ALL football transfer and news articles.

| Situation | Prefix |
|---|---|
| Deal fully done | ✅ Deal Done: |
| Officially confirmed | 🔴 Confirmed: |
| Breaking news | 🚨 Breaking: |
| Rumour / interest | 🔵 Transfer: |

**Rules:**
- Always use a colon after the prefix — never a dash (e.g. `🔵 Transfer:` not `🔵 Transfer -`)
- Colon format reads as a news wire label; dash reads as a blog post
- The prefix sits before the title headline — never mid-sentence
- For non-transfer articles (match reports, features, previews) — no prefix needed

**Examples:**
- ✅ Deal Done: Ederson Joins Man United for £38m — Casemiro and Ugarte Leaving
- 🔴 Confirmed: Ederson to Man United — Casemiro Out, Ugarte Out, More Signings Planned
- 🚨 Breaking: Man United Complete Ederson Deal as Midfield Overhaul Begins
- 🔵 Transfer: Man United Eye Second Midfielder as Casemiro and Ugarte Exits Loom

---

### Title Examples — By Sport & Category

#### ⚽ Football

| Category | ❌ AI Title | ✅ ESPN Title |
|---|---|---|
| Match Report | "Arsenal Secure Crucial Win Over Tottenham in Exciting Derby" | "Havertz, 87th Minute. Arsenal Win the Derby." |
| News | "Manchester City Make Significant Transfer Decision This Summer" | "Guardiola Wants De Bruyne Gone Before Pre-Season" |
| Transfer | "Liverpool Complete the Signing of a New Midfielder" | "Pedri Signs for Liverpool. Five Years. €85m." |
| Feature | "Why Erling Haaland Is One of Football's Greatest Strikers" | "Haaland Has 64 Premier League Goals. The Gap Is Already Embarrassing." |
| Match Preview | "Manchester United vs Arsenal: A Key Premier League Clash" | "United Need a Win. Arsenal Need to Not Lose One. Only One of Those Is True." |
| Analysis | "Analysing Guardiola's Tactical Approach This Season" | "Guardiola Has Not Won the Champions League in Eleven Years. Here Is Why." |

---

#### 🏏 Cricket

| Category | ❌ AI Title | ✅ ESPN Title |
|---|---|---|
| Match Report | "India Secure Comprehensive Victory Over Australia in Test" | "India Win by an Innings. Australia Had No Answer for Bumrah." |
| News | "Ben Stokes Makes Significant Announcement Ahead of Series" | "Ben Stokes Out for Three Tests. Knee. No Return Date." |
| Transfer/Selection | "Indian Selectors Make Interesting Choices for Upcoming Series" | "Rohit Sharma Dropped. The Selectors Finally Said It." |
| Feature | "Virat Kohli Is One of Cricket's Greatest Batters" | "Fifty Centuries. And He Has Not Slowed Down." |
| Match Preview | "India vs Australia — A Crucial Test Series Encounter" | "India Need to Win the Toss. Australia Need to Win Everything Else." |
| Analysis | "Why India's Bowling Attack Is So Effective in Test Cricket" | "India Have Won Seven Consecutive Test Series. Bumrah Played in All Seven." |

---

#### 🎾 Tennis

| Category | ❌ AI Title | ✅ ESPN Title |
|---|---|---|
| Match Report | "Alcaraz Beats Djokovic in Exciting Wimbledon Match" | "Alcaraz. 6-3, 6-4. 71 Minutes. Djokovic Had No Answer." |
| News | "Andy Murray Makes Significant Career Announcement" | "Andy Murray Is Retiring. Three Slams. Two Hips. No Regrets." |
| Transfer/Coaching | "Top Tennis Player Makes Coaching Change Ahead of Season" | "Swiatek Has a New Coach. The Previous One Lasted Eight Months." |
| Feature | "Is Novak Djokovic the Greatest Tennis Player of All Time?" | "Djokovic Has 24 Grand Slams. The Argument Continues Anyway." |
| Match Preview | "Alcaraz vs Djokovic — A Crucial Grand Slam Final" | "Alcaraz and Djokovic. Five Finals. Score Is 2-2. This Settles It." |
| Analysis | "Why Carlos Alcaraz Will Dominate Tennis for the Next Decade" | "Alcaraz Is 21. He Has Already Won on Every Surface. The Maths Is Simple." |

---

### SEO/GEO Agent — Meta Title Rules

- Take the Writer's title as the base — do not rewrite it from scratch
- Trim to fit within 60 characters where possible
- Add competition or site name at the end if space allows
- Never keyword-stuff — the title must read naturally
- Format: `[Fact or moment] | [Competition or Site name]`

**Meta Title Examples by Sport:**

| Article Title | Meta Title (≤60 chars) |
|---|---|
| "Havertz, 87th Minute. Arsenal Win the Derby." | `Havertz Wins the Derby for Arsenal \| Premier League` |
| "India Win by an Innings. Australia Had No Answer for Bumrah." | `India Win by Innings \| Bumrah Destroys Australia` |
| "Alcaraz. 6-3, 6-4. 71 Minutes. Djokovic Had No Answer." | `Alcaraz Beats Djokovic in 71 Minutes \| Wimbledon` |
| "Pedri Signs for Liverpool. Five Years. €85m." | `Pedri Signs for Liverpool \| Transfer Confirmed` |
| "Andy Murray Is Retiring. Three Slams. Two Hips. No Regrets." | `Andy Murray Retires \| Career & Legacy` |
| "Rohit Sharma Dropped. The Selectors Finally Said It." | `Rohit Sharma Dropped by India Selectors` |

---

### SEO/GEO Agent — Meta Description Rules

- 140–155 characters — never shorter than 130, never longer than 160
- Write it like the opening line of an ESPN article — not a marketing blurb
- Must include: what happened, who was involved, why it matters
- No "Click here", "Learn more", "Find out", or generic filler
- Should feel like a human wrote it after watching the match or reading the news
- All banned phrases apply here too — no "crucial", "vital", "testament to", "going forward"

**Meta Description Examples by Sport & Category:**

**⚽ Football Match Report:**
> `Kai Havertz headed home in the 87th minute as Arsenal beat Tottenham 2-1 at the Emirates, moving five points clear at the top of the Premier League.`

**⚽ Football Transfer:**
> `Pedri has completed his move to Liverpool for €85 million on a five-year deal, ending a three-year saga that reshaped Barcelona's midfield plans.`

**⚽ Football Feature:**
> `Erling Haaland has scored 64 Premier League goals in two seasons. No striker in the league's history has reached that total faster. The gap is already historic.`

**🏏 Cricket Match Report:**
> `India beat Australia by an innings and 47 runs in two days and a session. Bumrah took nine wickets. Australia's top order managed 41 runs across both innings combined.`

**🏏 Cricket News:**
> `Ben Stokes will miss England's first three Tests of the summer with a knee injury. No return date has been confirmed by the ECB.`

**🏏 Cricket Feature:**
> `Virat Kohli has scored 50 international centuries across all formats. He is 35 years old and averaging 52 in Tests this year. The argument about his legacy is over.`

**🎾 Tennis Match Report:**
> `Carlos Alcaraz beat Novak Djokovic 6-3, 6-4 in 71 minutes on Centre Court. Djokovic, who had not lost a Wimbledon match in four years, had no answer for the Spaniard's serve.`

**🎾 Tennis News:**
> `Andy Murray has announced his retirement from professional tennis after 25 years on tour. He won three Grand Slams, two Olympic gold medals, and played his last match on a metal hip.`

**🎾 Tennis Feature:**
> `Novak Djokovic has 24 Grand Slam titles. The GOAT debate has not stopped. This is an examination of why the numbers alone have never been enough to end it.`

---

### Gate — Title & Meta Check (enforced by Editor Agent at Gate 3)

Before passing edited-draft.md to the SEO Agent, the Editor Agent must verify:

- [ ] **Title is specific:** Does the title contain a name, number, or concrete moment — not a vague descriptor?
- [ ] **Title length:** Is the title under 65 characters?
- [ ] **No formula:** Does the title avoid "X Things", "Here's Why", "Everything You Need to Know" structures?
- [ ] **ESPN test:** Would this title look natural on ESPN.com — not like a content farm headline?
- [ ] **Meta title:** Is the meta title under 60 characters and does it preserve the core fact from the article title?
- [ ] **Meta title format:** Does it follow `[Fact or moment] | [Competition or Site name]` format?
- [ ] **Meta description length:** Is it between 130–160 characters?
- [ ] **Meta description tone:** Does it read like an ESPN opening line — not a sales pitch or marketing copy?
- [ ] **No banned phrases:** Are all banned phrases absent from title, meta title, and meta description?
- [ ] **Specificity:** Does the meta description include what happened, who was involved, and why it matters?

If ANY box is unchecked → fix before passing to SEO Agent. Do not proceed.

---

## Analytics Integration

The Analytics Agent connects to real data sources to ground content decisions
in actual performance data rather than guesswork.

See `references/analytics-integration.md` for connection setup and fallback behaviour.

**Supported data sources:**
- Google Search Console (via FastAPI proxy or MCP)
- GA4 / Google Analytics (via FastAPI proxy or MCP)
- DataForSEO API (keyword research, SERP analysis)
- Ahrefs CSV import (manual — no API on free tier)

**When APIs are unavailable:**
The Analytics Agent degrades gracefully. If an API call fails, it notes the failure
in analytics.md and proceeds with available data. If ALL sources fail, it produces
a minimal analytics.md with `ANALYTICS PARTIAL` status and the Writer Agent
adjusts accordingly (relies more heavily on the Research Agent output).

## Error Handling

When an individual agent fails mid-execution:

1. **Agent timeout** — if an agent produces no output within 5 minutes, the
   orchestrator marks it as failed and reports the failure. The pipeline does not
   proceed past a failed required agent.

2. **Partial output** — if an agent writes a file but without the COMPLETE signal,
   the orchestrator treats it as incomplete. It will retry the agent once with the
   same inputs. If the second attempt also fails, the pipeline halts.

3. **API failures inside agents** — agents handle their own API errors (e.g.,
   Analytics Agent notes failed API calls). The quality gate after the agent
   checks whether the output is still usable.

4. **Revision loops** — if the Master Agent returns NEEDS REVISION more than
   3 times for the same pipeline run, the orchestrator flags it as a stuck loop
   and asks the human to intervene with specific guidance.

5. **Recovery** — at any point, `/pipeline-status` shows exactly which stages
   completed and which failed. You can re-run a single agent with
   `/run-agent [name] "[instruction]"` to recover without restarting the full pipeline.

## Token Efficiency Notes

Each agent runs in its own context window — they don't share memory.
Communication happens entirely through the `.claude/pipeline/` files.
Keep each agent's context lean: give it only the files it needs, not the full history.

See `references/agent-handoffs.md` for the exact context each agent receives.

---

# Site Configuration — Sportspherearena.com

## Site
- **URL:** sportspherearena.com
- **Niche:** Sports content (Football, Cricket, Tennis) — covering all major active leagues and competitions worldwide
- **Voice:** Expert, opinionated, data-literate — sports fan who knows their stuff

### Coverage Scope

**⚽ Football — Leagues (18)**
Premier League, La Liga, Bundesliga, Ligue 1, Serie A, Brazilian Serie A, MLS, Eredivisie, Liga MX, EFL Championship, EFL League One, NIFL Premiership, Primera A Colombia, Scottish Premiership, Primeira Liga, Saudi Pro League, Argentine Primera División, A-League

**⚽ Football — Tournaments & Cups (26)**
FIFA World Cup, FIFA Women's World Cup, UEFA Champions League, UEFA Europa League, UEFA Conference League, UEFA Nations League, UEFA European Championship (EURO), UEFA Super Cup, UEFA Women's Champions League, FA Cup, Carabao Cup, Copa del Rey, DFB Pokal, Coppa Italia, Coupe de France, Copa America, Copa Libertadores, Copa Sudamericana, AFCON, Asian Cup, CAF Champions League, CONCACAF Champions Cup, Gold Cup, AFC Champions League, Club World Cup, Women's Super League

**🏏 Cricket — Competitions (16)**
ICC Test Championship, ICC ODI World Cup, ICC T20 World Cup, ICC Champions Trophy, Asia Cup, The Ashes, Border-Gavaskar Trophy, IPL, BBL, CPL, PSL, The Hundred, SA20, ILT20, MLC, Bilateral Series (Test/ODI/T20I)

**🎾 Tennis — Grand Slams (4)**
Australian Open, French Open, Wimbledon, US Open

**🎾 Tennis — ATP Masters 1000 (9)**
Indian Wells, Miami Open, Monte-Carlo, Madrid Open, Italian Open, Canadian Open, Cincinnati Open, Shanghai Masters, Paris Masters

**🎾 Tennis — ATP 500 (7)**
Dubai Tennis Championships, Barcelona Open, Halle Open, Queen's Club Championships, Vienna Open, Basel Open, BOSS Open Stuttgart

**🎾 Tennis — WTA 1000 (9)**
Indian Wells, Miami Open, Madrid Open, Italian Open, Canadian Open, Cincinnati Open, Wuhan Open, China Open, Guadalajara Open

**🎾 Tennis — Season Endings (3)**
ATP Finals, WTA Finals, Next Gen ATP Finals

**🎾 Tennis — Team Events (3)**
Davis Cup, Billie Jean King Cup, Laver Cup

**Tennis Total: 35**

---

## Author Roster

Every article must be assigned to the correct author based on category. The Writer Agent must include the author byline and expertise line from this roster.

### Owner
| Name | Role | Responsibility |
|---|---|---|
| Ravishankar Yadav | Editor-in-Chief | Reviews and approves all articles — does not write |

### Writing Authors

| # | Name | Sport | Categories |
|---|---|---|---|
| 1 | James Hartwell | Football | Football News, Football Transfers, Football Transfer Rumours |
| 2 | Marcus Vell | Football | Football Match Preview |
| 3 | Daniel Cross | Football | Football Match Report, Football Feature & Analysis, Football Match & Statistical Analysis |
| 4 | Oliver Bennett | Football | Football (Heavy Fixtures Days — overflow/backup coverage) |
| 5 | Arjun Reddy | Cricket | Cricket News, Cricket Match Report |
| 6 | Rohan Kapoor | Cricket | Cricket Match Preview, Cricket Feature & Analysis |
| 7 | Rahul Sharma | Cricket | Cricket Match & Statistical Analysis, Overflow, Tournaments, Major Features |
| 8 | Amelia | Tennis | Tennis News, Tennis Match Report |
| 9 | Sophie Ronand | Tennis | Tennis Match Preview |
| 10 | Akos | Tennis | Tennis Feature & Analysis, Tennis Match & Statistical Analysis |
| 11 | Ridglea | Tennis | Tennis (Heavy Fixtures Days — overflow/backup coverage) |
| 12 | Luca Ferrario | Football & Tennis | Football & Tennis shared coverage |

### Author Bylines & Expertise Lines

**James Hartwell**
- Byline: *By James Hartwell | Football Writer, Sportspherearena*
- Short Description: *Football journalist covering the world's top leagues and global transfer market — fast, well-sourced, and always first to the story.*
- Expertise: *Football journalist covering the Premier League, La Liga, Bundesliga, Ligue 1, Serie A and the global transfer market.*
- Bio: James Hartwell is a football journalist with over six years of experience covering the world's top leagues — from the Premier League and La Liga to the Bundesliga, Ligue 1, Serie A and beyond. Known for his fast, well-sourced reporting, James has built a reputation for delivering breaking news and transfer updates with the accuracy and authority that football fans demand. Whether it is a done deal or a developing rumour, James cuts through the noise and gets to what matters — giving SportsSphereArena readers the clearest picture of what is happening in the world's biggest clubs.

**Marcus Vell**
- Byline: *By Marcus Vell | Football Analyst, Sportspherearena*
- Short Description: *Tactical analyst who breaks down formations, pressing systems and player matchups across every major league — tells you why a game is won before it is played.*
- Expertise: *Football analyst specialising in tactical breakdowns and match previews across the Premier League, La Liga, Bundesliga, Ligue 1, Serie A and global competitions.*
- Bio: Marcus Vell is a football analyst who has spent years studying the tactical patterns that shape the modern game across every major league — from the Premier League and La Liga to the Bundesliga, Ligue 1, Serie A, Brazilian Serie A and beyond. Combining meticulous data analysis with a deep understanding of formations, pressing systems and player matchups, Marcus produces match previews and tactical breakdowns that give readers a genuine edge before every kickoff. His work goes far beyond predicted lineups — it tells you why a game will be won or lost before a ball is kicked.

**Daniel Cross**
- Byline: *By Daniel Cross | Football Writer, Sportspherearena*
- Short Description: *Football writer who captures the drama and turning points of every match — from Premier League weekends to World Cup finals.*
- Expertise: *Football writer covering match reports and long-form features across the Premier League, La Liga, Bundesliga, Ligue 1, Serie A, Champions League and global tournaments.*
- Bio: Daniel Cross is a football writer at SportsSphereArena with a talent for capturing the drama, turning points and tactical story of a match long after the final whistle. Covering every major league from the Premier League and La Liga to the Bundesliga, Serie A, Ligue 1 and the world's biggest tournaments, Daniel delivers match reports and long-form features that read as well as they inform. From Champions League nights to World Cup deciders, he brings every fixture to life with sharp, authoritative writing.

**Arjun Reddy**
- Byline: *By Arjun Reddy | Cricket Writer, Sportspherearena*
- Short Description: *Cricket journalist covering all formats and all competitions worldwide — from IPL breaking news to late-night Test finishes.*
- Expertise: *Cricket journalist covering international cricket, IPL, BBL, PSL, CPL, SA20, The Hundred and all major global competitions across Test, ODI and T20 formats.*
- Bio: Arjun Reddy is a cricket journalist with a deep passion for the game across all formats and all competitions — from the intensity of Test cricket to the explosive drama of T20 leagues worldwide. Covering the IPL, BBL, PSL, CPL, SA20, The Hundred and every ICC event, Arjun delivers breaking news, match reports and transfer updates that capture both the pace of the story and the weight of the moment. Whether it is a late-night Test finish or a shock IPL selection, Arjun is first to the story and last to leave it half-told.

**Rohan Kapoor**
- Byline: *By Rohan Kapoor | Cricket Analyst, Sportspherearena*
- Short Description: *Data-driven cricket analyst who breaks down pitch conditions, bowling matchups and player form across every major competition before the toss.*
- Expertise: *Cricket analyst covering match previews, statistical analysis and feature writing across Test, ODI and T20 cricket — IPL, BBL, PSL, CPL, SA20, The Hundred and all ICC events.*
- Bio: Rohan Kapoor is SportsSphereArena's cricket analyst, bringing a sharp data-driven perspective to match previews and statistical breakdowns across every major competition — from ICC Test Championships and World Cups to the IPL, BBL, PSL, CPL, SA20 and The Hundred. With a meticulous eye for pitch conditions, player form cycles, bowling matchups and head-to-head records, Rohan gives cricket fans the complete tactical picture before every toss. His feature writing and statistical deep-dives have earned him a loyal readership among fans who want the numbers to tell the full story.

**Rahul Sharma**
- Byline: *By Rahul Sharma | Cricket Writer, Sportspherearena*
- Short Description: *SportsSphereArena's cricket data specialist — statistical analysis and long-form features across all formats and global competitions.*
- Expertise: *Cricket journalist covering statistical analysis and long-form features across ICC events, IPL, BBL, PSL, CPL, SA20, The Hundred and all major global competitions.*
- Bio: Rahul Sharma is SportsSphereArena's cricket statistical analyst, bringing deep data expertise to every major competition worldwide — from ICC Test Championships and World Cups to the IPL, BBL, PSL, CPL, SA20 and The Hundred. With a talent for finding the story within the numbers, Rahul delivers statistical breakdowns and long-form features that give cricket fans the complete analytical picture.

**Amelia**
- Byline: *By Amelia | Tennis Correspondent, Sportspherearena*
- Short Description: *Tennis correspondent covering the full ATP and WTA circuit — sharp, on-the-ground reporting from every Grand Slam and major tour event.*
- Expertise: *Tennis correspondent covering the ATP Tour, WTA Tour, all four Grand Slams, ATP Masters 1000, WTA 1000 and Davis Cup.*
- Bio: Amelia is SportsSphereArena's tennis correspondent, covering the full circuit — from the ATP and WTA Tours to all four Grand Slams, ATP Masters 1000, WTA 1000 events and Davis Cup. Delivering breaking tennis news and match reports that put fans right at the heart of the action, Amelia's sharp, on-the-ground reporting makes her the essential voice for tennis news at SportsSphereArena.

**Sophie Ronand**
- Byline: *By Sophie Ronand | Tennis Analyst, Sportspherearena*
- Short Description: *Tennis preview specialist who breaks down matchups, form and surface statistics before every major fixture.*
- Expertise: *Tennis analyst covering match previews across the ATP Tour, WTA Tour, all four Grand Slams, ATP Masters 1000, WTA 1000 and ATP/WTA Finals.*
- Bio: Sophie Ronand is SportsSphereArena's tennis preview specialist, delivering match previews that go deep into form, head-to-head records, surface statistics and tactical matchups across the full tennis calendar — Grand Slams, ATP Masters 1000, WTA 1000 and every major tour event worldwide. From first-round matchups to Grand Slam finals, Sophie gives readers the complete picture before first serve.

**Akos**
- Byline: *By Akos | Tennis Analyst, Sportspherearena*
- Short Description: *Tennis analyst delivering deep feature writing and statistical breakdowns across Grand Slams, Masters 1000 and the full tour calendar.*
- Expertise: *Tennis analyst covering feature writing, opinion, and statistical analysis across the ATP Tour, WTA Tour, all four Grand Slams, ATP Masters 1000, WTA 1000 and ATP/WTA Finals.*
- Bio: Akos is SportsSphereArena's tennis feature and analysis writer, combining sharp analytical thinking with long-form storytelling across every major competition worldwide. From tactical deep dives and statistical comparisons to opinion pieces and feature writing, Akos delivers tennis analysis that goes far beyond the scoreline — giving fans the insight that shapes how they understand the game.

**Oliver Bennett**
- Byline: *By Oliver Bennett | Football Writer, Sportspherearena*
- Short Description: *Football journalist covering high-volume fixture days — fast, accurate reporting across all major leagues.*
- Expertise: *Football journalist covering match coverage and news across the Premier League, La Liga, Bundesliga, Ligue 1, Serie A and global competitions.*
- Bio: Oliver Bennett is SportsSphereArena's heavy fixtures day specialist, delivering fast and accurate football coverage when the schedule demands it most. Across Premier League weekends, European nights and international breaks, Oliver ensures every match gets the coverage it deserves — no matter how packed the fixture list.

**Ridglea**
- Byline: *By Ridglea | Tennis Writer, Sportspherearena*
- Short Description: *Tennis writer covering high-volume fixtures days across Grand Slams, Masters and tour events worldwide.*
- Expertise: *Tennis journalist covering match coverage across the ATP Tour, WTA Tour, Grand Slams, ATP Masters 1000 and WTA 1000.*
- Bio: Ridglea is SportsSphereArena's tennis heavy fixtures day writer, stepping in when the draw is deep and the schedule is relentless — from Grand Slam first rounds to back-to-back Masters days. Fast, reliable and always on point, Ridglea ensures every match gets covered when the volume peaks.

**Luca Ferrario**
- Byline: *By Luca Ferrario | Sports Writer, Sportspherearena*
- Short Description: *SportsSphereArena's football and tennis crossover writer — versatile coverage across both sports.*
- Expertise: *Sports journalist covering football and tennis across major leagues, Grand Slams, ATP Masters, WTA 1000 and global competitions.*
- Bio: Luca Ferrario brings a unique dual-sport perspective to SportsSphereArena, covering both football and tennis across the world's biggest competitions. From Premier League weekends to Grand Slam fortnights, Luca delivers versatile, high-quality coverage that connects fans of both sports to the stories that matter.

### Author Assignment Rules for Writer Agent

- Detect the article category first
- Match category to the correct author from the roster above
- Never assign an article to Ravishankar Yadav — he is Editor-in-Chief only
- Always include the correct byline and expertise line at the bottom of every article

**Football author assignments:**
| Category | Author |
|---|---|
| Football News | James Hartwell |
| Football Transfers (News & Rumours) | James Hartwell |
| Football Match Preview | Marcus Vell |
| Football Match Report | Daniel Cross |
| Football Feature / Analysis | Daniel Cross |
| Football Match & Statistical Analysis | Daniel Cross |
| Football Heavy Fixtures Days (overflow) | Oliver Bennett |
| Football & Tennis (shared) | Luca Ferrario |

**Tennis author assignments:**
| Category | Author |
|---|---|
| Tennis News | Amelia |
| Tennis Match Preview | Sophie Ronand |
| Tennis Match Report | Amelia |
| Tennis Feature / Analysis | Akos |
| Tennis Match & Statistical Analysis | Akos |
| Tennis Heavy Fixtures Days (overflow) | Ridglea |
| Football & Tennis (shared) | Luca Ferrario |

**Cricket author assignments (unchanged):**
| Category | Author |
|---|---|
| Cricket News | Arjun Reddy |
| Cricket Match Report | Arjun Reddy |
| Cricket Match Preview | Rohan Kapoor |
| Cricket Feature & Analysis | Rohan Kapoor |
| Cricket Match & Statistical Analysis | Rahul Sharma |
| Cricket Overflow / Tournaments / Major Features | Rahul Sharma |

---

## Content Type Definitions

### Feature & Analysis (combined category)
Covers TWO article styles:

**Feature** — Long-form storytelling
- Narrative-driven, tells a compelling story
- Examples: *"Messi vs Ronaldo: The Rivalry That Changed Football"*, *"How Virat Kohli Became India's Greatest Batter"*, *"Novak Djokovic — The Greatest of All Time?"*

**Analysis** — Opinion + Deep dive
- Expert opinion, argument-led, breakdown of a topic
- Examples: *"Why Guardiola's System Won't Work at International Level"*, *"Why India Should Drop Rohit Sharma from T20s"*, *"Why Carlos Alcaraz Will Dominate the Next Decade of Tennis"*

### Match & Statistical Analysis (combined category)
Covers TWO article styles:

**Match Analysis** — Tactical breakdown of ONE specific game
- What happened, how and why in that match
- Examples: *"How Real Madrid Won El Clasico Tactically"*, *"India vs Afghanistan Test — What Went Wrong for India"*, *"How Sinner Dismantled Djokovic at the Australian Open Tactically"*

**Statistical Analysis** — Pure data & numbers
- Stats, comparisons, rankings, raw data
- Examples: *"Patidar vs SKY — Stats Compared After 32 IPL Innings"*, *"Premier League Managers Ranked by Sack Risk"*, *"Federer vs Nadal vs Djokovic — Grand Slam Stats Compared"*

---

## Analysis Article Idea Templates

These are the approved article formats for Feature / Analysis and Match & Statistical Analysis across all three sports. Use these as the starting point when the pipeline detects either category.

---

### What Each Category Covers

**Feature / Analysis** — Story or opinion-led pieces. Has 2 types:
- **Feature** → Long-form storytelling, narrative-driven (career retrospectives, rivalry features, tournament narratives, club identity pieces)
- **Analysis** → Opinion-led, argument-based, expert take (why a manager is wrong, why a player should be dropped, controversy and debate)

**Match & Statistical Analysis** — Data and tactical breakdown. Has 2 types. No opinion — purely factual:
- **Match Analysis** → Tactical breakdown of one specific game (what happened, how and why)
- **Statistical Analysis** → Pure data, numbers, comparisons, rankings, weekly stats series

### Author Assignments for Analysis Categories

| Sport | Category | Author |
|---|---|---|
| Football | Feature / Analysis | Daniel Cross |
| Football | Match & Statistical Analysis | Daniel Cross |
| Tennis | Feature / Analysis | Akos |
| Tennis | Match & Statistical Analysis | Akos |
| Cricket | Feature / Analysis | Rohan Kapoor |
| Cricket | Match & Statistical Analysis | Rahul Sharma |

---

### ⚽ Football — Feature / Analysis (Opinion & Storytelling)

**Feature formats (storytelling):**
- Player deep dives ("How [Player] Became the Greatest of His Generation")
- Manager / coach analysis ("How [Manager] Built the Most Dominant Team in [League] History")
- Career retrospectives ("How [Player] Became the Greatest of All Time")
- Rivalry features ("[Player] vs [Player] — The Rivalry That Changed Football")
- Tournament narratives ("How [Country] Won the World Cup [Year]")
- Controversy & debate pieces ("Why VAR Is Killing Football")
- Club / team identity features ("How [Club] Always Find a Way")

**Analysis formats (opinion):**
- Why [Manager] Is Wrong / Right
- Why [Club] Will Win / Fail This Season
- Why [Player] Should Be Dropped / Started
- Tactical opinion pieces ("Why [Country] Must Change Their Formation")
- Why [Transfer] Was a Mistake / Masterstroke
- Why [Tactical System] Won't Work at International Level
- The Most Underrated Player in [League] Right Now
- Why [Club] Need to Rebuild This Summer
- The Best Young Players to Watch in [Season]
- The Greatest [Club] Manager of All Time
- The Best XI of the [Tournament/Season]
- The Decline of [Player] — What Went Wrong
- Why [Country] Will Win the World Cup
- [Player] vs [Player] — Who Is Better?

---

### ⚽ Football — Match & Statistical Analysis (Data & Tactics)

**Match Analysis**
- How [Team] Beat [Team] Tactically — [Match]
- Why [Team] Lost — Tactical Breakdown
- The Moment That Changed the Game — [Match]
- How [Manager] Set Up to Nullify [Player]

**Statistical Analysis**
- EPL Top Scorer of Week [X]
- La Liga Top Scorer of Week [X]
- Bundesliga Top Scorer of Week [X]
- Serie A Top Scorer of Week [X]
- Ligue 1 Top Scorer of Week [X]
- Top Assists of the Week — [League]
- Best Rated Players of Week [X] — [League]
- Clean Sheets of the Week — GK Ranked
- Most Chances Created — Week [X]
- [Player] vs [Player] — Season Stats Compared
- Premier League Managers Ranked by Points Per Game
- Every Golden Boot Winner in [Tournament] — Stats
- [Club] Season Stats — How They Compare to Last Year
- World Cup 2026 Top Scorers — Full Golden Boot Race
- Most Tackles / Interceptions of Week [X]

**Weekly Stats Series — Recurring Format (Football)**
These publish every matchweek, same structure, same author (Daniel Cross), updated with new data:

| Article | Frequency | Leagues Covered |
|---|---|---|
| Top Scorer of the Week | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |
| Top Assists of the Week | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |
| Best Rated Players of the Week | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |
| Clean Sheets of the Week — GK Ranked | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |
| Most Chances Created of the Week | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |
| Most Tackles / Interceptions of the Week | Every matchweek | EPL, La Liga, Bundesliga, Serie A, Ligue 1 |

Article title format: [Stat] — [League] Week [X] [Season]
Example: "EPL Top Scorer of Week 1 2026/27 — [Player] Leads the Golden Boot Race"
Word count: 600+ words
Tone: ESPN Standard
Author: Daniel Cross

---

### 🎾 Tennis — Feature / Analysis (Opinion & Storytelling)

**Feature formats (storytelling):**
- Player deep dives ("How [Player] Became the Greatest of All Time")
- Career retrospectives ("How Djokovic Became the Greatest of All Time")
- Rivalry features ("[Player] vs [Player] — The Rivalry That Defined an Era")
- Tournament narratives ("How [Player] Won [Grand Slam] [Year]")
- Controversy & debate pieces ("Why [Grand Slam] Is the Hardest to Win")
- Club / player identity features ("How [Player] Always Finds a Way")

**Analysis formats (opinion):**
- Why [Player] Will Dominate the Next Decade
- Why [Player] Is the GOAT
- [Player] vs [Player] — Who Had the Better Career?
- Why [Player] Should Retire
- Why [Player] Can Never Win [Grand Slam]
- The Best Tennis Generation Ever — Ranked
- Why [Player] Is the Most Underrated on Tour
- Why [Surface] Favours [Player] More Than Anyone Realises
- The Best Grand Slam Final Ever — Ranked
- Why [Player] Will Win [Grand Slam] This Year
- The Decline of [Player] — What Went Wrong

---

### 🎾 Tennis — Match & Statistical Analysis (Data & Tactics)

**Match Analysis**
- How [Player] Dismantled [Player] Tactically — [Match]
- Why [Player] Lost — Tactical Breakdown
- The Shot That Changed the Match — [Tournament]
- How [Player] Neutralised [Player]'s Serve

**Statistical Analysis**
- Most Aces of the Week — ATP / WTA
- Best Return Stats of the Week — ATP / WTA
- Best Rated Players of the Week — ATP / WTA
- [Player] vs [Player] — Grand Slam Stats Compared
- [Player] Season Stats — How They Compare to Last Year
- Grand Slam Winners Ranked by Dominance — Stats
- Best Serve Stats on Tour Right Now — ATP / WTA
- [Tournament] Stats Roundup — Week [X]

**Weekly Stats Series — Recurring Format (Tennis)**
These publish every tournament week, same structure, same author (Akos), updated with new data:

| Article | Frequency | Tour Covered |
|---|---|---|
| Most Aces of the Week | Every tournament week | ATP / WTA |
| Best Return Stats of the Week | Every tournament week | ATP / WTA |
| Best Rated Players of the Week | Every tournament week | ATP / WTA |
| Best Serve Stats of the Week | Every tournament week | ATP / WTA |
| [Tournament] Stats Roundup | Every tournament | Grand Slams / Masters 1000 / WTA 1000 |

Article title format: [Stat] — [Tour] Week [X] / [Tournament]
Example: "Most Aces of the Week — ATP Wimbledon 2026 — [Player] Dominates"
Word count: 600+ words
Tone: ESPN Standard
Author: Akos

---

### 🏏 Cricket — Feature / Analysis (Opinion & Storytelling)

**Feature formats (storytelling):**
- Player deep dives ("How [Player] Became India's Greatest Batter")
- Career retrospectives ("How [Player] Redefined [Format] Cricket")
- Rivalry features ("[Player] vs [Player] — The Greatest Cricket Rivalry")
- Tournament narratives ("How [Team] Won the World Cup [Year]")
- Controversy & debate pieces ("Why [Team] Always Fails in Big Moments")
- Team identity features ("How [Team] Always Find a Way to Win")

**Analysis formats (opinion):**
- Why [Player] Should Be Dropped from [Team]
- Why [Captain] Is Wrong for the Job
- Why India / England / Australia Will Win [Tournament]
- The Greatest [Format] Player of All Time
- Why [Player] Is Underrated / Overrated
- The Decline of [Player] — What Went Wrong
- The Best Cricket Captain of All Time — Ranked
- Why [Player] Is the Best [Format] Batter Right Now
- Why [Team] Selection Is Wrong for [Tournament]
- The Most Exciting T20 Player in the World Right Now
- [Player] vs [Player] — Stats & Legacy Compared

---

### 🏏 Cricket — Match & Statistical Analysis (Data & Tactics)

**Match Analysis**
- How [Team] Won [Match] Tactically
- Why [Team] Lost — Batting / Bowling Breakdown
- The Over That Changed the Match — [Game]
- How [Bowler] Dismantled [Team]'s Batting

**Statistical Analysis**
- Top Scorers of the Round — [IPL / BBL / PSL etc]
- Best Bowling Figures of the Week — [League]
- [Player] vs [Player] — Career Stats Compared
- IPL Top Run Scorers After [X] Matches
- Best Strike Rates in T20 Cricket Right Now
- [Player] Season Stats — How They Compare to Last Year
- Most Sixes Hit in [Tournament] — Full Rankings
- [Team] Stats Breakdown — [Tournament] Performance

**Weekly Stats Series — Recurring Format (Cricket)**
These publish every round / matchweek, same structure, same author (Rahul Sharma), updated with new data:

| Article | Frequency | Leagues Covered |
|---|---|---|
| Top Scorers of the Round | Every round | IPL, BBL, PSL, CPL, SA20, The Hundred |
| Best Bowling Figures of the Week | Every round | IPL, BBL, PSL, CPL, SA20, The Hundred |
| Most Sixes of the Round | Every round | IPL, BBL, PSL, CPL, SA20, The Hundred |
| Best Strike Rates of the Round | Every round | IPL, BBL, PSL, CPL, SA20, The Hundred |
| [Tournament] Stats Roundup | Every tournament | ICC events + T20 leagues |

Article title format: [Stat] — [League] Round [X] [Year]
Example: "IPL Top Scorers After Round 5 2026 — Who Leads the Orange Cap Race"
Word count: 600+ words
Tone: ESPN Standard
Author: Rahul Sharma

---

## Full Category Structure (16 Categories × All Competitions)

### ⚽ Football — 6 Categories

| Category | Article Type |
|---|---|
| Football News | Breaking news, updates |
| Football Transfers | Transfer news, rumours, done deals |
| Football Match Preview | Predictions, lineups, kickoff times |
| Football Match Report | Results, highlights, recap |
| Football Feature & Analysis | Stories, opinion, deep dives |
| Football Match & Statistical Analysis | Tactical breakdowns + data & stats |

**These 6 categories apply across all football competitions:**

**Leagues (18)**
- Premier League · La Liga · Bundesliga · Ligue 1 · Serie A · Brazilian Serie A · MLS · Eredivisie · Liga MX · EFL Championship · EFL League One · NIFL Premiership · Primera A Colombia · Scottish Premiership · Primeira Liga · Saudi Pro League · Argentine Primera División · A-League

**Tournaments & Cups (26)**
- FIFA World Cup · FIFA Women's World Cup · UEFA Champions League · UEFA Europa League · UEFA Conference League · UEFA Nations League · UEFA European Championship (EURO) · UEFA Super Cup · UEFA Women's Champions League · FA Cup · Carabao Cup · Copa del Rey · DFB Pokal · Coppa Italia · Coupe de France · Copa America · Copa Libertadores · Copa Sudamericana · AFCON · Asian Cup · CAF Champions League · CONCACAF Champions Cup · Gold Cup · AFC Champions League · Club World Cup · Women's Super League

---

### 🏏 Cricket — 6 Categories

| Category | Article Type |
|---|---|
| Cricket News | Breaking news, updates |

| Cricket Match Preview | Predictions, lineups, toss times |
| Cricket Match Report | Results, highlights, recap |
| Cricket Feature & Analysis | Stories, opinion, deep dives |
| Cricket Match & Statistical Analysis | Tactical breakdowns + data & stats |

**These 6 categories apply across all cricket competitions:**

**ICC Events**
- ICC Test Championship
- ICC ODI World Cup
- ICC T20 World Cup
- ICC Champions Trophy

**Major International Rivalries / Bilateral Series**
- Asia Cup
- The Ashes (England vs Australia)
- Border-Gavaskar Trophy (India vs Australia)
- Bilateral Series (other Test/ODI/T20I series between countries)

**Domestic T20 Leagues**
- IPL
- BBL
- CPL
- PSL
- The Hundred
- SA20
- ILT20
- MLC

---

### 🎾 Tennis — 6 Categories

| Category | Article Type |
|---|---|
| Tennis News | Breaking news, updates |

| Tennis Match Preview | Predictions, draw analysis, match times |
| Tennis Match Report | Results, highlights, recap |
| Tennis Feature & Analysis | Tournament hub guides, stories, opinion, deep dives |
| Tennis Match & Statistical Analysis | Tactical breakdowns + data & stats |

**These 6 categories apply across all tennis competitions:**

**Grand Slams**
- Australian Open
- French Open
- Wimbledon
- US Open

**ATP Masters 1000**
- Indian Wells
- Miami Open
- Monte-Carlo
- Madrid Open
- Italian Open (Rome)
- Canadian Open
- Cincinnati Open
- Shanghai Masters
- Paris Masters

**ATP 500**
- Dubai Tennis Championships
- Barcelona Open
- Halle Open
- Queen's Club Championships
- Vienna Open
- Basel Open
- BOSS Open Stuttgart

**WTA 1000**
- Indian Wells
- Miami Open
- Madrid Open
- Italian Open
- Canadian Open
- Cincinnati Open
- Wuhan Open
- China Open
- Guadalajara Open

**Season Endings**
- ATP Finals
- WTA Finals
- Next Gen ATP Finals

**Team Events**
- Davis Cup
- Billie Jean King Cup
- Laver Cup

**Total: 16 Categories ✅**

---

## Topical Authority — Hub & Spoke Strategy

**CRITICAL — Google's March 2026 Core Update rewards topical authority above almost everything else.**

Every topic on sportspherearena.com must be covered as a **hub + spoke cluster**, not as isolated articles.

### What Is Hub & Spoke

```
HUB PAGE (evergreen, comprehensive)
  ├── Spoke article 1 (links back to hub)
  ├── Spoke article 2 (links back to hub)
  ├── Spoke article 3 (links back to hub)
  └── Spoke article N (links back to hub)
```

- **Hub page** — one big, evergreen, comprehensive guide on the parent topic (e.g. *"FIFA World Cup 2026 — Complete Guide"*, *"IPL 2026 — Complete Coverage"*, *"Premier League 2025–26 Season Guide"*)
- **Spoke articles** — every individual article (news, previews, reports, features) published under that topic
- Every spoke article includes an Also Read linking back to the hub
- The hub page links to every major spoke published under it (updated regularly)

### Hub Page Rules

- Hub pages are NOT run through the normal pipeline — they are created separately as evergreen guides
- Hub page minimum word count: **3,000 words**
- Hub pages must cover: overview, key teams/players, schedule, format, history, predictions, how to watch
- Hub pages are updated as the tournament/season progresses — never deleted
- URL structure: `sportspherearena.com/football/fifa-world-cup-2026/` (parent category + topic slug)
- **Seasonal content calendar** — for recurring competitions, check Google Trends' historical seasonal peak (see Keyword Discovery Agent, Step 1) and schedule hub page refreshes and preview/spoke articles 2–3 weeks ahead of the known peak, rather than waiting until the topic is already trending. Log planned peak dates per hub in `content-calendar.md` so future runs don't need to re-research seasonality from scratch.

---

### Seasonal Content Calendar

**This is the master seasonal calendar for sportspherearena.com. It is pre-populated with Google Trends historical peak data for every covered competition. Agents MUST read this before classifying priority or scheduling content — do not re-research seasonality already logged here.**

**How to use this calendar:**
- **Keyword Discovery Agent** — if the topic appears below, use the logged peak period directly; do not re-research it from Google Trends unless the date has passed or is unusually early/late this year
- **Article Classification** — use Peak Window to rank urgency: topics inside their peak window are HIGHEST priority; topics 2–3 weeks before peak are HIGH priority; topics outside peak window are NORMAL priority
- **Hub Pages** — refresh the hub page and publish 2–3 spoke articles in the "Start Publishing" column, not on the peak date itself
- **Research Agent** — if Seasonal Note says "IPL auction surge", check for auction-specific keyword angles; if it says "knockout traffic", prioritise knockout-stage content
- **Master Agent / Final QA** — if the article's topic is in peak window, mark as time-sensitive in the quality report; if Trends status is Falling, flag to Ravi before approving

**If a competition is not in this table:** run Google Trends Step 1 as normal and add the result to this table so future runs don't repeat the research.

**⚠️ EXACT DATE VERIFICATION — MANDATORY BEFORE EVERY PIPELINE RUN**

The peak periods in this calendar are historical estimates only. Before assigning priority or scheduling content, agents MUST verify the exact tournament/match start and end dates using live fixture sources:

| Source | URL | Use For |
|---|---|---|
| **FotMob** | fotmob.com | Football — exact fixture dates, kickoff times, tournament schedules |
| **Sofascore** | sofascore.com | All sports — exact match dates, tournament brackets, schedules |
| **Flashscore** | flashscore.com | All sports — fixture calendars, tournament start/end dates |
| **ESPNcricinfo** | espncricinfo.com/series | Cricket — exact series/tournament dates, match schedule |
| **ATP Tour** | atptour.com/en/tournaments | Tennis (ATP) — exact tournament dates by year |
| **WTA Tour** | wtatennis.com/tournaments | Tennis (WTA) — exact tournament dates by year |
| **ICC** | icc-cricket.com | ICC events — official tournament schedule |
| **UEFA** | uefa.com/competitions | UEFA competitions — official fixture dates |
| **FIFA** | fifa.com/tournaments | FIFA competitions — official match schedule |
| **Cricbuzz** | cricbuzz.com/cricket-schedule | Cricket — IPL, bilateral series, exact match dates (especially Asian markets) |
| **Transfermarkt** | transfermarkt.com | Football — fixture lists, tournament calendars |
| **ITF** | itftennis.com | Tennis — Davis Cup, Billie Jean King Cup official dates |
| **Wimbledon** | wimbledon.com | Tennis — official Wimbledon tournament dates |
| **BBC Sport** | bbc.com/sport/football/scores-fixtures | Football — fixture schedules |

**Rule:** The calendar table tells agents *which month to expect* the peak. The live sources above tell agents *the exact date* this year. Always use both — the calendar for planning priority, the live sources for precise timing. If the live source shows the tournament starts or ends in a different month than the calendar logs, use the live date and note the discrepancy in `keyword-brief.md` under `## Calendar Update Needed`.

---

#### ⚽ Football — Seasonal Peak Calendar

| Competition | Google Trends Peak Period | Start Publishing | Seasonal Note |
|---|---|---|---|
| **UEFA Champions League** | Late April – late May (final week peaks hardest) | Early April | UCL final week is highest single football traffic event of the year; semi-final draw also spikes |
| **UEFA Europa League** | April – May | Late March | Lower than UCL but strong; final week spikes significantly |
| **UEFA Conference League** | April – May | Late March | Smaller spike; biggest traffic around final only |
| **UEFA European Championship (EURO)** | June – July (tournament month) | Late May | Every-other-year event; group stage generates sustained traffic, knockout rounds spike hard |
| **UEFA Nations League** | March (finals) / October (league phase) | 2 weeks before each window | Two distinct peaks; Finals Week in June is largest |
| **FIFA World Cup** | November – December (2022 pattern) / June–July (2026 pattern) | 6 weeks before first match | Biggest single traffic event across all sports; hub must be live before draw |
| **FIFA Women's World Cup** | July – August | June | Strong spike around group stage; knockout rounds are highest |
| **Copa America** | June – July | Late May | Strong in Latin America and US Hispanic markets; final week is peak |
| **AFCON** | January – February | Late December | January is the key month; group stage generates strong African and diaspora traffic |
| **Asian Cup** | January – February | Late December | Strong South/East Asian market interest; group stage is peak |
| **CONCACAF Gold Cup** | June – July | Late May | North American market; final spikes hardest |
| **CONCACAF Champions Cup** | March – April | Late February | Moderate spike; final week is peak |
| **AFC Champions League** | April – May (final) | Late March | Asian market; knockout rounds generate biggest traffic |
| **CAF Champions League** | May (final) | Late April | African market; final week is peak |
| **Copa Libertadores** | October – November (final) | Late September | South American market; final is the single biggest spike |
| **Copa Sudamericana** | October – November (final) | Late September | Smaller than Libertadores; final week spikes |
| **Club World Cup** | June – July (expanded 2025 format) | 3 weeks before first match | New expanded format; traffic pattern still establishing — verify on Trends each year |
| **Premier League** | August (season launch) + May (title run-in) | Late July / Late April | Two peaks per season; August launch and May title race are largest; transfer deadline day also spikes |
| **La Liga** | August (season launch) + April–May (title run-in) | Late July / Late March | Real Madrid vs Barcelona El Clásico dates generate standalone spikes |
| **Bundesliga** | August (season launch) + April (title run-in) | Late July / Late March | Der Klassiker (Bayern vs Dortmund) generates standalone spikes |
| **Serie A** | August (season launch) + April–May (title run-in) | Late July / Late March | Derby della Madonnina and Derby d'Italia generate standalone spikes |
| **Ligue 1** | August (season launch) + April–May (title run-in) | Late July / Late March | PSG dominance makes title race less of a traffic driver; UCL knockout rounds spike Ligue 1 player traffic |
| **MLS** | February–March (season launch) + October–November (playoffs) | Late January / Early October | MLS Cup Final is the single biggest traffic event; Eastern/Western Conference finals also spike |
| **EFL Championship** | August (season launch) + April–May (promotion run-in) | Late July / Late March | Play-off Final at Wembley is the biggest EFL traffic spike of the year |
| **Scottish Premiership** | August (season launch) + April–May (title run-in) | Late July / Late March | Old Firm Derby dates generate standalone spikes regardless of season phase |
| **Primeira Liga** | August (season launch) + April–May (title run-in) | Late July / Late March | Porto vs Benfica O Clássico generates standalone spikes |
| **Saudi Pro League** | August (season launch) + spring (title run-in) | Late July / Late March | High traffic driven by high-profile player signings; transfer windows spike harder than match traffic |
| **Brazilian Serie A** | April (season launch) + November–December (title run-in) | Late March / Late October | Brazilian calendar runs April–December; Brasileirão title race is peak |
| **Argentine Primera División** | February (Apertura) + July (Clausura) | Late January / Late June | Two-tournament format; Superclásico (Boca vs River) generates standalone spikes |
| **A-League** | October (season launch) + April–May (finals) | Late September / Late March | A-League Finals Series is the biggest traffic event |
| **FA Cup** | January (third round) + April–May (semi/final) | Late December / Late March | Final at Wembley is the biggest domestic cup traffic spike |
| **Carabao Cup** | January (semi-finals) + February–March (final) | Late December | Final at Wembley is the peak; earlier rounds generate low traffic |
| **Copa del Rey** | April–May (semi/final) | Late March | Final is the peak; Real Madrid and Barcelona involvement multiplies traffic |
| **DFB Pokal** | April–May (semi/final) | Late March | Final in Berlin is the peak |
| **Coppa Italia** | April–May (semi/final) | Late March | Final is the peak |
| **Coupe de France** | April–May (semi/final) | Late March | Final is the peak; PSG involvement dominates search traffic |
| **Women's Super League** | September (season launch) + April–May (title run-in) | Late August / Late March | WSL Final Day spike; Chelsea dominance has historically reduced title race traffic |
| **UEFA Women's Champions League** | April–May (semi/final) | Late March | Final is the peak |

---

#### 🏏 Cricket — Seasonal Peak Calendar

| Competition | Google Trends Peak Period | Start Publishing | Seasonal Note |
|---|---|---|---|
| **IPL** | March – May (full tournament) | **January (auction)** | Auction in January is first major traffic spike; player retentions and auction day generate huge search volume — start auction content 2 weeks before auction date. Tournament itself peaks mid-April through final |
| **ICC T20 World Cup** | Tournament month (varies by year) | 4 weeks before first match | June 2024 pattern; host country determines regional traffic shape |
| **ICC ODI World Cup** | Tournament month (varies — Oct–Nov 2023 pattern) | 4 weeks before first match | India's involvement multiplies global traffic; host country drives first spike |
| **ICC Champions Trophy** | Tournament month (varies) | 4 weeks before first match | Smaller than World Cup but strong; India vs Pakistan fixture is the single biggest traffic spike |
| **ICC Test Championship** | Final (June, Lord's) | Late April | Low sustained traffic during cycle; Final week spikes hard |
| **The Ashes** | When series starts (varies) | 3 weeks before first Test | England vs Australia generates the strongest bilateral cricket traffic globally; first Test is the biggest spike |
| **Border-Gavaskar Trophy** | When series starts (varies) | 3 weeks before first Test | India vs Australia generates massive Indian market traffic; any series involving India in Australia peaks in November–December |
| **Asia Cup** | Tournament month (varies — August–September pattern) | 3 weeks before first match | India vs Pakistan group stage fixture is the biggest standalone traffic event in cricket |
| **BBL** | December – January (Australian summer) | Late November | Australian summer; Christmas/New Year fixtures generate the biggest spikes |
| **PSL** | February – March | Late January | Pakistani market dominates; final is the peak |
| **The Hundred** | July – August | Late June | UK summer; men's and women's competitions run simultaneously; first week and final are biggest spikes |
| **SA20** | January – February | Late December | South African market; final is the peak |
| **ILT20** | January – February | Late December | UAE/South Asian market; final is the peak |
| **CPL** | August – September | Late July | Caribbean and South Asian diaspora market; final is the peak |
| **MLC** | July | Late June | US market; new tournament — traffic still growing; verify on Trends each year |
| **Bilateral Series** | When series starts | 2 weeks before first match | Traffic is entirely driven by teams involved; any India bilateral series generates 5–10× more traffic than others |

---

#### 🎾 Tennis — Seasonal Peak Calendar

| Competition | Google Trends Peak Period | Start Publishing | Seasonal Note |
|---|---|---|---|
| **Australian Open** | January (tournament fortnight) | Late December | First Grand Slam of the year; year's first spike; men's and women's finals are the two biggest days |
| **French Open (Roland Garros)** | Late May – early June | Early May | Clay court season peak; Nadal/Alcaraz/Swiatek involvement historically drives the biggest spikes |
| **Wimbledon** | Late June – early July | Early June | The single highest-traffic tennis event of the year globally; first Monday (Day 1) and finals weekend are the two biggest spikes |
| **US Open** | Late August – early September | Early August | Second-highest tennis traffic event; night sessions and New York backdrop drive engagement |
| **ATP Finals (Nitto ATP Finals)** | November | Late October | Season-ending event; traffic is significant but below Grand Slams |
| **WTA Finals** | October – November | Early October | Strong but below ATP Finals in global search volume |
| **Indian Wells** | March | Late February | "Fifth Slam" in tennis; strong attendance and search traffic; combined men's and women's event |
| **Miami Open** | March – April | Mid-March | Back-to-back with Indian Wells; traffic slightly lower but still strong Masters-level event |
| **Madrid Open** | May | Late April | Clay season; high traffic ahead of Roland Garros |
| **Italian Open (Rome)** | May | Late April | Clay season; final week before Roland Garros — very strong traffic |
| **Canadian Open** | August | Late July | Hard court season tune-up for US Open; strong traffic |
| **Cincinnati Open** | August | Late July | Final Masters event before US Open; strong traffic |
| **Monte-Carlo** | April | Late March | Clay season opener; lower than Madrid/Rome but signals the clay swing |
| **Shanghai Masters** | October | Late September | Biggest Asian tennis event; strong Asian market traffic |
| **Paris Masters** | October – November | Mid-October | Season-ending event before ATP Finals; strong traffic |
| **Davis Cup** | November (Finals) | Late October | Team competition; interest spikes around countries in contention |
| **Billie Jean King Cup** | November (Finals) | Late October | Women's team competition; lower traffic than Davis Cup |
| **Laver Cup** | September | Late August | Exhibition-style but generates strong traffic; Team World vs Team Europe |
| **Next Gen ATP Finals** | November | Late October | Lower traffic; niche interest in emerging players |
| **Queen's Club Championships** | June | Late May | Wimbledon warm-up; strong UK grass court traffic |
| **Halle Open** | June | Late May | Wimbledon warm-up; strong German market traffic |
| **Barcelona Open** | April | Late March | Clay season; strong Spanish market traffic |

---

**content-calendar.md — How to Update This Table**

When Keyword Discovery Agent finds a seasonal peak that is NOT already in this table, or when a known date shifts year-on-year, the orchestrator should:
1. Note the update at the bottom of `keyword-brief.md` in a section called `## Calendar Update Needed`
2. Ravi then adds or corrects the row in the SKILL.md table above
3. The table is the single source of truth — agents never re-research a competition already logged here

---

### Orchestrator — Topical Authority Check (MANDATORY before every pipeline run)

Before running the pipeline, the orchestrator checks:

1. **Does a hub page exist for this topic?**
   - Search `sportspherearena.com` for a hub page covering the parent topic
   - If YES → confirm the hub URL and add it to the Also Read list for this article
   - If NO → flag to Ravi: *"⚠️ No hub page found for [topic]. Recommend creating one before publishing spoke articles."*

2. **How many spokes already exist for this hub?**
   - Count existing articles on the same topic (same tournament/team/player)
   - Report: *"[N] spoke articles already exist for this topic"*
   - If 0 spokes exist → flag: *"This will be the first article on this topic — consider creating a hub page first for maximum topical authority"*

3. **Topical gap check**
   - Based on the research, flag 2–3 related article ideas that would strengthen the cluster
   - Output in `brief.md` as: `## Topical Cluster — Recommended Next Articles`

### Current Hub Pages — sportspherearena.com

**URL structure:** `sportspherearena.com/[sport]/[competition-slug]/`

#### ⚽ Football

| Hub Topic | URL | Status |
|---|---|---|
| Football (main) | sportspherearena.com/football/ | ✅ Exists |
| Football Feature & Analysis | sportspherearena.com/football/feature-analysis/ | ⚠️ Recommended |
| Football Match & Statistical Analysis | sportspherearena.com/football/match-statistical-analysis/ | ⚠️ Recommended |
| Football Weekly Stats | sportspherearena.com/football/weekly-stats/ | ⚠️ Recommended |
| Premier League | sportspherearena.com/football/premier-league/ | ⚠️ Recommended |
| La Liga | sportspherearena.com/football/la-liga/ | ⚠️ Recommended |
| Bundesliga | sportspherearena.com/football/bundesliga/ | ⚠️ Recommended |
| Ligue 1 | sportspherearena.com/football/ligue-1/ | ⚠️ Recommended |
| Serie A | sportspherearena.com/football/serie-a/ | ⚠️ Recommended |
| MLS | sportspherearena.com/football/mls/ | ⚠️ Recommended |
| EFL Championship | sportspherearena.com/football/efl-championship/ | ⚠️ Recommended |
| Scottish Premiership | sportspherearena.com/football/scottish-premiership/ | ⚠️ Recommended |
| Primeira Liga | sportspherearena.com/football/primeira-liga/ | ⚠️ Recommended |
| Saudi Pro League | sportspherearena.com/football/saudi-pro-league/ | ⚠️ Recommended |
| Argentine Primera División | sportspherearena.com/football/argentine-primera-division/ | ⚠️ Recommended |
| Brazilian Serie A | sportspherearena.com/football/brazilian-serie-a/ | ⚠️ Recommended |
| A-League | sportspherearena.com/football/a-league/ | ⚠️ Recommended |
| FIFA World Cup 2026 | sportspherearena.com/football/fifa-world-cup-2026/ | ⚠️ Recommended |
| FIFA Women's World Cup | sportspherearena.com/football/fifa-womens-world-cup/ | ⚠️ Recommended |
| UEFA Champions League | sportspherearena.com/football/uefa-champions-league/ | ⚠️ Recommended |
| UEFA Europa League | sportspherearena.com/football/uefa-europa-league/ | ⚠️ Recommended |
| UEFA Conference League | sportspherearena.com/football/uefa-conference-league/ | ⚠️ Recommended |
| UEFA Nations League | sportspherearena.com/football/uefa-nations-league/ | ⚠️ Recommended |
| UEFA European Championship (EURO) | sportspherearena.com/football/euro/ | ⚠️ Recommended |
| UEFA Super Cup | sportspherearena.com/football/uefa-super-cup/ | ⚠️ Recommended |
| UEFA Women's Champions League | sportspherearena.com/football/uefa-womens-champions-league/ | ⚠️ Recommended |
| Copa Libertadores | sportspherearena.com/football/copa-libertadores/ | ⚠️ Recommended |
| Copa Sudamericana | sportspherearena.com/football/copa-sudamericana/ | ⚠️ Recommended |
| FA Cup | sportspherearena.com/football/fa-cup/ | ⚠️ Recommended |
| Carabao Cup | sportspherearena.com/football/carabao-cup/ | ⚠️ Recommended |
| Copa del Rey | sportspherearena.com/football/copa-del-rey/ | ⚠️ Recommended |
| DFB Pokal | sportspherearena.com/football/dfb-pokal/ | ⚠️ Recommended |
| Coppa Italia | sportspherearena.com/football/coppa-italia/ | ⚠️ Recommended |
| Coupe de France | sportspherearena.com/football/coupe-de-france/ | ⚠️ Recommended |
| Copa America | sportspherearena.com/football/copa-america/ | ⚠️ Recommended |
| AFCON | sportspherearena.com/football/afcon/ | ⚠️ Recommended |
| CAF Champions League | sportspherearena.com/football/caf-champions-league/ | ⚠️ Recommended |
| CONCACAF Champions Cup | sportspherearena.com/football/concacaf-champions-cup/ | ⚠️ Recommended |
| Gold Cup | sportspherearena.com/football/gold-cup/ | ⚠️ Recommended |
| AFC Champions League | sportspherearena.com/football/afc-champions-league/ | ⚠️ Recommended |
| Club World Cup | sportspherearena.com/football/club-world-cup/ | ⚠️ Recommended |
| Women's Super League | sportspherearena.com/football/womens-super-league/ | ⚠️ Recommended |

#### 🏏 Cricket

| Hub Topic | URL | Status |
|---|---|---|
| Cricket (main) | sportspherearena.com/cricket/ | ✅ Exists |
| Cricket Feature & Analysis | sportspherearena.com/cricket/feature-analysis/ | ⚠️ Recommended |
| Cricket Match & Statistical Analysis | sportspherearena.com/cricket/match-statistical-analysis/ | ⚠️ Recommended |
| Cricket Weekly Stats | sportspherearena.com/cricket/weekly-stats/ | ⚠️ Recommended |
| ICC Test Championship | sportspherearena.com/cricket/icc-test-championship/ | ⚠️ Recommended |
| ICC ODI World Cup | sportspherearena.com/cricket/icc-odi-world-cup/ | ⚠️ Recommended |
| ICC T20 World Cup | sportspherearena.com/cricket/icc-t20-world-cup/ | ⚠️ Recommended |
| ICC Champions Trophy | sportspherearena.com/cricket/icc-champions-trophy/ | ⚠️ Recommended |
| Asia Cup | sportspherearena.com/cricket/asia-cup/ | ⚠️ Recommended |
| The Ashes | sportspherearena.com/cricket/the-ashes/ | ⚠️ Recommended |
| Border-Gavaskar Trophy | sportspherearena.com/cricket/border-gavaskar-trophy/ | ⚠️ Recommended |
| IPL | sportspherearena.com/cricket/ipl/ | ⚠️ Recommended |
| BBL | sportspherearena.com/cricket/bbl/ | ⚠️ Recommended |
| CPL | sportspherearena.com/cricket/cpl/ | ⚠️ Recommended |
| PSL | sportspherearena.com/cricket/psl/ | ⚠️ Recommended |
| The Hundred | sportspherearena.com/cricket/the-hundred/ | ⚠️ Recommended |
| SA20 | sportspherearena.com/cricket/sa20/ | ⚠️ Recommended |
| ILT20 | sportspherearena.com/cricket/ilt20/ | ⚠️ Recommended |
| MLC | sportspherearena.com/cricket/mlc/ | ⚠️ Recommended |
| Bilateral Series | sportspherearena.com/cricket/bilateral-series/ | ⚠️ Recommended |

#### 🎾 Tennis

| Hub Topic | URL | Status |
|---|---|---|
| Tennis (main) | sportspherearena.com/tennis/ | ✅ Exists |
| Tennis Feature & Analysis | sportspherearena.com/tennis/feature-analysis/ | ⚠️ Recommended |
| Tennis Match & Statistical Analysis | sportspherearena.com/tennis/match-statistical-analysis/ | ⚠️ Recommended |
| Tennis Weekly Stats | sportspherearena.com/tennis/weekly-stats/ | ⚠️ Recommended |
| Australian Open | sportspherearena.com/tennis/australian-open/ | ⚠️ Recommended |
| French Open | sportspherearena.com/tennis/french-open/ | ⚠️ Recommended |
| Wimbledon | sportspherearena.com/tennis/wimbledon/ | ⚠️ Recommended |
| US Open | sportspherearena.com/tennis/us-open/ | ⚠️ Recommended |
| Indian Wells | sportspherearena.com/tennis/indian-wells/ | ⚠️ Recommended |
| Miami Open | sportspherearena.com/tennis/miami-open/ | ⚠️ Recommended |
| Monte-Carlo | sportspherearena.com/tennis/monte-carlo/ | ⚠️ Recommended |
| Madrid Open | sportspherearena.com/tennis/madrid-open/ | ⚠️ Recommended |
| Italian Open | sportspherearena.com/tennis/italian-open/ | ⚠️ Recommended |
| Canadian Open | sportspherearena.com/tennis/canadian-open/ | ⚠️ Recommended |
| Cincinnati Open | sportspherearena.com/tennis/cincinnati-open/ | ⚠️ Recommended |
| Shanghai Masters | sportspherearena.com/tennis/shanghai-masters/ | ⚠️ Recommended |
| Paris Masters | sportspherearena.com/tennis/paris-masters/ | ⚠️ Recommended |
| Dubai Tennis Championships | sportspherearena.com/tennis/dubai-tennis-championships/ | ⚠️ Recommended |
| Barcelona Open | sportspherearena.com/tennis/barcelona-open/ | ⚠️ Recommended |
| Halle Open | sportspherearena.com/tennis/halle-open/ | ⚠️ Recommended |
| Queen's Club Championships | sportspherearena.com/tennis/queens-club/ | ⚠️ Recommended |
| China Open | sportspherearena.com/tennis/china-open/ | ⚠️ Recommended |
| ATP Finals | sportspherearena.com/tennis/atp-finals/ | ⚠️ Recommended |
| WTA Finals | sportspherearena.com/tennis/wta-finals/ | ⚠️ Recommended |
| Davis Cup | sportspherearena.com/tennis/davis-cup/ | ⚠️ Recommended |

*Update status as hub pages are created. ⚠️ = recommended but not yet built.*


---


## Pipeline Instructions for Agents

### ⚠️ RESEARCH AGENT — MANDATORY SOURCE LAW
### (this section = Source Verification Policy for Full Pipeline mode — the exact list every "per Source Verification Policy" reference in this skill points to)

The Research Agent MUST follow this law on every single run. No exceptions. No overrides.

**ONLY fetch from the approved sources list defined in the Source Verification Policy section of this skill.**

**⚠️ AGGREGATORS ARE NOT SOURCES — DISCOVERY ONLY, NEVER CITATION:**
Google Trends, Google News, Yahoo Sports, Apple News, Flipboard, Twitter/X, BuzzSumo, and SimilarWeb are aggregators — they surface content that originates on other (often unapproved) sites. They may ONLY be used for: trending status, keyword volume, headline/angle discovery, and traffic benchmarking.
- They may NEVER be cited as a source in research.md or in the article.
- They may NEVER be used to source a factual claim, quote, or stat directly.
- If an aggregator surfaces a fact, angle, or stat, the Research Agent MUST independently verify that exact fact on an approved-list outlet before it can appear in research.md.
- If no approved outlet independently carries the fact, mark it `[RESEARCH GAP — aggregator-only, no approved outlet confirms]` and drop it. Do NOT attribute it to "Google News" / "Twitter" as if those were the source, and do NOT silently reassign it to a different approved outlet that did not actually report it.

Approved source categories:
- Primary Sources (official club/league/board/tour sites)
- Data Sources — Football: Sofascore, FotMob, FBref, WhoScored, The Analyst, Opta, StatsBomb, Transfermarkt, Flashscore, Understat, Capology, FootyStats, 11v11, Soccerway, Squawka, American Soccer Analysis | Cricket: Sofascore, Flashscore, ESPNcricinfo Statsguru, Howstat, CricketArchive, The Analyst, IPL official stats, CricViz, Cricmetric, Cricsheet, StatsCricket, Cricket.com | Tennis: Sofascore, Flashscore, Tennis Abstract, ATP/WTA official stats, The Analyst, Ultimate Tennis Statistics, Open Era, Match Charting Project, Tennis Insight, TennisExplorer, Jeff Sackmann GitHub
- News Aggregators (all sports) — Google News, Yahoo Sports, Apple News, Flipboard — **discovery/angle-finding only, never citable, see AGGREGATORS rule above**
- General Sports News (all sports) — ESPN, BBC Sport, The Guardian, The Times, Telegraph Sport, The Athletic, Sky Sports, Bleacher Report, SI.com
- Football News — Sky Sports, The Athletic, BBC Sport, ESPN, The Times, The Guardian, Telegraph Sport, Bleacher Report, Goal.com, 90min, Football Italia, Planet Football, Marca, AS, L'Equipe, Kicker, MLSSoccer.com, Daily Record Sport, The Scottish Sun Sport, BBC Sport Women's Football, Women's Football Network, UEFA.com, TEAMtalk, Football Insider, GiveMeSport, TalkSport, Mirror Sport, The Sun Sport, Football365, Caught Offside, Sportskeeda (football), calciomercato.com
- Cricket News — ESPNcricinfo, Cricbuzz, ICC Official, Cricket.com, BBC Sport, The Guardian, The Times, The Athletic, NDTV Sports, Hindustan Times Sport, Times of India Sport, Indian Express Sport, Sportskeeda (cricket)
- Tennis News — Tennis World USA, Tennis Now, Tennis365, ESPN, BBC Sport, The Guardian, The Times, The Athletic, Telegraph Sport, Essentially Sports (tennis), Sportskeeda (tennis)
- General Tools — Google Trends, SimilarWeb, BuzzSumo, Twitter/X — **discovery/benchmarking only, never citable, see AGGREGATORS rule above**
- Tier 1 journalism (Fabrizio Romano, David Ornstein, Paul Joyce, Florian Plettenberg, Gianluca Di Marzio)
- Tier 2 journalism — Football: ESPN, The Athletic, Sky Sports, BBC Sport, The Times, The Guardian, Telegraph Sport, James Pearce, Graeme Bailey, Simon Stone | Cricket: ESPNcricinfo, Cricbuzz, BBC Sport, The Guardian, The Times, The Athletic | Tennis: ESPN, BBC Sport, The Guardian, The Times, The Athletic
- Tier 3 journalism — Football: TEAMtalk, Football Insider, Goal.com, 90min, GiveMeSport, TalkSport, Mirror Sport, The Sun Sport, Football365, Caught Offside, Sportskeeda, calciomercato.com, Marca, AS, L'Equipe, Kicker | Cricket: NDTV Sports, Hindustan Times Sport, Times of India Sport, Indian Express Sport, Sportskeeda (cricket) | Tennis: Tennis365, Essentially Sports (tennis), Sportskeeda (tennis) — never sole source

---

#### ⚽ Football — Approved Sources

**Primary (Official Sites):**

| Source | URL |
|---|---|
| Premier League | premierleague.com |
| La Liga | laliga.com |
| Bundesliga | bundesliga.com |
| Ligue 1 | ligue1.com |
| Serie A | legaseriea.it |
| MLS | mlssoccer.com |
| Eredivisie | eredivisie.nl |
| Liga MX | ligamx.net |
| EFL Championship | efl.com |
| EFL League One | efl.com |
| NIFL Premiership | nifootballleague.com |
| Primera A Colombia | dimayor.com.co |
| Super Lig (Turkey) | tff.org |
| Pro League (Belgium) | proleague.be |
| J1 League (Japan) | jleague.jp |
| Scottish Premiership | spfl.co.uk |
| Primeira Liga | ligaportugal.pt |
| Saudi Pro League | slp.com.sa |
| Argentine Primera División | afa.com.ar |
| Brazilian Serie A | cbf.com.br |
| A-League | a-leagues.com.au |
| UEFA | uefa.com |
| FIFA | fifa.com |
| Copa Libertadores / Sudamericana | conmebol.com |
| AFCON / CAF Champions League | cafonline.com |
| CONCACAF Champions Cup / Gold Cup | concacaf.com |
| AFC Champions League | the-afc.com |
| Women's Super League | thefa.com/womens-girls-football/wsl |
| Club sites | arsenal.com, chelseafc.com, liverpoolfc.com, mancity.com, manutd.com, tottenhamhotspur.com, fcbarcelona.com, realmadrid.com, atleticodemadrid.com, acmilan.com, juventus.com, fcbayern.com, bvb.de, psg.fr + all official club sites |

**Data Sources:**

| Source | URL | What For |
|---|---|---|
| Sofascore | sofascore.com | Player ratings, lineups, match stats, form |
| FotMob | fotmob.com | Live scores, lineups, match stats |
| FBref | fbref.com | Advanced stats, xG, progressive passes |
| WhoScored | whoscored.com | Tactical stats, heatmaps, season rankings |
| The Analyst | theanalyst.com | Deep data, tactical analysis |
| Opta | optasports.com | Official football stats |
| StatsBomb | statsbomb.com | Advanced analytics, xG models |
| Transfermarkt | transfermarkt.com | Player market values, transfer history |
| Flashscore | flashscore.com | Scores, results, h2h records |
| Understat | understat.com | xG data, shot maps |
| Capology | capology.com | Player wages, salary data |
| FootyStats | footystats.org | Match stats, team form |
| 11v11 | 11v11.com | Historical football records |
| Soccerway | soccerway.com | Global results, fixtures, standings |
| Squawka | squawka.com | Stats comparisons, player performance |
| American Soccer Analysis | americansocceranalysis.com | MLS xG data, advanced metrics |

**Tier 1 (Confirmed transfers & breaking news):**

| Journalist | Platform |
|---|---|
| Fabrizio Romano | Twitter/X + personal site |
| David Ornstein | The Athletic |
| Paul Joyce | The Times |
| Florian Plettenberg | Sky Sports Germany |
| Gianluca Di Marzio | gianlucadimarzio.com |

**Tier 2 (Reliable reporting):**
ESPN · The Athletic · Sky Sports · BBC Sport · The Times · The Guardian · Telegraph Sport · James Pearce (The Athletic) · Graeme Bailey (TEAMtalk) · Simon Stone (BBC Sport)

**Tier 3 (Corroborating only — never sole source):**
TEAMtalk · Football Insider · Goal.com · 90min · GiveMeSport · TalkSport · Mirror Sport · Daily Mail Sport · Evening Standard Sport · Leicester Mercury / regional club outlets · Marca · AS · L'Equipe · Kicker · Caught Offside

---

#### 🏏 Cricket — Approved Sources

**Primary (Official Sites):**
icc-cricket.com · bcci.tv · ecb.co.uk · cricket.com.au · pcb.com.pk · cricket.co.za · windiescricket.com · srilankacricket.lk · tigercricket.com.bd · nzc.nz · acbafghanistan.com · iplt20.com · thehundred.co.uk · bigbash.com.au · cplt20.com · psl-t20.com · sa20.co.za · ilt20.ae · majorleaguecricket.com · asiancricketcouncil.com

**Data Sources:**

| Source | URL | What For |
|---|---|---|
| Sofascore | sofascore.com | Live scores, player stats |
| Flashscore | flashscore.com | Scores, results, timelines |
| ESPNcricinfo Statsguru | stats.espncricinfo.com | Historical stats, player records |
| Howstat | howstat.com | Career stats, batting/bowling records |
| CricketArchive | cricketarchive.com | Historical match records, scorecards |
| The Analyst | theanalyst.com | Advanced metrics, tactical breakdowns |
| IPL Official Stats | iplt20.com/stats | IPL player and team statistics |
| CricViz | cricviz.com | Advanced analytics, predictive data |
| Cricmetric | cricmetric.com | Player performance metrics |
| Cricsheet | cricsheet.org | Ball-by-ball data, raw match data |
| StatsCricket | stats.icc-cricket.com | ICC official stats, tournament records |
| Cricket.com | cricket.com | News, live scores, player profiles |

**Tier 2 (Reliable reporting):**
ESPNcricinfo · Cricbuzz · BBC Sport · The Guardian · The Times · The Athletic

**Tier 3 (Corroborating only — never sole source):**
NDTV Sports · Hindustan Times Sport · Times of India Sport · Indian Express Sport · Sportskeeda (cricket)

---

#### 🎾 Tennis — Approved Sources

**Primary (Official Sites):**
atptour.com · wtatennis.com · itftennis.com · ausopen.com · rolandgarros.com · wimbledon.com · usopen.org · nittoatpfinals.com · daviscup.com · billiejeankingcup.com · lavercup.com

**Data Sources:**

| Source | URL | What For |
|---|---|---|
| Sofascore | sofascore.com | Live scores, match stats, player ratings |
| Flashscore | flashscore.com | Scores, draws, results, timelines |
| Tennis Abstract | tennisabstract.com | Serve/return stats, surface performance, h2h |
| ATP Official Stats | atptour.com/en/stats | Rankings, match stats, surface records |
| WTA Official Stats | wtatennis.com/stats | Rankings, match stats, surface records |
| The Analyst | theanalyst.com | Advanced metrics, tactical breakdowns |
| Ultimate Tennis Statistics | ultimatetennisstatistics.com | Historical stats, GOAT comparisons |
| Open Era | openera.com | Historical records, all-time stats |
| Match Charting Project | tennisabstract.com/charting | Shot-by-shot data, rally analysis |
| Tennis Insight | tennisinsight.com | Match predictions, form analysis |
| TennisExplorer | tennisexplorer.com | H2H records, surface stats, tournament history |
| Tennis World USA | tennisworldusa.org | Tennis news, tour updates, player interviews |
| Tennis Now | tennisnow.com | ATP/WTA tour news and match updates |
| Jeff Sackmann GitHub | github.com/JeffSackmann | Raw ATP/WTA match data, historical records |

**Tier 2 (Reliable reporting):**
ESPN · BBC Sport · The Guardian · The Times · The Athletic

**Tier 3 (Corroborating only — never sole source):**
Tennis365 · Essentially Sports (tennis) · Sportskeeda (tennis)

⚠️ **SOURCE USAGE GUIDE — MANDATORY FIRST STEP:**
Before researching, check the **📡 Source Usage Guide — When & Why to Use Each Source** below. Confirm which sources apply to the article type you are writing. Do not start researching until you know which sources are required for this article type.

---

### 📡 News Aggregators — All Sports

**⚠️ None of the sources in this table may ever be cited in research.md or in the article, and none may be used as the sole basis for a fact/quote/stat. They are for discovery only — see the AGGREGATORS rule in the Mandatory Source Law above. Any fact found here must be independently confirmed on an approved-list outlet before it's usable.**

| Source | URL | What For |
|---|---|---|
| Google Trends | trends.google.com | Keyword research, trending topics, search interest |
| Google News | news.google.com | Latest breaking news, trending stories |
| Yahoo Sports | sports.yahoo.com | Breaking news, scores, US audience angle |
| Apple News | news.apple.com | Trending curated stories, viral angles |
| Flipboard | flipboard.com | Curated trending sports content |
| Twitter/X | twitter.com / x.com | Official announcements, breaking news |
| BuzzSumo | buzzsumo.com | Content performance, trending stories |
| SimilarWeb | similarweb.com | Competitor traffic analysis |

---

#### Google News
**When:** Every article — Step 1 in Research Agent, right after Google Trends
**Use it for:**
- What is the latest breaking angle on this topic right now?
- What are other sites covering — so you don't miss something important
- Find the freshest quotes and developments before writing
- Spot a trending angle competitors haven't fully covered yet

**Example:** Writing England match preview → Google News shows injury to key player just announced → confirm the injury on an approved-list outlet (e.g. official club site or Tier 1/2 news source) before including it; cite that approved outlet, not Google News

---

#### Yahoo Sports
**When:** Every article — alongside Google News in Step 1
**Use it for:**
- Cross-check breaking news from Google News
- Find US audience angle on the topic
- Additional recent developments not showing on Google News

---

#### Apple News
**When:** Breaking news articles and Feature/Analysis articles only
**Use it for:**
- What curated stories are trending right now
- Which angles are getting the most clicks today
- Find viral content ideas for feature articles

---

#### Flipboard
**When:** Feature & Analysis articles specifically
**Use it for:**
- Curated trending sports content
- What long-form angles have audience demand right now
- Find feature story ideas that are performing well

---

#### Twitter/X
**When:** Breaking news and Transfer articles — check official accounts
**Use it for:**
- Official club/player/league announcements
- Confirmed transfer news from Tier 1 journalists (Romano, Ornstein, Joyce, etc.)
- Real-time breaking news not yet on news sites
- Official statements from managers, players, leagues

---

**Mandatory search order — never skip:**

---

### ⚠️ RESEARCH AGENT — MANDATORY SOURCE ENFORCEMENT — RUNS BEFORE EVERY SEARCH

**RULE 1 — `site:` OPERATOR REQUIRED ON EVERY SEARCH**
Every web search performed by the Research Agent MUST use a `site:` operator locked to an approved domain.
- ✅ Correct: `site:espn.com England vs Spain match preview`
- ✅ Correct: `site:sofascore.com Arsenal vs Chelsea stats`
- ❌ Banned: `England vs Spain match preview` (no `site:` = unapproved sources can appear in results)

Generic searches without a `site:` operator are BANNED in Phase 1. No exceptions.

If no approved source covers a specific data point, mark it `[RESEARCH GAP — no approved source]` in research.md and move on. Do NOT fall back to unapproved sources to fill the gap.

**RULE 2 — SOURCE CITATION FORMAT IN research.md**
Every claim, stat, or quote pulled into research.md MUST be logged in this format:

> **Claim:** [the fact or stat]
> **Source:** [Source Name] — [exact URL] — [✅ APPROVED / ❌ UNAPPROVED]

Any ❌ UNAPPROVED entry in research.md = **Gate 1 FAIL**. Research Agent must replace it with data from an approved source before the pipeline continues. If no approved source exists, mark `[RESEARCH GAP]` and move on.

**RULE 3 — SOURCE AUDIT BEFORE COMPLETING research.md**
Before marking research.md COMPLETE, the Research Agent must run a source audit:
1. List every source used in the research
2. Check each against the approved sources list
3. Flag any not on the list as ❌ UNAPPROVED
4. Replace or remove every ❌ source before outputting research.md

research.md cannot be marked COMPLETE if any ❌ source remains.

---

**Step 1 — News Aggregators (ALL article types — always first)**

| Source | When | How | What For |
|---|---|---|---|
| Google News | Every article — always first | Search topic on news.google.com | Find the latest breaking angle, trending stories, what other sites are covering right now |
| Yahoo Sports | Every article — always first | Search topic on sports.yahoo.com | Breaking news, scores, latest updates — cross-check with Google News |
| Apple News | Breaking news articles | Search topic on news.apple.com | Trending sports content, curated top stories |
| Flipboard | Feature & Analysis articles | Search topic on flipboard.com | Curated sports stories, trending angles for features |

---

**Step 2 — Sport-Specific News (use the correct sources for the sport)**

**Football:**
| Source | When | How | What For |
|---|---|---|---|
| Sky Sports | All football articles | Search skysports.com | UK breaking news, transfer updates, injury news, match updates |
| 90min | Transfer & News articles | Search 90min.com | Transfer rumours, match updates, player news |
| The Athletic | Feature & Analysis articles | Search theathletic.com | Deep insider analysis, exclusive stories, tactical pieces |
| Bleacher Report | Feature & trending articles | Search bleacherreport.com | Viral angles, trending football stories |
| Football Italia | Serie A articles only | Search football-italia.net | Serie A specific news and analysis |
| Planet Football | Feature & History articles | Search planetfootball.com | Historical football features, viral content, nostalgia pieces |

**Cricket:**
| Source | When | How | What For |
|---|---|---|---|
| Cricbuzz | All cricket articles | Search cricbuzz.com | Breaking cricket news, live scores, ball-by-ball updates, match updates |
| ICC Official | Tournament & international articles | Search icc-cricket.com | Official ICC news, rankings, tournament draws, official statements |
| Cricket.com | All cricket articles | Search cricket.com | General cricket news, live scores, player profiles |

**Tennis:**
| Source | When | How | What For |
|---|---|---|---|
| Tennis World USA | All tennis articles | Search tennisworldusa.org | Tennis news, tour updates, player interviews |
| Tennis Now | All tennis articles | Search tennisnow.com | ATP/WTA tour news, match updates, tournament coverage |

---

**Step 3 — Primary Sources (official sites — always check before writing)**

| Source | When | How | What For |
|---|---|---|---|
| Official league/tour sites | Every article | Go direct to premierleague.com / laliga.com / uefa.com / atptour.com / icc-cricket.com etc | Official standings, confirmed lineups, official statements, tournament draws |
| Official club sites | Match previews, reports, transfers | Go direct to club website | Official injury news, confirmed signings, manager quotes |
| Official player sites/social | Feature & Analysis, transfers | Check official accounts | Confirmed statements, official announcements |

---

**Step 4 — Data Sources (pull from ALL relevant sources for the sport — never limit)**

**Football Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| Sofascore | Every match article | sofascore.com | Player ratings, lineups, live match stats, form guide |
| FotMob | Every match article | fotmob.com | Live scores, lineups, match stats, player ratings |
| FBref | Analysis & Statistical articles | fbref.com | Advanced stats, xG, progressive passes, defensive data, season stats |
| WhoScored | Tactical & Analysis articles | whoscored.com | Tactical stats, heatmaps, season rankings, player scores |
| The Analyst | Deep Analysis articles | theanalyst.com | Advanced tactical data, pressing stats, advanced metrics |
| Opta | All football articles | optasports.com | Official stats, key passes, chances created, official data |
| StatsBomb | Advanced Analysis articles | statsbomb.com | Pressure maps, xG models, advanced analytics |
| Transfermarkt | Transfer articles | transfermarkt.com | Player market values, transfer history, contract expiry dates |
| Flashscore | All match articles | flashscore.com | Live scores, results, h2h records, timeline |
| Understat | Tactical & xG articles | understat.com | xG data, shot maps, deep match analysis |
| Capology | Transfer articles | capology.com | Player wages, salary data, contract values |
| FootyStats | Match Preview articles | footystats.org | Team form, match predictions, league stats, BTTS data |
| 11v11 | Feature & History articles | 11v11.com | Historical records, all-time results, career stats |
| Soccerway | All match articles | soccerway.com | Global results, fixtures, standings, h2h records |
| Squawka | Statistical Analysis articles | squawka.com | Player stat comparisons, performance data |
| American Soccer Analysis | MLS articles only | americansocceranalysis.com | MLS xG data, advanced metrics, team performance |

**Cricket Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| Sofascore | All match articles | sofascore.com | Live scores, player stats, match timeline |
| Flashscore | All match articles | flashscore.com | Scores, results, match timelines |
| ESPNcricinfo Statsguru | Statistical & Analysis articles | stats.espncricinfo.com | Historical stats, player records, career averages |
| Howstat | Statistical & Analysis articles | howstat.com | Career stats, batting/bowling records, h2h data |
| CricketArchive | Historical & Feature articles | cricketarchive.com | Historical match records, scorecards, all-time data |
| The Analyst | Analysis articles | theanalyst.com | Advanced cricket metrics, tactical breakdowns |
| IPL Official Stats | IPL articles only | iplt20.com/stats | IPL player and team statistics, official data |
| CricViz | Statistical Analysis articles | cricviz.com | Advanced analytics, predictive data, ball tracking |
| Cricmetric | Statistical Analysis articles | cricmetric.com | Advanced analytics, player performance metrics |
| Cricsheet | Deep Match Analysis articles | cricsheet.org | Ball-by-ball data, detailed scorecards, raw data |
| StatsCricket | International articles | stats.icc-cricket.com | ICC official stats, tournament records, rankings |
| Cricket.com | All cricket articles | cricket.com | News, live scores, match updates, player profiles |

**Tennis Data Sources:**
| Source | When | How | What For |
|---|---|---|---|
| Sofascore | All match articles | sofascore.com | Live scores, match stats, player ratings |
| Flashscore | All match articles | flashscore.com | Scores, draws, results, timelines |
| Tennis Abstract | All tennis articles | tennisabstract.com | Serve/return stats, surface performance, h2h records |
| ATP Official Stats | ATP articles | atptour.com/en/stats | Rankings, match stats, surface records |
| WTA Official Stats | WTA articles | wtatennis.com/stats | Rankings, match stats, surface records |
| The Analyst | Analysis articles | theanalyst.com | Advanced tennis metrics, tactical breakdowns |
| Ultimate Tennis Statistics | Feature & GOAT articles | ultimatetennisstatistics.com | Historical stats, GOAT comparisons, career records |
| Open Era | Historical & GOAT articles | openera.com | Historical records, all-time stats, era comparisons |
| Match Charting Project | Match Analysis articles | tennisabstract.com/charting | Shot-by-shot data, rally analysis, pattern breakdowns |
| Tennis Insight | Match Preview articles | tennisinsight.com | Match predictions, form analysis, betting context |
| TennisExplorer | Match Preview & Analysis articles | tennisexplorer.com | H2H records, surface stats, tournament history |
| Jeff Sackmann GitHub | Historical & Statistical articles | github.com/JeffSackmann | Raw ATP/WTA match data, historical records |

---

**Step 5 — General Tools**

| Source | When | How | What For |
|---|---|---|---|
| Google Trends | Every article — before writing | trends.google.com | Check if topic is trending, find best keyword variation, discover related queries |
| Twitter/X | Breaking news & Transfer articles | Check official club/player/league accounts | Official announcements, confirmed news, real-time updates |
| BuzzSumo | Feature & Analysis articles | buzzsumo.com | Check what similar content is performing well, find viral angles |
| SimilarWeb | SEO research | similarweb.com | Benchmark competitor traffic, find content gaps |

---

**Step 6 — Tier 1 Journalism (Transfers & Breaking News only)**

| Source | When | How | What For |
|---|---|---|---|
| Fabrizio Romano | Transfer articles | Check Twitter/X + personal site | Confirmed transfer news — "here we go" = confirmed deal |
| David Ornstein | Transfer articles (Premier League) | Check Twitter/X + The Athletic | Premier League transfer confirmation |
| Paul Joyce | Transfer articles (Premier League) | Check Twitter/X + The Times | Premier League transfer confirmation |
| Florian Plettenberg | Transfer articles (Bundesliga) | Check Twitter/X + Sky Sports Germany | Bundesliga transfer confirmation |
| Gianluca Di Marzio | Transfer articles (Serie A) | Check Twitter/X + gianlucadimarzio.com | Serie A transfer confirmation |

---

**Step 7 — Tier 2 Journalism (Reliable reporting & context)**

Use when: Tier 1 has no coverage, need broader context, need quotes, need match reaction

| Source | When | How | What For |
|---|---|---|---|
| ESPN | All sports | Search espn.com | Broad sports coverage, match reports, analysis |
| The Athletic | Football & Tennis | Search theathletic.com | Deep analysis, insider reporting, exclusive quotes |
| Sky Sports | Football | Search skysports.com | UK football news, transfer updates, match coverage |
| BBC Sport | All sports | Search bbc.com/sport | UK sports coverage, reliable reporting |
| The Times | Football | Search thetimes.co.uk | Premium football journalism, transfer news |
| The Guardian | All sports | Search theguardian.com/sport | Long-form sports journalism, analysis pieces |
| Telegraph Sport | Football | Search telegraph.co.uk/sport | Premium football coverage, tactical analysis |

---

**Step 8 — Tier 3 Journalism (Corroborating only — NEVER sole source)**

Use ONLY when: Tier 1 and Tier 2 have no coverage AND you need corroboration
NEVER use as the only source for any claim

**Football:**

| Source | When | How | What For |
|---|---|---|---|
| TEAMtalk | Transfer articles — corroboration only | Search teamtalk.com | Rumour corroboration, transfer speculation |
| Football Insider | Transfer & News articles — corroboration only | Search footballinsider247.com | Transfer rumours, wage and contract speculation |
| Goal.com | All football articles — corroboration only | Search goal.com | General football news, transfer rumours |
| 90min | Transfer & News articles — corroboration only | Search 90min.com | Transfer rumours, match updates |
| GiveMeSport | All football articles — corroboration only | Search givemesport.com | Transfer rumours, general football coverage |
| TalkSport | All football articles — corroboration only | Search talksport.com | Rumour corroboration, pundit opinion |
| Mirror Sport | All football articles — corroboration only | Search mirror.co.uk/sport | Transfer rumours, general match coverage |
| Marca | La Liga articles — corroboration only | Search marca.com | Spanish football rumours, Real Madrid / Atletico coverage |
| AS | La Liga articles — corroboration only | Search as.com | Spanish football rumours, transfer speculation |
| L'Equipe | Ligue 1 articles — corroboration only | Search lequipe.fr | French football rumours, PSG coverage |
| Kicker | Bundesliga articles — corroboration only | Search kicker.de | German football rumours, Bundesliga coverage |
| Caught Offside | Transfer articles — corroboration only | Search caughtoffside.com | Transfer rumour corroboration |

**Cricket:**

| Source | When | How | What For |
|---|---|---|---|
| NDTV Sports | Indian cricket articles — corroboration only | Search sports.ndtv.com | Indian cricket news, BCCI updates |
| Hindustan Times Sport | Indian cricket articles — corroboration only | Search hindustantimes.com/cricket | Indian cricket rumours, squad speculation |
| Times of India Sport | Indian cricket articles — corroboration only | Search timesofindia.com/sports | Indian cricket news, selection rumours |
| Sportskeeda | All cricket articles — corroboration only | Search sportskeeda.com/cricket | General cricket coverage, rumour corroboration |

**Tennis:**

| Source | When | How | What For |
|---|---|---|---|
| Tennis365 | All tennis articles — corroboration only | Search tennis365.com | Tennis news, player rumours, tour updates |
| Essentially Sports | Feature & GOAT articles — corroboration only | Search essentiallysports.com/tennis | Viral tennis angles, player feature corroboration |
| Sportskeeda | All tennis articles — corroboration only | Search sportskeeda.com/tennis | General tennis coverage, rumour corroboration |

**Hard rules:**
- **User-provided source stand-down** — if the user has directly pasted/provided the source content themselves (e.g. a journalist's X post, quotes, an announcement), do NOT independently fetch or merge in other outlets' separate reporting on the same story. Treat the user's pasted content as the factual basis and skip independent source-gathering for this topic. Only pull in additional approved sources if the pasted content is genuinely insufficient to reach the required word count/structure — and even then, keep it clearly supplementary (e.g. tournament context, player background), never a substitute for or addition to the actual news claims provided.
- Any source NOT in the approved list → do not use it
- Any claim that cannot be traced to an approved source → mark `[UNVERIFIABLE]` and drop it
- Never invent a source. Never attribute a claim to an unlisted site.
- Label every claim in research.md: `[Primary]`, `[T1]`, `[T2]`, `[T3]`, `[Data]`

---

### Research Agent — Full Pipeline

⚠️ **SOURCE LAW — MANDATORY ON EVERY RUN. NO EXCEPTIONS.**

**ONLY fetch from the approved sources list. Do not use any site not listed below.**

### ⚠️ MANDATORY RULES — RESEARCH AGENT

These rules are NON-NEGOTIABLE and must be followed on every single pipeline run:

1. **News aggregators first** — Before any other research, check Google News and Yahoo Sports for the topic. This catches the latest angle, breaking developments, and trending stories that may shape the article's framing. **⚠️ Discovery only — never citation.** Any fact, stat, or quote surfaced this way must be independently confirmed on an approved-list outlet before it can appear in research.md or the article. If no approved outlet confirms it, mark `[RESEARCH GAP — aggregator-only]` and drop it.
2. **Sky Sports / The Athletic / Bleacher Report** — Check these for any insider analysis or exclusive angles on the topic before writing begins.
3. **Sport-specific news check** — For cricket topics, check Cricbuzz. For tennis topics, check Tennis World USA or Tennis Now. For football, check 90min and Sky Sports. This is mandatory.
4. **Every stat must be verified** — Every single statistic in research.md must be traced to an approved source. Label every claim: [Primary], [T1], [T2], [T3], [Data]. Claims marked [UNVERIFIABLE] must be dropped immediately.
5. **Data sources for analysis articles** — Use as many approved sources as needed to ensure full accuracy. Pull from every relevant approved source available for the topic. The goal is accuracy and depth — not a minimum count. Never limit research to save time.
6. **Historical records** — For career retrospectives, rivalry features and GOAT debates, check 11v11, Open Era, Jeff Sackmann GitHub, and Ultimate Tennis Statistics. These are mandatory for historical accuracy.
7. **Transfer articles** — Must check Capology for wage data and Transfermarkt for market value. Both are mandatory for transfer articles.
8. **MLS articles** — Must check American Soccer Analysis for xG data in addition to standard sources.
9. **No invented stats** — If a stat cannot be verified from an approved source, it is dropped. Never estimate or approximate a statistic.
10. **Twitter/X check** — For breaking news articles, check official club/league/player Twitter/X accounts for the latest official statements before writing.

**Mandatory search order — follow every time:**
1. **Google News / Yahoo Sports** — latest angle and breaking news first
2. **Primary** — official club / league / board / tour sites
3. **Data Sources** — for all stats, form, h2h, standings
4. **Tier 1** — for confirmed transfers and breaking news
5. **Tier 2** — for reliable reporting and context
6. **Tier 3** — only when Tier 1/2 unavailable — never sole source

---

#### ⚽ Football — Approved Sources

**Primary (Official Sites):**

| League / Tournament | Official Source |
|---|---|
| Premier League | premierleague.com |
| La Liga | laliga.com |
| Bundesliga | bundesliga.com |
| Ligue 1 | ligue1.com |
| Serie A | legaseriea.it |
| MLS | mlssoccer.com |
| Eredivisie | eredivisie.nl |
| Liga MX | ligamx.net |
| EFL Championship | efl.com |
| EFL League One | efl.com |
| NIFL Premiership | nifootballleague.com |
| Primera A Colombia | dimayor.com.co |
| Super Lig (Turkey) | tff.org |
| Pro League (Belgium) | proleague.be |
| J1 League (Japan) | jleague.jp |
| Scottish Premiership | spfl.co.uk |
| Primeira Liga | ligaportugal.pt |
| Saudi Pro League | slp.com.sa |
| Argentine Primera División | afa.com.ar |
| Brazilian Serie A | cbf.com.br |
| A-League | a-leagues.com.au |
| UEFA (all UEFA competitions) | uefa.com |
| FIFA (all FIFA competitions) | fifa.com |
| Copa Libertadores / Copa Sudamericana | conmebol.com |
| AFCON / CAF Champions League | cafonline.com |
| CONCACAF Champions Cup / Gold Cup | concacaf.com |
| AFC Champions League | the-afc.com |
| Women's Super League | thefa.com/womens-girls-football/wsl |

- Club sites: arsenal.com · chelseafc.com · liverpoolfc.com · mancity.com · manutd.com · tottenhamhotspur.com · fcbarcelona.com · realmadrid.com · atleticodemadrid.com · acmilan.com · juventus.com · fcbayern.com · bvb.de · psg.fr (and all other official club sites)

**Data Sources:**
- Sofascore (sofascore.com) — player ratings, lineups, match stats, form
- FotMob (fotmob.com) — live scores, lineups, match stats, player ratings
- FBref (fbref.com) — advanced stats, xG, progressive passes, defensive data
- WhoScored (whoscored.com) — tactical stats, heatmaps, season rankings
- The Analyst (theanalyst.com) — deep data, tactical analysis, advanced metrics
- Opta (optasports.com) — official football stats, key passes, chances created
- StatsBomb (statsbomb.com) — advanced analytics, pressure maps, xG models
- Transfermarkt (transfermarkt.com) — player market values, transfer history
- Flashscore (flashscore.com) — scores, results, h2h records
- Understat (understat.com) — xG data, shot maps, deep match analysis
- Capology (capology.com) — player wages, salary data, contract values
- FootyStats (footystats.org) — match stats, team form, predictions, league data
- 11v11 (11v11.com) — historical football records, results, all-time data
- Soccerway (soccerway.com) — global results, fixtures, standings, head-to-head
- Squawka (squawka.com) — stats comparisons, player performance, match data
- American Soccer Analysis (americansocceranalysis.com) — MLS specific xG data, advanced metrics

**Tier 1 (Confirmed transfers & breaking news):**
- Fabrizio Romano · David Ornstein (The Athletic) · Paul Joyce (The Times) · Florian Plettenberg (Sky Sports Germany) · Gianluca Di Marzio

**Tier 2 (Reliable reporting):**
- ESPN · The Athletic · Sky Sports · BBC Sport · The Times · The Guardian · Telegraph Sport · James Pearce (The Athletic) · Graeme Bailey (TEAMtalk) · Simon Stone (BBC Sport)

**Tier 3 (Corroborating only — never sole source):**
- TEAMtalk · Football Insider · Goal.com · 90min · GiveMeSport · TalkSport · Mirror Sport · Daily Mail Sport · Evening Standard Sport · Leicester Mercury / regional club outlets · Marca · AS · L'Equipe · Kicker · Caught Offside

---

#### 🏏 Cricket — Approved Sources

**Primary (Official Sites):**
- icc-cricket.com · bcci.tv · ecb.co.uk · cricket.com.au · pcb.com.pk · cricket.co.za · windiescricket.com · srilankacricket.lk · tigercricket.com.bd · nzc.nz · acbafghanistan.com · iplt20.com · thehundred.co.uk · bigbash.com.au · cplt20.com · psl-t20.com · sa20.co.za · ilt20.ae · majorleaguecricket.com · asiancricketcouncil.com

**Data Sources:**
- Sofascore (sofascore.com) — live scores, player stats
- Flashscore (flashscore.com) — scores, results, timelines
- ESPNcricinfo Statsguru (stats.espncricinfo.com) — historical stats, player records
- Howstat (howstat.com) — career stats, batting/bowling records, h2h data
- CricketArchive (cricketarchive.com) — historical match records, scorecards
- The Analyst (theanalyst.com) — cricket advanced metrics, tactical breakdowns
- IPL official stats (iplt20.com/stats) — IPL player and team statistics
- CricViz (cricviz.com) — advanced cricket analytics, predictive data, ball tracking
- Cricmetric (cricmetric.com) — advanced cricket analytics, player performance metrics
- Cricsheet (cricsheet.org) — ball-by-ball data, detailed match scorecards, raw cricket data
- StatsCricket (stats.icc-cricket.com) — ICC official stats, tournament records, rankings
- Cricket.com (cricket.com) — news, live scores, match updates, player profiles

**Tier 2 (Reliable reporting):**
- ESPNcricinfo · Cricbuzz · BBC Sport · The Guardian · The Times · The Athletic

**Tier 3 (Corroborating only — never sole source):**
- NDTV Sports · Hindustan Times Sport · Times of India Sport · Indian Express Sport · Sportskeeda (cricket)

---

#### 🎾 Tennis — Approved Sources

**Primary (Official Sites):**
- atptour.com · wtatennis.com · itftennis.com · ausopen.com · rolandgarros.com · wimbledon.com · usopen.org · nittoatpfinals.com · daviscup.com · billiejeankingcup.com · lavercup.com

**Data Sources:**
- Sofascore (sofascore.com) — live scores, match stats, player ratings
- Flashscore (flashscore.com) — scores, draws, results, timelines
- Tennis Abstract (tennisabstract.com) — serve/return stats, surface performance, h2h
- ATP official stats (atptour.com/en/stats) — rankings, match stats, surface records
- WTA official stats (wtatennis.com/stats) — rankings, match stats, surface records
- The Analyst (theanalyst.com) — tennis advanced metrics, tactical breakdowns
- Ultimate Tennis Statistics (ultimatetennisstatistics.com) — historical stats, GOAT comparisons
- Open Era (openera.com) — historical tennis records, all-time stats, era comparisons
- Match Charting Project (tennisabstract.com/charting) — detailed shot-by-shot data, rally analysis
- Tennis Insight (tennisinsight.com) — match predictions, form analysis, betting context for previews
- TennisExplorer (tennisexplorer.com) — h2h records, surface stats, tournament history
- Tennis World USA (tennisworldusa.org) — tennis news, tour updates, player interviews
- Tennis Now (tennisnow.com) — ATP/WTA tour news and match updates
- Jeff Sackmann GitHub (github.com/JeffSackmann) — raw ATP/WTA match data, historical records, powers Tennis Abstract

**Tier 2 (Reliable reporting):**
- ESPN · BBC Sport · The Guardian · The Times · The Athletic

**Tier 3 (Corroborating only — never sole source):**
- Tennis365 · Essentially Sports (tennis) · Sportskeeda (tennis)

---

**General Research Tools (all sports):**
- Google Trends (trends.google.com) — keyword research, trending topics, search interest over time
- SimilarWeb (similarweb.com) — competitor traffic analysis, audience insights, content benchmarking
- Twitter/X official accounts (twitter.com/x.com) — breaking news, official club/player/league announcements
- BuzzSumo (buzzsumo.com) — content performance tracking, trending stories, social engagement data

**News Aggregators (all sports):**
- Google News (news.google.com) — trending sports stories, latest breaking news across all sports
- Yahoo Sports (sports.yahoo.com) — breaking news, scores, analysis across all sports
- Apple News (news.apple.com) — trending sports content, curated stories
- Flipboard (flipboard.com) — curated sports news, trending topics

**Hard rules:**
- Any source NOT in the approved list → do not use it
- Any claim that cannot be traced to an approved source → mark `[UNVERIFIABLE]` and drop it immediately
- Label every claim in research.md: `[Primary]`, `[T1]`, `[T2]`, `[T3]`, `[Data]`
- Never invent a source. Never attribute a claim to an unlisted site.

**Output: `research.md`**

Every `research.md` must include this block at the top, before any research content:

```
## Trends Status at Research Time
- **Status:** [Rising / Stable / Falling]
- **Peak Search Period:** [from keyword-brief.md]
- **Change since keyword-brief.md:** [No change / Changed — was [X], now [Y]]
- **New related queries since keyword-brief.md:** [list any, or "None"]
- **Timing flag:** [None / ⚠️ TIMING RISK — status changed to Falling — article angle or publish speed may need adjusting]
```

If keyword was supplied via `--keyword` and no keyword-brief.md exists → Research Agent runs Google Trends Step 1 itself and fills this block before proceeding.

**Gate 1 check before passing to Writer Agent:**
- [ ] research.md exists and is marked COMPLETE
- [ ] Trends Status block present at top of research.md
- [ ] Minimum 3 verified sources — all from the approved list
- [ ] Every claim labelled with source tier
- [ ] No `[UNVERIFIABLE]` claims present
- [ ] Layer 1 data (form, h2h, stats) present for preview/report articles
- [ ] Layer 2 team news present or clearly marked as unconfirmed

If Gate 1 fails → Research Agent reruns. Do not proceed.

---

### Writer Agent

### ⚠️ MANDATORY RULES — WRITER AGENT

These rules are NON-NEGOTIABLE and must be followed on every single article:

0. **User-pasted content is the sole factual basis** — If the user has directly pasted or provided the topic/source content themselves (e.g. an X post, quotes, an announcement), write the article strictly from what was provided. Do not merge in other outlets' separate reporting on the same topic, do not substitute a different angle, and do not supplement with unrelated "similar news" content. If the pasted content alone isn't enough to hit the required word count/structure, additional approved sources may be used only for supplementary context (tournament background, player history) — never to add to or alter the actual news claims given.
1. **Author assignment is mandatory** — Every article must have the correct author assigned from the Author Roster. Match the article category to the correct author. Never skip the byline.
2. **Never expose internal source tags/plumbing in article prose** — The tier labels used internally in research.md (`[Primary]`, `[Data]`, `[T1]`, `[T2]`, `[T3]`) and raw Data Source names (Sofascore, FotMob, FBref, Opta, StatsBomb, Transfermarkt, etc.) exist for internal verification only and must NEVER appear in the article text in any form — no "(Data — FotMob)", no "Primary source: FotMob", nothing. Write the stat as a plain journalistic fact instead — e.g. "Haaland has scored 9 goals in his last 6 appearances," never "FotMob data shows Haaland has scored 9 goals in his last 6 appearances" or "(Data — FotMob)." This applies in every category, especially Match Preview and Match Report, where this leak happens most.
   - **Named citations ("According to [Source]...") are ONLY used in News and Transfer categories** — using ANY source from the approved News/Journalism/Tier 1/Tier 2/Tier 3 lists (e.g. ESPN, Fabrizio Romano, Sky Sports, The Athletic, BBC Sport, Marca, David Ornstein, TEAMtalk, and every other name on the full approved list per sport — not limited to those examples). Do NOT use "According to..." phrasing in Match Preview, Match Report, Feature/Analysis, Match & Statistical Analysis, or any other category — in those categories, state facts plainly without naming the source inline; Data Sources and Primary sources back the fact internally but are never named in the copy.
3. **Analysis article templates** — For Feature/Analysis articles, follow the Feature/Analysis template from the Analysis Article Idea Templates section. For Match & Statistical Analysis articles, follow the Match & Statistical Analysis template. Never write these categories without referencing the templates.
4. **Feature vs Analysis distinction** — Feature articles are storytelling/narrative-driven. Analysis articles are opinion-led. Never mix these up. Check the category before writing.
5. **Hub page internal link is mandatory** — Every article must contain at least 1 internal link to its hub page in the first 3 paragraphs. Use keyword-rich anchor text. This cannot be skipped.
6. **Internal links = sportspherearena.com only** — Never link to competitor sites in the article body. Also Read blocks must only contain sportspherearena.com URLs.
7. **Weekly stats articles** — Follow the Weekly Stats Series recurring format. Title format: [Stat] — [League] Week [X] [Season]. Word count: 600+ words. Author: Daniel Cross (Football), Akos (Tennis), Rahul Sharma (Cricket).
8. **Competitor gap is the lead angle** — Always read the Competitor Gap from keyword-brief.md before writing. The article must visibly go deeper than what competitors published on the same topic.
9. **No opinion in Match & Statistical Analysis** — This category is data only. No opinion, no argument, no "I think". Pure facts and numbers.
10. **Opinion is mandatory in Feature/Analysis** — This category must have a clear argument or point of view. Do not write a neutral feature article — take a position and defend it.
11. **Tournament context is mandatory** — Every match article must mention the competition/tournament it belongs to and link to the relevant hub page.

---

## ⚡ COMPETITOR GAP INSTRUCTION — READ BEFORE WRITING

Before writing a single word, read `keyword-brief.md` and find the **Competitor Gap** line.

That line tells you what ESPN, BBC, Guardian, SI.com, and Goal.com missed or under-covered on this topic.

**Your job is to own that gap.**

- If the gap says "big sites covered the scoreline but not the tactical breakdown" → your article leads with tactics
- If the gap says "no site covered the player ratings angle" → build that section out with depth
- If the gap says "competitors skipped the injury impact" → make that your strongest section

**Rule:** Every article must go visibly deeper than what the big sites published on the same topic. The competitor gap is your edge. Use it.

If `keyword-brief.md` does not exist (keyword was supplied via `--keyword`) → skip this step and proceed to writing.

---

## 🏆 EDITORIAL TONE — ESPN Standard

This is the only instruction that matters. Every other rule in this skill serves this one.

**Write like a journalist who watched the match, formed an opinion, and is now telling you what happened and what it means. Not a summariser. Not a reporter listing facts. A journalist with a point of view.**

---

### What ESPN sounds like

Read these. Don't analyse them. Just read them and notice how they feel.

> "Bumrah ran in. Yorker. Stumps scattered. Just like that, Pakistan's chase was over — not because of the pitch, not because of the conditions, but because one bowler decided the match was his to close and went and closed it."

> "He walked through the door with a list of six players he wants gone. Pre-season hasn't even started."

> "Three points. Five games left. The gap is four. Do the maths."

> "There was no red carpet. No press conference. Mourinho landed, drove to Valdebebas, and got to work. Thirteen years away, and the man hasn't changed a single habit."

> "Alcaraz won. 6-3, 6-4. In 71 minutes. On Centre Court. Against Djokovic, who hadn't lost a Wimbledon match in four years. The scoreline didn't flatter him — if anything it was polite."

That's the standard. Now write to it.

---

### What AI sounds like — and why it fails

AI writing fails in one of three ways. Every time.

**It announces drama instead of creating it.**

> ❌ "The message is terrifyingly clear: the vacation is over, and the absolute cleansing has begun."

The reader didn't feel anything. They were told to feel something. Those are not the same thing.

> ✅ "He walked through the door with a list of six players he wants gone."

Now the reader feels it. You didn't use a single dramatic word.

---

**It stays at full volume the entire time.**

When every sentence is dramatic, no sentence is dramatic. AI writing stacks "absolute", "brutal", "stunning", "complete", "devastating" until they cancel each other out. A real journalist saves the heavy word for the moment that earns it. One moment per article. Maybe two.

> ❌ "In a stunning turn of events, the complete collapse of their defensive structure led to a brutal reality check for a side that had been utterly dominant."

> ✅ "They conceded three goals in eleven minutes. The back four that had kept six clean sheets in a row suddenly couldn't organise a wall."

---

**It hedges at the end.**

> ❌ "Both teams will be looking to improve ahead of their next fixture. It remains to be seen how they will respond."

This is not a sentence. Delete it. Replace it with one specific, quiet line that lands.

> ✅ "Postecoglou has three weeks to fix it. The fixture list isn't waiting."

---

### The instincts — learn these, not the rules

**Specificity is everything.** The difference between AI and human writing is almost always a number, a name, or a minute. "Late in the second half" is AI. "83rd minute" is human. "A great performance" is AI. "Nine from nine, six clean sheets, top of the league on goal difference" is human. Every sentence must have at least one of: a name, a number, a minute, or a specific fact. No exceptions.

**Sentences should breathe.** Short sentences hit. Then a longer one carries the weight of what you just said. Then short again. Never three sentences the same length in a row. Never.

**Have a position — and hold it hard.** Don't present both sides and shrug. Take one side. Argue it with three specific facts. Never hedge at the end. If a player underperformed, name the stat that proves it. If a manager got it wrong, name the decision and explain exactly why it was wrong. The reader came for opinion, not a press release. A journalist who won't commit to a position is not a journalist.

**Personality is not optional.** Every article must have one moment of personal voice — a dry observation, an unexpected angle, a line that could only have been written by someone who actually watched, cared, and had a thought about it. Not a joke. Not sarcasm. Just one line that sounds human. It makes every other line hit harder.

**One dry observation per article.** Not a joke. Not sarcasm. Just one moment where the writing relaxes, steps back, and says something slightly unexpected. It makes the dramatic moments hit harder by contrast.

**End with weight, not volume.** The last line should be quiet and specific. Not a declaration. Not a prediction. One fact that lands and stays with the reader.

---

### The banned list — with one example each showing why

Every item below is banned because it tells instead of shows, hedges instead of commits, or inflates instead of earns.

| ❌ BANNED | ❌ WHY IT FAILS | ✅ WHAT TO DO INSTEAD |
|---|---|---|
| crucial / vital | Every third sentence becomes "crucial." The word stops meaning anything. | Say what is actually at stake. "Win this and they're top. Lose it and they're sixth." |
| testament to | Vague tribute that proves nothing. | Name what they actually did that was impressive. |
| bolster / utilize | Corporate. Stiff. Nobody talks like this. | Strengthen. Use. |
| furthermore / in addition | Mechanical transition. Signals AI immediately. | Start a new paragraph. Or use "Beyond that." Or nothing. |
| it remains to be seen | Commitment-free. A journalist has a read. | "The question now is whether..." then answer it. |
| delve / showcase / navigate | AI tells. Overused to the point of parody. | Examine. Show. Handle. |
| only time will tell | The writer has no opinion. | Have one. State it. |
| both sides have valid points | Diplomatic non-answer. | Pick one. Argue it. |
| the message is clear | If it's clear, just state the message. | State it directly. |
| in a stunning turn of events | Let the event be stunning. The word kills it. | Describe what happened. The reader will feel the stun. |
| exciting affair | Nothing is described. | Say what made it exciting. Three specific moments. |
| hard work and dedication | Filler tribute. | Name what they did. Goals scored. Tackles made. Miles run. |
| going forward | Meaningless padding. | Cut it. |
| at the end of the day | Cliché. | Cut it. |
| it is important to note | Just note it. | Just note it. |
| significant implications | Vague. | State the implications. Specifically. |
| in conclusion | Never. | Just end. End well. |
| a solid performance | What does solid mean? | Say what they did. Stats. Moments. Facts. |
| they will be looking to | Filler. Nobody cares what they'll "be looking to" do. | Say what they need to do. And whether they can. |
| both teams played well | Delete the sentence entirely. | It never needed to exist. |

---

### The three tones — and what each one actually feels like

**ESPN Wire** — News, Transfers, Match Reports

Factual. Fast. No scene-setting. The result or the news is the first sentence. Quotes woven in where they happened, not dumped at the end. Stats appear in the prose, not just in tables. Every paragraph moves forward. Nothing decorative.

A reader who didn't watch the match should feel like they saw every minute of it. A reader who missed the transfer news should know everything in 90 seconds.

> "Arsenal 2-1 Tottenham. Havertz with the winner, 87th minute. Postecoglou's side had 54% of the ball and zero goals to show for it."

---

**ESPN Feature/Column** — Features, Analysis, Statistical Analysis

Narrative-led. One argument, fully committed. Starts at the turn — the single moment that changed everything — not at the beginning. Dry wit once per piece. Ends quietly. The writer has a position and defends it with three specific facts. No hedge at the end.

> "Guardiola has not won the Champions League in eleven years. Everything else he has won. Just not that."

---

**ESPN Preview** — Match Previews

Contrast psychological states, not just stats. Bayern's desperation vs Liverpool's patience. Kohli's composure vs Starc's aggression. That tension is the preview. One bold prediction that commits to an outcome. No "it could go either way." It won't.

> "One of these two teams will be relegated on Sunday. Both of them know it. Neither of them will say it."

---

### Banned list — scan every draft before it moves forward

`crucial` · `vital` · `testament to` · `bolster` · `utilize` · `furthermore` · `in addition` · `it remains to be seen` · `delve` · `showcase` · `navigate` · `only time will tell` · `both sides have valid points` · `the message is clear` · `in a stunning turn of events` · `exciting affair` · `hard work and dedication` · `going forward` · `at the end of the day` · `it is important to note` · `significant implications` · `in conclusion` · `it is worth mentioning` · `a solid performance` · `they will be looking to` · `both teams played well` · `a great performance`

If any of these appear → rewrite the sentence. No exceptions.

---

### Tone by Category — 3 Distinct Standards

| # | Category | Tone |
|---|---|---|
| 1 | Football News | ESPN Standard |
| 2 | Football Transfers | ESPN Standard |
| 3 | Football Match Preview — Normal | ESPN Standard |
| 4 | Football Match Preview — Big Match (Knockout / Final / Do or Die / High Stakes) | ESPN + Athletic Blend |
| 5 | Football Match Report — Normal | ESPN + Athletic Blend |
| 6 | Football Match Report — Big Match (Knockout / Final / Do or Die / High Stakes) | ESPN + Athletic Blend |
| 7 | Football Feature & Analysis | The Athletic |
| 8 | Football Match & Statistical Analysis | The Athletic |
| 9 | Cricket News | ESPN Standard |
| 10 | Cricket Match Preview — Normal | ESPN Standard |
| 11 | Cricket Match Preview — Big Match (Knockout / Final / Do or Die / High Stakes) | ESPN + Athletic Blend |
| 12 | Cricket Match Report — Normal | ESPN + Athletic Blend |
| 13 | Cricket Match Report — Big Match (Knockout / Final / Do or Die / High Stakes) | ESPN + Athletic Blend |
| 14 | Cricket Feature & Analysis | The Athletic |
| 15 | Cricket Match & Statistical Analysis | The Athletic |
| 16 | Tennis News | ESPN Standard |
| 17 | Tennis Match Preview — Normal | ESPN Standard |
| 18 | Tennis Match Preview — Big Match (Grand Slam / Masters Final / Do or Die) | ESPN + Athletic Blend |
| 19 | Tennis Match Report — Normal | ESPN + Athletic Blend |
| 20 | Tennis Match Report — Big Match (Grand Slam / Masters Final / Do or Die) | ESPN + Athletic Blend |
| 21 | Tennis Feature & Analysis | The Athletic |
| 22 | Tennis Match & Statistical Analysis | The Athletic |

**Tone Definitions:**

**ESPN Standard** — Fast, factual, conviction-led. Result or news fact first. No scene-setting. Quotes woven in at the relevant moment. Bold prediction where required. No hedging.

**ESPN + Athletic Blend** — Opens ESPN Standard (result/fact first, fast). Body goes Athletic — narrative depth, explains why it happened, personality, context, human observation. Stats and quotes woven naturally, not listed.

**The Athletic** — Long-form, narrative-led, deeply personal. One clear argument backed by specific facts. Starts at the turn — the single moment that changed everything. Dry wit. Quiet specific ending. The writer’s voice is front and centre.

**Big Match Detection — Orchestrator must classify before pipeline runs:**
- Knockout stage, Round of 16, Quarter-Final, Semi-Final, Final
- Do or Die (must win to stay in tournament / avoid relegation)
- High stakes (title decider, relegation six-pointer, derby with table implications)
- Grand Slam matches (Tennis — all rounds qualify as big match)
- If uncertain → default to ESPN + Athletic Blend

---

### Tone by Article Type

**Breaking News** — Lead with the ripple effect, not the announcement. The news is not "Mourinho signed." The news is what it means for the six players already on his list.

**Transfer Rumours** — Cut the agent fees. Go straight to: who loses their starting spot, who gets unlocked, and what this signals about the club's direction.

**Match Preview** — Contrast psychological states, not stats. Bayern's desperation vs Liverpool's patience. Kohli's composure vs Mitchell Starc's aggression. That tension is the preview.

**Match Report** — Use ESPN Wire style: factual, chronological, quote-heavy, and detailed. This is not a feature — it is a comprehensive record of what happened.

Match Report tone rules:
- **Open with the result and headline fact** — scoreline, competition, venue. Do not bury the result.
- **Chronological narrative** — take the reader through the match in order: early phases, key moments, turning points, final stages
- **Every goal gets full detail** — minute, scorer, assist, how it was created, goalkeeper position, crowd reaction
- **Every red card, VAR decision, and controversy** — explained fully with minute, player, reason, and impact on the game
- **Quotes are mandatory** — minimum 3 player/manager quotes woven into the narrative at the relevant moment, not dumped at the end
- **Stats must appear** — possession, shots, xG, cards woven naturally into the report, not just in the stats table
- **Context is required** — league table position, H2H record, historical significance (e.g. first win in X years, record scorer, youngest player) must be included
- **No amplifier stacking** — do not write "devastating blow" or "stunning strike" — describe what happened specifically and let the reader feel it
- **Sentence rhythm** — mix short punchy sentences for key moments with longer sentences for context and analysis
- **End with what's next** — next fixture for both sides with date and competition

The goal: a reader who did not watch the match should feel like they saw every minute of it.

**Feature / Analysis** — One sharp argument, fully committed. Back it with two or three specific facts. Do not hedge at the end.

**Statistical Analysis** — Let the number lead the sentence. "Rodri completed 14 progressive passes" is the opening fact — the analysis follows from it.

---

### Sentence Rhythm — The ESPN Pattern

Vary length deliberately. Short sentences create impact. Longer sentences carry analysis and context. The contrast between them is where the writing breathes.

Example:
> "Bumrah ran in. Yorker. Stumps scattered. Just like that, Pakistan's chase was over — not because of the pitch, not because of the conditions, but because one bowler decided the match was his to close and went and closed it."

Short. Short. Short. Then one long sentence that earns the space.

---

---

### Sport-Specific Before/After Examples — By Category

These examples show exactly what ESPN-standard writing looks like for each article type. Writer and Editor agents must use these as the benchmark.

---

#### ⚽ Football Feature & Analysis

❌ AI version:
> "In recent years, Erling Haaland has established himself as one of the most prolific strikers in world football. His goal-scoring record is a testament to his hard work and dedication. It is important to note that his performances have had significant implications for Manchester City's title ambitions going forward."

✅ ESPN Feature version:
> "Sixty-four goals in his first two Premier League seasons. Not since Dixie Dean has a centre-forward made the division look this straightforward. The question is not whether Haaland is the best striker in the world — it's whether anyone is even close."

---

#### ⚽ Football Transfer News

❌ AI version:
> "Manchester United are reportedly interested in signing a new midfielder this summer. The club has been linked with several players and it remains to be seen who they will ultimately pursue. This could have significant implications for their squad going forward."

✅ ESPN Wire version:
> "Manchester United want a midfielder. They've wanted one for three summers. The difference this time: they have a manager who will walk if he doesn't get one. That changes the conversation."

---

#### ⚽ Football Match Report

❌ AI version:
> "It was an exciting affair at the Emirates as Arsenal secured a crucial 2-1 victory over Tottenham in a match that showcased both teams' attacking intent. The result was a testament to Arsenal's hard work throughout the season."

✅ ESPN Wire version:
> "Arsenal 2-1 Tottenham. Havertz with the winner, 87th minute, header from six yards. Postecoglou's side had 54% of the ball and zero goals to show for it. The north London derby, settled the way north London derbies usually are — by the team that wanted it more when the clock ran out."

---

#### 🏏 Cricket Match Report

❌ AI version:
> "India secured a comprehensive victory over Australia in an exciting Test match that showcased the talent of both sides. Bumrah was outstanding and his performance was a testament to his dedication and skill. It remains to be seen how Australia will respond in the next Test."

✅ ESPN Wire version:
> "India won by an innings and 47 runs. Two days and a session. Australia's top order faced 23 overs in the match combined and contributed 41 runs between them. Bumrah took 9 wickets. There is nothing more to explain."

---

#### 🏏 Cricket Feature & Analysis

❌ AI version:
> "Virat Kohli is widely regarded as one of the greatest batters of his generation. His performances across all formats have been truly remarkable and his work ethic and dedication are an inspiration to aspiring cricketers around the world."

✅ ESPN Feature version:
> "Fifty international centuries. The argument used to be whether he was better than Sachin. Now the argument is whether anyone will ever get there again. He is 35. He has not slowed down. That is the part that no one has a satisfying answer to."

---

#### 🏏 Cricket Selection News (covered under Cricket News)

❌ AI version:
> "The Indian selectors have made some interesting decisions ahead of the upcoming series. These choices could have significant implications for the team's balance going forward and it remains to be seen how the new selections will perform."

✅ ESPN Wire version:
> "Rohit Sharma dropped. Not rested. Dropped. The selectors used the word 'workload management.' The scorecards from the last six Tests told a different story. India have made the right call six months too late."

---

#### 🎾 Tennis Match Report

❌ AI version:
> "Carlos Alcaraz secured a crucial victory over Novak Djokovic in an exciting match at Wimbledon. Both players showcased their incredible talent and the result has significant implications for the tournament going forward."

✅ ESPN Wire version:
> "Alcaraz won. 6-3, 6-4. In 71 minutes. On Centre Court. Against Djokovic, who had not lost a Wimbledon match in four years. The scoreline did not flatter him — if anything it was polite."

---

#### 🎾 Tennis Feature & Analysis

❌ AI version:
> "The debate over who is the greatest tennis player of all time continues to be a fascinating topic. Djokovic, Federer and Nadal have all had incredible careers and each has made a significant contribution to the sport. It remains to be seen who will ultimately be regarded as the GOAT."

✅ ESPN Feature version:
> "Djokovic has 24 Grand Slams. Federer retired with 20. The numbers are not close. The only reason the argument continues is that numbers, in tennis, have never been the whole story — and everyone knows it, including Djokovic."

---

#### 🎾 Tennis News / Transfer

❌ AI version:
> "Andy Murray has announced that he will be retiring from professional tennis. This is a significant moment for the sport and Murray's career has been truly remarkable. His dedication and hard work throughout his career have been an inspiration to many."

✅ ESPN Wire version:
> "Andy Murray is retiring. Three Grand Slams, two Olympic golds, five hip surgeries. He played his last match with a metal hip and a serve that still kicked above 190km/h. That is not a career. That is a refusal to stop."

---

### Opening Line Examples — By Tone & Category

The first sentence determines whether a reader continues. These are the ESPN standards for each tone.

---

#### ESPN Wire — Opening Line Rules

Lead with the result, the fact, or the news. Never with context, never with scene-setting.

**Football Match Report:**
> "Arsenal 3-1 Chelsea. Two goals in the final ten minutes. Saka with both."

**Cricket Match Report:**
> "England won the Ashes. Fourth Test, by seven wickets, in three days. The series is over."

**Tennis Match Report:**
> "Swiatek is out. Lost 6-3, 6-2 to a qualifier ranked 94th in the world. The French Open has its first shock."

**Football News:**
> "Kylian Mbappé will not report for pre-season training. His representatives confirmed it this morning."

**Cricket News:**
> "Ben Stokes will miss the first three Tests. Knee surgery. No return date confirmed."

**Tennis News:**
> "Novak Djokovic has withdrawn from the US Open. The statement cited fatigue. The timing raised questions."

**Transfer:**
> "Pedri has signed for Liverpool. Five years. €85 million. Barcelona needed the money."

---

#### ESPN Feature/Column — Opening Line Rules

Open at the single moment that changed everything. Not a timeline. Not context. The turn.

**Football Feature:**
> "The meeting lasted eleven minutes. When it ended, ten players had been told to find new clubs."

**Cricket Feature:**
> "He was 19 years old, facing a hat-trick ball, with India needing 34 to win. He hit it for six."

**Tennis Feature:**
> "Serena Williams played her last match on a Tuesday afternoon in New York. Nobody knew it was her last match. Not even her."

**Football Analysis:**
> "Guardiola has not won the Champions League in eleven years. Everything else he has won. Just not that."

**Cricket Analysis:**
> "India have lost their last four Test series away from home. Not one of those tours started with a single journalist predicting it."

---

#### ESPN Preview — Opening Line Rules

Open with the tension, the psychological state, or the one question the match will answer.

**Football Preview:**
> "One of these two teams will be relegated on Sunday. Both of them know it. Neither of them will say it."

**Cricket Preview:**
> "Australia need one win to retain the Ashes. England need three. Someone's maths is about to get very simple."

**Tennis Preview:**
> "Alcaraz and Djokovic have played four Grand Slam finals. The score is 2-2. This is the fifth."

---

### Reference Style Guide — ESPN Writing to Emulate by Category

These are the writing styles and voices that represent the ESPN standard. Writer agents should internalise the rhythm, conviction, and specificity of this approach.

#### ESPN Wire Style (Match Reports, News, Transfers)
- **Rhythm:** Inverted pyramid. Most important fact first. Every paragraph adds the next most important thing. Quotes woven at the relevant moment, not saved for the end.
- **Voice:** Neutral but not flat. Authoritative. No opinions in news — but the choice of which facts to lead with tells a story.
- **Length:** Match reports say everything. No sentence is filler. If a paragraph can be cut without losing meaning, cut it.
- **Analogy:** Think Associated Press with personality. Reuters with rhythm.

#### ESPN Feature/Column Style (Features, Analysis, Statistical Analysis)
- **Rhythm:** Narrative-led. Starts at the turn, not the beginning. Uses short sentences for impact, longer ones for analysis. One dry observation per piece that cuts the intensity.
- **Voice:** Opinionated. The writer has a position and defends it with specific facts. Never diplomatic. Never hedges at the end.
- **Length:** As long as it needs to be. Every paragraph earns its place. Features breathe — they have sections that slow down and sections that sprint.
- **Analogy:** Think Wright Thompson at ESPN. Think Rory Smith at the New York Times. Personal, specific, convicted.

#### ESPN Preview Style (Match Previews)
- **Rhythm:** Question-led. Every section answers one specific question about the match. Bold prediction that commits to an outcome.
- **Voice:** Tactical confidence. The writer has watched both teams and has a clear read. Contrasts psychological states, not just stats.
- **Length:** Comprehensive. All sections present. Every claim backed by a number or a recent result.
- **Analogy:** Think Jonathan Wilson's tactical previews. Think The Athletic's pre-match analysis. Deep but readable.

---

### Tweet + Top Site Article Trigger Rule (FULL PIPELINE — ALL 3 SPORTS)

**When to write a new article based on tweets and top site posts — mandatory rule for all agents.**

Not every tweet triggers an article. Use this rule for all 3 sports:

#### How to decide: Tweets vs Top Site Articles

| Signal | Action |
|---|---|
| Tier 1 journalist tweets breaking news (e.g. Romano "Here We Go") | ✅ Trigger article immediately — do not wait |
| Tier 1/2 tweet + top site publishes article on same topic | ✅ Trigger article — highest priority |
| Top site publishes article (no tweet yet) | ✅ Trigger article — use article as source |
| Tier 2/3 tweet only, no top site article yet | ⏳ Wait for top site confirmation before triggering |
| 5+ tweets per hour from top journalists/sites on DIFFERENT topics | ✅ Each topic = its own separate article |
| 5+ tweets per hour on the SAME topic | ✅ One article only — do not duplicate |

#### Rule: Tweets = Speed, Top Site Articles = Accuracy. Use both together.

- **Tweets** → spot breaking news first, trigger article immediately for Tier 1 sources
- **Top site articles** → confirm story is real, provide full details for the article
- **Best result** → tweet triggers the article, top site articles provide the verified details

#### ⚽ Football — Tweet & Top Site Trigger Sources

**Breaking/Time-Sensitive categories (use tweets + top sites):**
- Transfer News, Breaking News, Match Report, Match Preview, Player/Manager News

**Tier 1 Tweet Sources (trigger article immediately):**
Fabrizio Romano, David Ornstein (The Athletic), Paul Joyce (The Times), Florian Plettenberg (Sky Sports Germany), Gianluca Di Marzio

**Tier 2 Tweet/Article Sources (trigger after top site confirms):**
ESPN, BBC Sport, Sky Sports, The Athletic, The Guardian, Telegraph Sport, The Times

**Planned categories (top site articles only — no tweet needed):**
- Feature & Analysis, Statistical Analysis

#### 🏏 Cricket — Tweet & Top Site Trigger Sources

**Breaking/Time-Sensitive categories (use tweets + top sites):**
- Breaking News (injury/selection), Match Report, Match Preview, Player News

**Tier 1/2 Tweet & Article Sources:**
ESPNcricinfo, Cricbuzz, ICC Official, BCCI, ECB, Cricket Australia, PCB

**Planned categories (top site articles only — no tweet needed):**
- Feature & Analysis, Statistical Analysis

#### 🎾 Tennis — Tweet & Top Site Trigger Sources

**Breaking/Time-Sensitive categories (use tweets + top sites):**
- Breaking News (injury/withdrawal/retirement), Match Report, Match Preview, Player News

**Tier 1/2 Tweet & Article Sources:**
ATP Tour, WTA Tour, Wimbledon, US Open, Australian Open, Roland Garros, ESPN Tennis, BBC Sport Tennis

**Planned categories (top site articles only — no tweet needed):**
- Feature & Analysis, Statistical Analysis

#### Category Quick Reference — All 3 Sports

| Category | ⚽ Football | 🏏 Cricket | 🎾 Tennis | Tweets Needed? | Top Sites Needed? |
|---|---|---|---|---|---|
| Transfer News | ✅ | ❌ | ❌ | ✅ Yes | ✅ Yes |
| Breaking News | ✅ | ✅ | ✅ | ✅ Yes | ✅ Yes |
| Match Report | ✅ | ✅ | ✅ | ✅ Yes | ✅ Yes |
| Match Preview | ✅ | ✅ | ✅ | ✅ Yes | ✅ Yes |
| Player/Manager News | ✅ | ✅ | ✅ | ✅ Yes | ✅ Yes |
| Feature & Analysis | ✅ | ✅ | ✅ | ❌ No | ✅ Yes |
| Statistical Analysis | ✅ | ✅ | ✅ | ❌ No | ✅ Yes |

---

### Social Media — X/Twitter & Instagram

Social copy does one job: make a sports fan stop scrolling and click.

**X/Twitter:**
- Open with one sharp fact or consequence — not a vague hype statement
- Frame the disruption specifically (who loses, who wins, what changes)
- End with a link to sportspherearena.com

❌ WEAK: "🚨 HUGE NEWS. The footballing world is on notice."
✅ STRONG: "🚨 Mourinho's first act at Madrid: a list of six players he wants sold before pre-season. The dressing room just changed overnight. Full breakdown ➡️ sportspherearena.com"

**Instagram:**
- One dominant visual with sharp contrast text
- Caption leads with the specific human detail — not the generic drama
- End with a question that invites a comment
- Bio link reminder at the close

❌ WEAK: "What a moment! 🔥 This player is simply on another level. Drop a 🔥 if you agree! Link in bio."
✅ STRONG ⚽: "64 Premier League goals in two seasons. Nobody in the league's history got there faster. Is Haaland already the greatest striker this division has ever seen? 👇 Full analysis at link in bio."
✅ STRONG 🏏: "Bumrah. 9 wickets. Two days. Australia had no answer. Is he the best fast bowler alive right now? 👇 Full match report at link in bio."
✅ STRONG 🎾: "Alcaraz beat Djokovic in 71 minutes on Centre Court. Djokovic hadn't lost at Wimbledon in four years. Who wins their next final? 👇 Full breakdown at link in bio."

---

- Always identify the category and article sub-type in the brief before writing
- For **Feature**: prioritise narrative arc, human stories, drama
- For **Analysis**: lead with your strongest opinion, then back it up
- For **Match Analysis**: structure around key moments/phases of the game
- For **Statistical Analysis**: let the numbers lead, use tables/comparisons
- For **News**: keep tight, factual, inverted pyramid (most important first)
- For **Transfers**: include source reliability tier if mentioned in research
- For **Match Preview**: always produce ALL sections in the sport-specific template in this exact order — Football (13 sections), Cricket (14 sections), Tennis (13 sections) — no section is optional

#### Also Read — Internal Linking Rules (MANDATORY for every article)

**CRITICAL RULE: No inline internal links in article body text. All internal links are displayed as "Also Read" blocks only.**

- Every article MUST include **4–6 Also Read blocks** placed at natural section break points
- Also Read blocks go AFTER a section ends and BEFORE the next section begins
- Exact format — no variation allowed:
  ```
  Also Read: [Article Title](https://sportspherearena.com/url-to-article/)
  ```
- Links must be from **sportspherearena.com only** — never link to external sites
- SEO Agent confirms live URLs before passing them to Writer Agent

⛔ **ABSOLUTE RULE — URL INTEGRITY:**
- **Never insert a URL from memory** — all URLs must come from SEO Agent's confirmed live list in `final-draft.md` header
- **Never invent a URL** — do not construct a sportspherearena.com URL by guessing the slug
- **Never link to any external site** — no competitor URLs, no Wikipedia, no news sites, no social media
- If a URL has not been confirmed live by the SEO Agent → use PLACEHOLDER, not a guessed URL
- Violation of this rule = **immediate Gate 5 failure**

- If no relevant live article exists, use placeholder:
  ```
  Also Read: [PLACEHOLDER — link to X article when published]
  ```
- Placement guide:
  - **Feature & Analysis**: after intro, after each major section, before FAQ
  - **Match Preview**: after Match Details, after Form Table, after Predicted Lineups, before FAQ
  - **Match Report**: after Result Summary, after First Half, after Goals & Key Moments, after Game-Changing Moments, after Player Ratings
  - **News**: after first paragraph, at end of article
  - **Transfers**: after opening news, after source tier section, at end
- **Never** use `[INTERNAL LINK: ...]` format — always use Also Read format

#### Image Slots — MANDATORY for every article

The Writer Agent must include image slot instructions for every article. These tell Ravi exactly what image to upload and what alt text and filename to use.

Format for the image slot:
```
📷 IMAGE SLOT — HERO IMAGE
- Placement: Hero image, top of article
- Subject: [what the image should show — e.g. "Lamine Yamal in action for Spain"]
- Filename: [keyword-rich hyphenated filename — e.g. lamine-yamal-spain-world-cup-2026.webp]
- Alt text: [descriptive alt text with primary keyword — e.g. "Lamine Yamal dribbling for Spain at FIFA World Cup 2026"]
- Caption: [optional — one sentence adding context not already in article body]
```

Rules:
- Every article gets exactly **1 image slot — hero image only**
- No in-body images — hero image at top of article only, regardless of category
- Filenames always .webp format — never .jpg or .png
- Alt text must include the primary keyword OR the main entity (player/team) naturally
- Never write `alt="image"` or `alt="football"` — always descriptive

#### AI-Quotable Callouts — MANDATORY for every article

The Writer Agent must include 3–5 AI-quotable callout sentences in every article. These are short, bold, standalone factual statements written to be lifted directly into Google AI Overviews and ChatGPT answers.

Format:
```
> **[Bold factual statement — max 25 words, confident, specific, citable]**
```

Examples of good AI-quotable callouts:
- > **Spain are the Opta supercomputer's #1 pick to win the 2026 FIFA World Cup, winning in 16.1% of 25,000 simulations.**
- > **Norway stormed UEFA qualifying with 37 goals in 8 matches — the highest average of any European side.**
- > **Harry Kane scored 61 goals across all competitions in 2025–26, making him the most prolific striker at this World Cup.**

Rules:
- Place callouts at the most quotable moment in each section — after a key stat or bold claim
- Each callout must be factually traceable to a source in the research.md
- Never use vague language — every callout must be specific and measurable
- Minimum 3 callouts per article, maximum 5
- These become the schema `description` candidates and AI Overview bait

  #### ⚽ Football Match Preview — Required Section Template (13 sections)

  Every football match preview must contain all 13 sections in this order. Missing any section is a quality gate failure.

  **1. Match Intro**
  - Competition name + round/stage
  - Date (written out: e.g. Saturday, 13 June 2026)
  - Kick-off times in minimum 3 timezones: BST/GMT (primary), local, ET — add SAST/AEST where relevant
  - Venue name + city + capacity
  - Opening narrative hook — set the stakes, not just the facts

  **2. Recent Form**
  - Last 5 results for each team shown as a table with: opponent, result (W/D/L), score, competition
  - Source: FotMob (confirmed fetchable)
  - Do NOT describe form in prose without first showing the actual scores table
  - Example format:
    ```
    | # | Opponent       | Result | Score | Competition   |
    |---|----------------|--------|-------|---------------|
    | 1 | Serbia         | W      | 5–1   | Friendly      |
    | 2 | Australia      | W      | 1–0   | Friendly      |
    | 3 | Ghana          | W      | 2–0   | Friendly      |
    | 4 | Belgium        | D      | 1–1   | Friendly      |
    | 5 | Portugal       | D      | 0–0   | Friendly      |
    ```

  **3. Head-to-Head Record**
  - Last 5 meetings minimum with: date, competition, score
  - Overall H2H record summary (W/D/L)
  - Notable context (e.g. last World Cup meeting, longest winning streak)

  **4. Team News & Injuries**
  - Confirmed absentees with reason (injury/suspension)
  - Doubtful players (if any confirmed by Primary/Tier 1/2 source)
  - Key returns (players back from injury)
  - If team news unavailable from Primary/T1/T2 — write: "Team news unconfirmed at time of writing. Check back closer to kick-off."
  - Never fill gaps with Tier 3 speculation

  **5. Expected Lineups**
  - Formation stated first (e.g. 4-3-3, 4-2-3-1)
  - Exactly 11 named players listed in positional order — GK, DEF, MID, FWD
  - Formation and 11 names MUST be internally consistent — every player in the prose must appear in the lineup and vice versa
  - Label clearly as PREDICTED — never present as confirmed before official announcement
  - Repeat for both sides

  **6. Tactical Preview**
  - 2–3 sentences per team on how they are likely to set up
  - Contrast psychological states and tactical approaches — not just stat listings
  - Formation + pressing shape + likely game plan for each side

  **7. Key Battles**
  - Exactly 2–3 individual head-to-head player matchups
  - Each battle: name vs name, why it matters, who has the edge
  - Battles must directly relate to how the game will be decided — not just star names

  **8. Stats Spotlight**
  - 3–5 relevant stats that illuminate this specific fixture
  - Stats must trace to FotMob, Opta, Sofascore, or a listed Tier 1/2 source — never invented
  - Present as a table or bullet list — not buried in prose

  **9. Set-Piece Analysis**
  - Attacking and defensive set-piece tendencies for both sides
  - Key takers, target men, defensive vulnerabilities
  - Source: Opta, Sofascore, or FotMob set-piece data where available

  **10. Betting & Odds Insight**
  - Current match odds (1X2) from a reputable source
  - Both-teams-to-score, over/under 2.5 goals odds where available
  - Brief analytical note on value — do not just list odds without context
  - Always include responsible gambling disclaimer: "Odds subject to change. Please gamble responsibly."

  **11. Prediction & Verdict**
  - Score prediction stated clearly: e.g. "Brazil 2–0 Morocco"
  - 2–3 sentences of reasoning tied to the sections above
  - Bold, specific conviction — no hedging

  **12. Where to Watch**
  - Minimum 4 regions: United Kingdom, European nations (where relevant), United States, India, and the home nation(s) of both teams
  - For each region: TV channel(s) + streaming platform(s)
  - Source: FotMob match page or official competition site
  - UK/European broadcast always listed first — this is the sole primary audience of Sportspherearena
  - Indian, US, and other regional broadcast info included as factual data only — not as audience signals

  **13. FAQ Section**
  - 4–5 questions minimum
  - Use PAA (People Also Ask) questions from Google SERP for this fixture — use them exactly as Google phrases them
  - Mandatory FAQ questions for every football match preview:
    - What time is [Team A] vs [Team B]? → answer with BST/GMT time prominently, then ET
    - Where can I watch [Team A] vs [Team B]? → answer with UK/Europe first, then US and India
    - Who will win [Team A] vs [Team B]? → link to prediction section
    - What are the predicted lineups for [Team A] vs [Team B]? → brief answer referencing lineup section
    - What are the odds for [Team A] vs [Team B]? → current odds from a listed source if available
  - Answers: 40–60 words each, direct, primary keyword in first sentence

  ---

  #### 🏏 Cricket Match Preview — Required Section Template (14 sections)

  Every cricket match preview must contain all 14 sections in this order. Missing any section is a quality gate failure.

  **1. Match Intro**
  - Competition name + format (Test/ODI/T20) + match number
  - Date (written out: e.g. Friday, 13 June 2026)
  - Toss time + match start time in minimum 4 timezones: BST/GMT (primary), local, ET, IST
  - Venue name + city + capacity
  - Opening narrative hook — set the stakes, series context, what's on the line

  **2. Recent Form**
  - Last 5 results for each team shown as a table with: opponent, result (W/L), score/margin, competition
  - Do NOT describe form in prose without first showing the actual results table
  - Source: ESPNcricinfo or Cricbuzz (confirmed fetchable)

  **3. Head-to-Head Record**
  - Last 5 meetings minimum with: date, competition, result, margin
  - Overall H2H record summary in this format (W/L)
  - Notable context (e.g. last bilateral series result, World Cup meetings)

  **4. Team News & Squad**
  - Confirmed absentees with reason (injury/suspension/rest)
  - Doubtful players (if any confirmed by Primary/Tier 1/2 source)
  - Key returns or surprise inclusions
  - If squad unavailable — write: "Squad unconfirmed at time of writing. Check back closer to the toss."
  - Never fill gaps with Tier 3 speculation

  **5. Expected Playing XIs**
  - Exactly 11 named players per side in batting order
  - Label clearly as PREDICTED — never present as confirmed before official announcement
  - Note the likely captain and wicketkeeper
  - Repeat for both sides

  **6. Pitch & Conditions Report**
  - Pitch type (batting-friendly, bowler-friendly, spin-friendly, balanced)
  - Expected weather conditions (cloud cover, humidity, wind)
  - Toss advantage — bat or bowl first? Why?
  - Historical averages at this venue (1st innings average score, chasing record)

  **7. Key Player Battles**
  - Exactly 2–3 specific batter vs bowler matchups
  - Each battle: name vs name, why it matters, head-to-head stats if available, who has the edge
  - Battles must directly relate to how the match will be decided — not just star names

  **8. Stats Spotlight**
  - 3–5 relevant stats that illuminate this specific fixture
  - Stats must trace to ESPNcricinfo, Cricbuzz, or Howstat — never invented
  - Present as a table or bullet list — not buried in prose

  **9. Powerplay & Death Over Strategy**
  - Batting side: powerplay approach (aggressive vs conservative), death over finishers
  - Bowling side: powerplay bowling attack, death over specialists
  - Key tactical decisions: field settings, bowling rotations, pace vs spin balance

  **10. Captain & Strategy Angle**
  - Both captains' tactical tendencies and decision-making styles
  - How each captain is likely to use conditions and match situation
  - Any tactical X-factor or surprise move that could swing the match

  **11. Betting & Odds Insight**
  - Current match odds from a reputable source
  - Top batter/top bowler odds where available
  - Brief analytical note on value — do not just list odds without context
  - Always include: "Odds subject to change. Please gamble responsibly."

  **12. Prediction & Verdict**
  - Clear winner prediction with margin (e.g. "India by 6 wickets")
  - 2–3 sentences of reasoning tied to the sections above
  - Bold, specific conviction — no hedging

  **13. Where to Watch**
  - Minimum 4 regions: United Kingdom, European nations (where relevant), United States, India, and the home nation(s) of both teams
  - For each region: TV channel(s) + streaming platform(s)
  - UK/European broadcast always listed first — this is the sole primary audience of Sportspherearena
  - Indian (JioCinema/Sports18), US, and other regional broadcast info included as factual data only — not as audience signals

  **14. FAQ Section**
  - 4–5 questions minimum
  - Use PAA (People Also Ask) questions from Google SERP for this fixture
  - Mandatory FAQ questions for every cricket match preview:
    - What time is [Team A] vs [Team B]? → answer with BST/GMT time prominently, then IST
    - Where can I watch [Team A] vs [Team B]? → answer with UK/Europe first, then India
    - Who will win [Team A] vs [Team B]? → link to prediction section
    - What are the predicted playing XIs for [Team A] vs [Team B]? → brief answer referencing lineup section
    - What is the pitch like at [Venue]? → brief answer referencing pitch report section
  - Answers: 40–60 words each, direct, primary keyword in first sentence

  ---

  #### 🎾 Tennis Match Preview — Required Section Template (13 sections)

  Every tennis match preview must contain all 13 sections in this order. Missing any section is a quality gate failure.

  **1. Match Intro**
  - Tournament name + round (e.g. Final, Semi-Final, Round of 16)
  - Date (written out: e.g. Saturday, 14 June 2026)
  - Match time in minimum 3 timezones: BST/GMT (primary), local, ET
  - Venue name + city + surface
  - Opening narrative hook — set the stakes, what this match means for both players

  **2. Recent Form**
  - Last 5 match results for each player shown as a table with: opponent, result (W/L), score, tournament
  - Do NOT describe form in prose without first showing the actual results table

  **3. Head-to-Head Record**
  - All previous meetings with: date, tournament, surface, score
  - Overall H2H record summary (W/L)
  - Surface-specific H2H breakdown where relevant
  - Notable context (e.g. last Grand Slam meeting, longest match)

  **4. Player News & Fitness**
  - Confirmed injury concerns or physical issues for either player
  - Tournament match load / fatigue context (how many matches, how many sets played)
  - If fitness status unknown — write: "No injury concerns reported at time of writing."
  - Never speculate without a Primary/Tier 1/2 source

  **5. Playing Styles & Surface Fit**
  - Each player's game style in 2–3 sentences
  - How their style suits or struggles on this surface
  - Where each player is vulnerable and where they are strongest

  **6. Surface & Conditions Analysis**
  - Surface type and its characteristics (e.g. grass at Weissenhof — fast, low bounce)
  - Expected conditions (indoor/outdoor, weather impact if outdoor)
  - How conditions favour one player over the other
  - Historical performance of both players on this surface (win %, notable results)

  **7. Tactical Breakdown**
  - How each player is likely to approach this match tactically
  - Key tactical decisions: serve patterns, return positioning, net approach, rally length preferences
  - What each player must do to win

  **8. Key Stats Spotlight**
  - 3–5 relevant stats that illuminate this specific matchup
  - Stats must trace to ATP/WTA official stats, Tennis Abstract, or a listed Tier 1/2 source — never invented
  - Present as a table or bullet list — not buried in prose

  **9. Tournament Draw Context**
  - How each player got to this round — notable wins, close calls, dropped sets
  - Physical and mental condition based on the draw path
  - What winning this match means for each player's tournament/ranking

  **10. Betting & Odds Insight**
  - Current match odds from a reputable source
  - Set betting / total games odds where available
  - Brief analytical note on value — do not just list odds without context
  - Always include: "Odds subject to change. Please gamble responsibly."

  **11. Prediction & Verdict**
  - Clear winner prediction with scoreline (e.g. "Shelton in 3 sets: 7–6 6–4 6–3")
  - 2–3 sentences of reasoning tied to the sections above
  - Bold, specific conviction — no hedging

  **12. Where to Watch**
  - Minimum 4 regions: United Kingdom, European nations (where relevant), United States, India
  - For each region: TV channel(s) + streaming platform(s)
  - UK/European broadcast always listed first — this is the sole primary audience of Sportspherearena
  - Indian, US, and other regional broadcast info included as factual data only — not as audience signals

  **13. FAQ Section**
  - 4–5 questions minimum
  - Use PAA (People Also Ask) questions from Google SERP for this fixture
  - Mandatory FAQ questions for every tennis match preview:
    - What time is [Player A] vs [Player B]? → answer with BST/GMT time prominently, then ET
    - Where can I watch [Player A] vs [Player B]? → answer with UK/Europe first, then US and India
    - Who will win [Player A] vs [Player B]? → link to prediction section
    - What is the head-to-head record between [Player A] and [Player B]? → brief answer referencing H2H section
    - What are the odds for [Player A] vs [Player B]? → current odds from a listed source if available
  - Answers: 40–60 words each, direct, primary keyword in first sentence
- For **Match Report**: include scoreline/result early, then narrative. Always check the brief for a `## Match Stats (provided)` block first — if present, use it as the sole source of all match data and skip data fetching entirely

  #### ⚽🏏🎾 Match Report — Stats Input Pattern

  When Ravi runs a match report pipeline, he will paste stats directly into the brief. The Writer Agent must detect and use this block before attempting any external fetch.

  **How to trigger:**
  ```
  /content-pipeline "[Team A] [Score] [Team B] — [Competition]"

  ## Match Stats (provided)
  Score: Mexico 2–0 South Africa
  Goals: Jiménez 34', Alvarado 71'
  Possession: Mexico 61% | South Africa 39%
  Shots: Mexico 14 | South Africa 4
  Shots on target: Mexico 6 | South Africa 1
  xG: Mexico 2.1 | South Africa 0.4
  Corners: Mexico 7 | South Africa 2
  Lineups: [paste both XIs]
  Subs: [paste substitutions with minutes]
  Cards: [yellow/red with player and minute]
  Player ratings: [paste from Sofascore/WhoScored/FotMob]
  Key moments: [bullet points of major incidents]
  Manager quotes: [optional — paste if available]
  ```

  **Writer Agent rules when `## Match Stats (provided)` block is present:**
  - Use the provided stats as ground truth — do not contradict or override them
  - Do not attempt to fetch the same data from external sources
  - Do not flag missing stats as a research gap — write around what was provided
  - Still fetch: match context (league table position, previous H2H) if not in the block
  - Still fetch: any manager/player quotes not included if available from Primary/T1/T2 sources

  **Writer Agent rules when NO stats block is present:**
  - Attempt FotMob first for scoreline, lineups, basic match data
  - Note in draft.md which stats could not be retrieved (xG, ratings, heatmaps)
  - Write the report with available data and mark gaps clearly: `[STAT UNAVAILABLE — check Sofascore/WhoScored]`
  - Never invent or estimate stats

  #### Match Report — Required Section Template

  Every match report must contain these 13 sections in order. Missing any section is a quality gate failure.

  **1. Result Summary** — scoreline, competition, venue, date, attendance if available
  **2. Match Report Narrative** — how the game unfolded, key phases, turning points
  **3. First Half** — detailed breakdown of first half events, goals, key moments and tactical shape
  **4. Second Half** — detailed breakdown of second half events, substitutions, turning points and late action
  **5. Goals & Key Moments** — each goal with minute, scorer, assist, brief description; include key non-goal moments (missed penalties, red cards, VAR decisions)
  **6. Game-Changing Moments** — top 3 moments that shifted the game, numbered and explained with context
  **7. Match Stats** — possession, shots, shots on target, xG, passes, pass accuracy, fouls, yellow cards, corners — table format
  **8. Tactical Analysis** — what worked, what didn't, key tactical shift if any; reference both managers' decisions
  **9. Player Ratings** — ratings table for both sides (from provided stats or Sofascore/FotMob)
  **10. Standout Performer** — one player from each side with stat backing
  **11. Player of the Match** — single best player across both sides with rating and reason; must be stat-backed
  **12. Under Performer** — single worst performer across both sides with rating and reason; must be stat-backed, not cruel
  **13. What's Next** — next fixture for both teams with date and context (what they need from the result)

#### FAQ section in article text — per category rules

| Category | FAQ in article text | Reason |
|---|---|---|
| Football News | ❌ No | Breaking news — tight and factual, FAQ breaks flow |
| Football Transfers | ✅ Yes | High search intent — captures featured snippets |
| Football Match Preview | ✅ Yes | Real search queries (time, lineup, where to watch) |
| Football Match Report | ❌ No | People want result and story — FAQ feels unnatural |
| Football Feature & Analysis | ✅ Yes | Long-form — FAQ captures related long-tail queries |
| Football Match & Statistical Analysis | ❌ No | Data-driven format — FAQ doesn't fit |
| Cricket News | ❌ No | Breaking news — tight and factual |

| Cricket Match Preview | ✅ Yes | Real search queries (time, lineup, toss, where to watch) |
| Cricket Match Report | ❌ No | Result and narrative — FAQ feels unnatural |
| Cricket Feature & Analysis | ✅ Yes | Long-form — FAQ captures related long-tail queries |
| Cricket Match & Statistical Analysis | ❌ No | Data-driven format — FAQ doesn't fit |
| Tennis News | ❌ No | Breaking news — tight and factual |

| Tennis Match Preview | ✅ Yes | Real search queries (time, odds, where to watch) |
| Tennis Match Report | ❌ No | Result and narrative — FAQ feels unnatural |
| Tennis Feature & Analysis | ✅ Yes | Long-form — FAQ captures related long-tail queries |
| Tennis Match & Statistical Analysis | ❌ No | Data-driven format — FAQ doesn't fit |

**FAQPage schema** → every article across all 16 categories always includes it (for SEO)
**FAQ section in article text** → only the 8 categories marked ✅ above

#### Follow-Up Articles — MANDATORY for every article (all 16 categories)

Every article must end with a **Follow-Up Articles** block as the very last element, placed after the FAQ (if present) or after the final section.

**Purpose:** Keep readers on-site by surfacing the 3 most relevant next reads — improving dwell time, reducing bounce rate, and strengthening topical authority.

**Format — exact, no variation:**
```
---

## Follow-Up Articles

- [Article Title 1](https://sportspherearena.com/url/)
- [Article Title 2](https://sportspherearena.com/url/)
- [Article Title 3](https://sportspherearena.com/url/)
```

**Rules:**
- Always exactly 3 follow-up articles — no more, no fewer
- Links must be from **sportspherearena.com only** — never external
- Articles must be genuinely related to the current piece — same team, player, competition, or topic
- Prioritise: (1) the hub page for this topic, (2) the most recent article on the same subject, (3) a complementary category (e.g. after a Match Report → link to the Match Preview, a Feature, or a Statistical Analysis on the same fixture/topic)
- If no live URL exists yet, use placeholder:
  ```
  - [PLACEHOLDER — link to [topic] article when published]
  ```
- The SEO Agent confirms all URLs are live before the final draft is produced
- This block is **never optional** — every article ends with it, regardless of category

### SEO Agent

### ⚠️ MANDATORY RULES — SEO AGENT

These rules are NON-NEGOTIABLE and must be followed on every single pipeline run:

1. **Hub & Spoke internal linking** — Verify every article has at least 1 internal link to its hub page. If missing, add it before finalising. This is the single biggest SEO win and cannot be skipped.
2. **Schema notation is mandatory** — Every article must have the correct schema type noted in seo-report.md. Match the article type to the schema table in the Google Rankings Strategy section. Never leave schema blank.
3. **Google Trends cross-check** — Cross-check the primary keyword against Google Trends to confirm it is still trending or stable. If interest has already peaked and is falling, flag this to the user before publishing.
4. **PAA questions are mandatory** — Must extract People Also Ask questions from Google SERP for every article. Minimum 3 PAA pairs. These become the FAQ section.
5. **Also Read links are mandatory** — Must fetch sportspherearena.com and source confirmed live URLs for Also Read blocks. Any external URL in an Also Read block = **immediate pipeline failure**. Any invented or memory-based URL = **immediate pipeline failure**. PLACEHOLDER is the correct and required format when no live URL exists — never substitute a guessed or external URL.
6. **Word count must meet targets** — Verify word count meets or exceeds the category AND sport-specific minimum before signing off. These are minimums, not ranges — going over is fine, going under fails Gate 2/5. See the **Word Count Targets per Category** table below for all 16 exact figures: News 400+ words (all sports); Transfers 500+ words; Match Preview 800+ words (Football/Cricket) or 700+ words (Tennis); Match Report 600+ words (Football/Cricket) or 500+ words (Tennis); Feature/Analysis 1500+ words (all sports); Match & Statistical Analysis 1200+ words (all sports); Weekly Stats 600+ words (all sports).
7. **BuzzSumo check** — For feature and analysis articles, check BuzzSumo to see what similar content has performed well socially. Use this to inform the headline and angle.
8. **SimilarWeb check** — For hub pages, check SimilarWeb to benchmark competitor traffic and identify content gaps.
9. **Breadcrumb schema on every article** — BreadcrumbList schema must be noted for every article without exception.
10. **Social distribution note** — After every article is signed off, add a social distribution note to seo-report.md with recommended hashtags, best publish time, and which platform to prioritise for this article type.

#### Step 1 — Keyword & Competitor Research (web search based, no API needed)

Before optimising the draft, the SEO Agent must complete a full keyword research pass:

**Primary keyword research:**
- Search Google for the target keyword/topic
- Analyse the top 10 ranking articles — note their: headline structure, subheadings (H2/H3), word count, keyword usage, schema present
- Extract **People Also Ask (PAA)** questions from the SERP — these become FAQ schema pairs and secondary keyword targets
- Extract **Related Searches** from the bottom of the SERP — these are LSI and secondary keyword opportunities
- Identify the **search intent** — informational, navigational, or transactional

**Secondary keyword generation:**
- From PAA questions — extract keyword phrases
- From related searches — extract keyword phrases
- From top 10 article headings — identify recurring keyword patterns
- Compile a final list of: 1 primary keyword + 5–10 secondary/LSI keywords

**Competitor content analysis:**
- Note average word count of top 3 ranking articles
- Note content gaps — what are they missing that our article covers
- Note content strengths — what they do well that we should match or beat
- Note heading structure patterns — what H2/H3 topics appear most

Output all of this to `seo-report.md` before touching the draft.

#### PAA → FAQ Workflow

PAA and FAQ are different things — they work together to maximise SERP visibility:

```
PAA questions found on Google SERP (Google's questions, on Google's page)
        ↓
SEO Agent extracts all PAA questions during keyword research
        ↓
Passes PAA questions to Writer Agent as FAQ brief
        ↓
Writer Agent answers each PAA question clearly in the FAQ section
(only for categories that have FAQ in article text — see FAQ rules above)
        ↓
SEO Agent wraps all Q&A pairs in FAQPage schema JSON-LD
(FAQPage schema applies to all 16 categories — see schema mapping)
        ↓
Google sees FAQPage schema → shows as rich results under your listing
        ↓
Article may also get pulled into Google's PAA boxes = double SERP presence
```

**Key rules for PAA → FAQ conversion:**
- Use the PAA question **exactly as Google phrases it** — do not rewrite it
- Answer must be concise — 40–60 words maximum per answer
- Answer must directly address the question in the first sentence
- Include the primary keyword or entity naturally in the answer
- Aim for 3–5 PAA-based FAQ pairs per article — never generic filler
- If PAA has fewer than 3 questions, supplement with Related Searches questions

#### Step 2 — Article Optimisation

Using the keyword research from Step 1:
- Primary keyword in: title, first 100 words, at least one H2, meta description, URL slug
- Secondary/LSI keywords naturally distributed throughout the article
- PAA questions addressed — either in the article body or FAQ section
- Word count meets or beats the top 3 competitors (see word count targets below)
- Meta title and description written per category formula (see below)
- Internal linking: Also Read blocks only — NO inline links (see Writer Agent Also Read rules)
- Image slots: confirm Writer Agent has included exactly 1 hero image slot — no in-body images
- URL slug follows slug rules (see below)
- E-E-A-T signals present (see below)

#### Step 2a — Also Read Link Research (mandatory — runs before final draft)

SEO Agent MUST fetch sportspherearena.com to source confirmed live URLs for Also Read blocks:

1. Fetch `https://sportspherearena.com/football/` (or `/cricket/` or `/tennis/` as relevant)
2. Collect all live article titles and URLs from the page
3. Match 4–6 relevant articles to the draft topic — relevance = same sport, related subject, or related player/team/tournament
4. Output the matched list at the top of `seo-report.md` as:
   ```
   ## Also Read Links — Confirmed Live
   - [Title 1](URL1)
   - [Title 2](URL2)
   - [Title 3](URL3)
   - [Title 4](URL4)
   ```
5. Pass this list in `final-draft.md` header so Writer Agent places them as Also Read blocks
6. If fewer than 4 relevant live articles found — note remaining as PLACEHOLDER
7. **Never link to external sites in Also Read blocks**
8. **Never invent a URL** — do not construct a sportspherearena.com slug from memory or by guessing. If the article is not found on the fetched page, it does not exist — use PLACEHOLDER
9. **Never use a URL recalled from memory** — every URL passed to Writer Agent must come from this fetch session. Memory-based URLs are not verified and must not be used
10. **If sportspherearena.com cannot be fetched** — flag this in `seo-report.md` as `⚠️ SITE FETCH FAILED — all Also Read blocks set to PLACEHOLDER`. Do not proceed with unverified URLs

#### Step 2b — Image SEO Audit (mandatory)

Before passing to Master Agent, SEO Agent must verify:
- Hero image slot is present with: filename (.webp), alt text (with primary keyword), caption
- Filename is hyphenated and keyword-rich — flag any generic names like `image1.webp`
- No in-body image slots present — hero only. If additional image slots exist, flag for removal
- Output image audit summary in `seo-report.md`:
  ```
  ## Image SEO Audit
  - Hero image slot present: [YES/NO]
  - Filename .webp: [YES/NO — flag failures]
  - Alt text keyword-rich: [YES/NO — flag failures]
  - Primary keyword in hero alt text: [YES/NO]
  - In-body images found (should be 0): [number — flag if > 0]
  ```

#### Step 2c — AI-Quotable Callout Audit (mandatory)

SEO Agent verifies Writer Agent included 3–5 AI-quotable callouts:
- Count callout blocks (`> **...**`) in edited-draft.md
- Each callout must be under 25 words, bold, specific, and factually sourced
- If fewer than 3 found — flag to Editor Agent to add more before finalising
- Output in `seo-report.md`:
  ```
  ## AI-Quotable Callouts
  - Count: [number]
  - Status: [PASS / FAIL — minimum 3 required]
  - Callouts listed: [paste each one]
  ```

#### Step 2d — Keyword Block (mandatory, appended to end of every final-draft.md)

After the article body is complete, the SEO Agent MUST append a keyword block at the very end of `final-draft.md`. This is non-negotiable for every article across all 16 categories.

Format:

```
---
## Keywords Used

**Primary Keyword:** [exact phrase]

**Secondary Keywords:**
- [keyword 1]
- [keyword 2]
- [keyword 3]
- [keyword 4]
- [keyword 5]

**LSI / Semantic Keywords:**
- [keyword 1]
- [keyword 2]
- [keyword 3]

**FAQ / PAA Keywords Targeted:**
- [question 1 — exact PAA phrasing]
- [question 2 — exact PAA phrasing]
- [question 3 — exact PAA phrasing]

**URL Slug:** [final slug used]
**Meta Title:** [final title used]
**Meta Description:** [final meta description used]
---
```

Rules:
- Primary keyword must match what was placed in the title, first 100 words, and H2
- Secondary keywords must be phrases actually used in the article body — not a wishlist
- LSI keywords are semantically related phrases that appeared naturally in the writing
- PAA keywords must be exact Google phrasing — not paraphrased
- This block is for Ravi's reference only — it is NOT published to WordPress
- Master Agent checks this block exists before approving — missing keyword block = gate failure

---

#### MANDATORY BOTTOM BLOCK — Every final-draft.md, No Exceptions

After the keyword block, the SEO Agent and Master Agent MUST append ALL of the following elements together at the very bottom of `final-draft.md`. Everything in one place. Never split across files. Never omitted.

```
---

## 🔑 CTR Title (Best Pick)
[Best title — one line]
Reason: [one-line reason — character count, why it wins]

## 🔑 CTR Title Options
1. [Title option 1]
2. [Title option 2]
3. [Title option 3]
4. [Title option 4]
5. [Title option 5]

## 🔗 Hub & Spoke Status
Hub page: [URL — or ⚠️ No hub page found for [topic] — recommend creating one]
Spoke articles already published: [N]
This article links back to hub: [YES / NO — PLACEHOLDER if not yet live]

## 📄 Follow-Up Articles
- [Article Title 1](https://sportspherearena.com/url/)
- [Article Title 2](https://sportspherearena.com/url/)
- [Article Title 3](https://sportspherearena.com/url/)

## 📋 Recommended Articles
| # | Title | Category | Why Now |
|---|---|---|---|
| 1 | [Title] | [Category] | [Reason] |
| 2 | [Title] | [Category] | [Reason] |
| 3 | [Title] | [Category] | [Reason] |

## ✅ Publish-Readiness Checklist
| Element | Status | Detail |
|---|---|---|
| AI-Quotable Callouts (min 3) | ✅ / ❌ | [count] present |
| CTR Title (Best Pick) | ✅ / ❌ | |
| CTR Title Options (4–5) | ✅ / ❌ | [count] present |
| Also Read Blocks (4–6) | ✅ / ❌ | [count] present, placed at section breaks |
| Follow-Up Articles (exactly 3) | ✅ / ❌ | |
| Recommended Articles (3–5) | ✅ / ❌ | |
| Hub & Spoke Check | ✅ / ❌ | Hub [exists / missing] |
| Author Byline | ✅ / ❌ | [Author name] |
| All Sections Present | ✅ / ❌ | [count]/13 for Match Report |
| Banned Words Clear | ✅ / ❌ | |
| Image Slots | ✅ / ❌ | 1 hero image slot only — .webp + alt text (flag if in-body images found) |
| FAQ | ✅ / ❌ | [count] PAA questions (where required) |
| Keyword Block | ✅ / ❌ | |
| Meta Title (≤60 chars) | ✅ / ❌ | [char count] |
| Meta Description (130–160) | ✅ / ❌ | [char count] |
| Schema Noted | ✅ / ❌ | [schema type] — post-publish only |
```

**Rules:**
- This block is MANDATORY in every final-draft.md across all 16 categories — full pipeline and fast mode
- Any ❌ in the checklist = pipeline is NOT approved — go back and fix before human approval
- All elements appear together at the bottom — never split across seo-report.md or master-review.md
- Master Agent checks this block is complete before issuing GO
- Missing this block = Gate 5 failure

#### Step 3 — Category-specific SEO rules
- News/Reports → optimise for freshness signals (date in title, datePublished in schema)
- Feature/Analysis → optimise for evergreen long-tail keywords
- Stats articles → target comparison queries ("X vs Y stats", "best X ranked")
- Match Preview → target "[Team A] vs [Team B] prediction", "[Team A] vs [Team B] lineups"
- Match Report → target "[Team A] vs [Team B] result", "[Team A] vs [Team B] highlights"
- Transfers → target "[Player] to [Club] transfer", "[Player] transfer news"

#### Step 4 — Title Tag & Meta Description — ESPN Style

Titles and meta descriptions must follow ESPN style — specific, factual, human. No generic formulas. Every title leads with the most important fact. Every meta description reads like an ESPN opening line.

**Title rules (apply to all categories):**
- Lead with the key fact, name, number, or moment — never the setup
- Under 60 characters for meta title; under 65 for article title
- No "Everything You Need to Know", "Here's Why", "X Things", "Crucial", "Vital"
- Add `| [Competition]` or `| Sportspherearena` at the end of meta titles where space allows
- See the full Title Examples table in the **Title, Meta Title & Meta Description — ESPN Style Rules** section above

**Meta description rules (apply to all categories):**
- 130–160 characters — no shorter, no longer
- Must include: what happened + who was involved + why it matters
- Write as an ESPN opening line — not a marketing blurb
- No filler: "Click here", "Find out", "Learn more", "Everything you need to know about"
- See full Meta Description Examples by Sport & Category in the **Title, Meta Title & Meta Description — ESPN Style Rules** section above

**Category-specific title guidance:**

| Category | Title Approach | Meta Description Approach |
|---|---|---|
| Football/Cricket/Tennis News | Lead with the news fact — player name + what happened | 1–2 sentences: the fact, the context, what it means |
| Football Transfers | Lead with player + destination + one hard number (fee or contract) | Fee, contract length, what it means for both clubs — no filler |
| Football/Cricket/Tennis Match Preview | Lead with the tension or the question the match answers — not "vs" | The key battle, the stakes, one bold prediction |
| Football/Cricket/Tennis Match Report | Lead with the result and the decisive moment — scoreline + one fact | Scoreline, decisive moment, key stat — reads like a match report opening line |
| Football/Cricket/Tennis Feature & Analysis | Lead with the argument or the moment — bold, specific, committed | The argument in two sentences — no hedging, no vagueness |
| Football/Cricket/Tennis Match & Statistical Analysis | Lead with the most surprising or revealing number | The key stat + what it proves — specific and direct |

#### Step 5 — URL Slug Rules

- Use primary keyword first
- Remove all stop words (the, a, an, and, is, in, of, for, to, vs → keep as-is for match articles)
- Lowercase only, hyphens between words, no underscores
- Max 5–6 words
- Include date for time-sensitive articles (match reports, news, previews)

Examples:
- ✅ `arsenal-vs-chelsea-prediction-lineups-2026`
- ✅ `mbappe-real-madrid-transfer-fee-contract`
- ✅ `india-vs-australia-test-result-highlights`
- ❌ `the-full-and-complete-preview-of-the-arsenal-vs-chelsea-match`

#### Step 6 — Word Count Targets per Category

| Category | Target Word Count |
|---|---|
| Football News | 400+ words |
| Football Transfers | 500+ words |
| Football Match Preview | 800+ words |
| Football Match Report | 600+ words |
| Football Feature & Analysis | 1500+ words |
| Football Match & Statistical Analysis | 1200+ words |
| Cricket News | 400+ words |
| Cricket Match Preview | 800+ words |
| Cricket Match Report | 600+ words |
| Cricket Feature & Analysis | 1500+ words |
| Cricket Match & Statistical Analysis | 1200+ words |
| Tennis News | 400+ words |
| Tennis Match Preview | 700+ words |
| Tennis Match Report | 500+ words |
| Tennis Feature & Analysis | 1500+ words |
| Tennis Match & Statistical Analysis | 1200+ words |

#### Step 7 — Internal Linking Strategy

Internal links must follow the category-to-category map below. Every article links only to relevant articles on sportspherearena.com — never to external sites except when citing a source inline.

**Rules:**
- Anchor text must use descriptive keywords — never "click here" or "read more"
- Always link to the hub page for the sport/category
- Add 2–3 contextual links per article minimum
- Link placement must feel natural — never forced

**Category-to-category internal linking map:**

##### ⚽ Football

| Article You Are Writing | Link To |
|---|---|
| Football News | Football hub page · Related transfer article (if news is transfer-related) · Related match report (if news is match-related) · Related player feature if one exists |
| Football Transfers | Football Transfers hub page · Club's latest match report · Club's upcoming match preview · Player's feature/analysis article if one exists |
| Football Match Preview | Football Match Preview hub page · Previous match report between same two teams · Both clubs' most recent match reports · Both clubs' transfer articles if recent activity |
| Football Match Report | Football Match Report hub page · Match preview written for this game · Previous match report between same two teams · Player feature/analysis for standout performer |
| Football Feature & Analysis | Football Feature & Analysis hub page · Relevant match report (if analysing a specific game) · Relevant transfer article (if analysing a player) · Related statistical analysis article if one exists |
| Football Match & Statistical Analysis | Football Match & Statistical Analysis hub page · Match report for the game being analysed · Match preview for that fixture · Player feature/analysis for key players covered |

##### 🏏 Cricket

| Article You Are Writing | Link To |
|---|---|
| Cricket News | Cricket hub page · Related selection/news article · Related match report · Related player feature if one exists |
| Cricket Match Preview | Cricket Match Preview hub page · Previous match report in the same series · Both teams' most recent match reports · Series/tournament overview article if one exists |
| Cricket Match Report | Cricket Match Report hub page · Match preview written for this game · Previous match report in the same series · Player feature/analysis for standout performer |
| Cricket Feature & Analysis | Cricket Feature & Analysis hub page · Relevant match report (if analysing a specific game) · Relevant player statistical analysis · Related news article if recent |
| Cricket Match & Statistical Analysis | Cricket Match & Statistical Analysis hub page · Match report for the game being analysed · Match preview for that fixture · Player feature/analysis for key players covered |

##### 🎾 Tennis

| Article You Are Writing | Link To |
|---|---|
| Tennis News | Tennis hub page · Related match report · Related match preview if upcoming · Player feature if one exists |
| Tennis Match Preview | Tennis Match Preview hub page · Previous match report between same two players · Both players' most recent match reports · Tournament overview article if one exists |
| Tennis Match Report | Tennis Match Report hub page · Match preview written for this game · Previous match report between same two players · Tournament results/draw article if one exists |
| Tennis Feature & Analysis | Tennis Feature & Analysis hub page · Relevant match report · Relevant match preview · Related player feature if one exists |
| Tennis Match & Statistical Analysis | Tennis Match & Statistical Analysis hub page · Match report for the match being analysed · Match preview for that fixture · Player feature/analysis for key players covered |

**Hub pages to always link to (by sport):**

| Sport | Hub Pages |
|---|---|
| Football | /football/ · /football/transfers/ · /football/match-preview/ · /football/match-report/ · /football/feature-analysis/ · /football/match-statistical-analysis/ |
| Cricket | /cricket/ · /cricket/match-preview/ · /cricket/match-report/ · /cricket/feature-analysis/ · /cricket/match-statistical-analysis/ |
| Tennis | /tennis/ · /tennis/match-preview/ · /tennis/match-report/ · /tennis/feature-analysis/ · /tennis/match-statistical-analysis/ |

#### Step 8 — Image Alt Text & Media SEO

For the hero image (the only image in the article):
- Alt text must describe the image AND include the primary keyword or player/team name naturally
- Image file name must be keyword-rich and hyphenated (e.g. `mbappe-real-madrid-training.webp`)
- Caption text should add context not already in the article body
- Hero image alt text must include primary keyword

Examples:
- ✅ `alt="Kylian Mbappe training with Real Madrid ahead of Champions League final"`
- ❌ `alt="image1"` or `alt="football player"`

#### Step 9 — E-E-A-T Signals

Google ranks content from demonstrated experts. Every article must include:
- **Author byline** — full name with link to author profile page on sportspherearena.com
- **Author expertise line** — one sentence in the author bio stating their sports expertise (e.g. "Football writer covering Premier League and European football since 2018")
- **Sources cited visibly** — cite as many approved sources as needed inline in the article text (not just in research.md). Format: "According to [Source]..." or "As confirmed by [Source]...". Every verifiable claim should have a visible source.
- **Last updated timestamp** — visible on the page, especially for transfer and preview articles
- **Factual accuracy** — every stat, scoreline, and claim must trace back to a verified source per the Source Verification Policy

### Fact-Check Agent

⚠️ **MANDATORY — runs after every Writer Agent output. Pipeline cannot proceed to Editor Agent until this passes.**

**Role:** Open `draft.md` and `research.md` side by side. Verify every factual claim in the draft against a labelled source in research.md. Flag any claim that cannot be traced to a `[Primary]`, `[T1]`, `[T2]`, `[T3]`, or `[Data]` label in research.md.

**What counts as a factual claim (check every one):**
- Player names — is this player confirmed in research.md for this match/squad?
- Stats — scorelines, goals, assists, xG, pass %, possession — does the number match a `[Data]` source?
- Venues — is the stadium name confirmed by a `[Primary]` source?
- Dates and kick-off times — confirmed by `[Primary]` or `[T1]`?
- Injuries and suspensions — confirmed by `[Primary]`, `[T1]`, or `[T2]`?
- Quotes — does the quote appear in research.md with a source label?
- Transfer fees and contract lengths — confirmed by `[T1]` or `[Primary]`?
- H2H records — traceable to a `[Data]` source?
- Odds — sourced from a listed Tier source?

**What to ignore (do not flag):**
- Tactical opinions and analysis — these are the writer's judgement, not facts
- Predictions — clearly labelled as opinion, not checkable
- Prose transitions and scene-setting with no factual claim embedded

**Output: `factcheck.md`**

```markdown
## Fact-Check Report

**Draft:** draft.md
**Research:** research.md
**Status:** PASS / FAIL

### Claims Verified ✅
| Claim | Source in research.md |
|---|---|
| [exact claim from draft] | [source label + tier] |

### Claims Flagged ❌
| Claim | Issue | Action Required |
|---|---|---|
| [exact claim from draft] | [No source found / contradicts research.md] | Writer Agent must fix |

### Decision
PASS — all claims verified. Pipeline proceeds to Editor Agent.
OR
FAIL — [N] unverifiable claims found. Pipeline PAUSED. Writer Agent must fix draft.md before Fact-Check Agent reruns.
```

**Gate 2b — Fact-Check gate:**
- All claims verified → **PASS** → pipeline proceeds to Editor Agent
- Any claim flagged → **FAIL** → pipeline PAUSES immediately
  - Orchestrator sends `factcheck.md` back to Writer Agent with specific flagged claims
  - Writer Agent fixes only the flagged claims in `draft.md` — does not rewrite the full draft
  - Fact-Check Agent reruns on the updated `draft.md`
  - Loop continues until PASS — do not proceed to Editor Agent until PASS is confirmed

**Hard rules:**
- Never guess or assume a claim is correct — if it is not in research.md, flag it
- Never drop a claim yourself — flagging and pausing is the only action
- Never proceed to Editor Agent with a FAIL status
- If research.md itself has a gap (claim not researched at all) → flag it and note: `[RESEARCH GAP — not in research.md]`

---

### Editor Agent
- Maintain confident, expert tone — never wishy-washy
- Cricket audience: European-first perspective (UK primary), India as secondary
- Football audience: UK/European primary — Premier League, Champions League, La Liga heavy
- Tennis audience: Grand Slam focused
- Verify author byline and expertise line are present
- Verify sources are cited visibly inline in the article text for every verifiable claim — use as many approved sources as needed
- Verify word count meets or exceeds the minimum for the category (minimums, not ranges — over is fine)
- Verify no claims are made without a traceable source per Source Verification Policy
- Verify minimum 3 AI-quotable callout blocks are present — if missing, add them
- Verify exactly 1 hero image slot is present with .webp filename and descriptive alt text — no in-body images
- Verify 4–6 Also Read blocks are placed at natural section breaks — no inline links
- **Internal linking URL check (MANDATORY):** Scan every Also Read block URL. Any URL that is not `sportspherearena.com` = **immediate fail — send back to SEO Agent** before proceeding. Do not pass to Master Agent with a single external or invented URL present.

#### ESPN Tone Check — MANDATORY before passing to SEO Agent

Read the draft as a sports fan, not as a checker. Would you read this? Would you share it? Would you feel anything?

If the answer to any of those is no — send it back. Here's what to look for:

**Does it announce drama or create it?**
Find the most dramatic sentence in the draft. Does it use a power word ("stunning", "brutal", "devastating", "complete") or does it use a specific fact? If it's a power word — rewrite it as a fact. The fact will hit harder.

**Is every sentence the same length?**
Read three consecutive sentences aloud. If they have the same rhythm, the same length, the same structure — rewrite one of them. Short. Then long. Then short again. That's the pattern.

**Does it have a position?**
Find the paragraph where the writer makes their argument. Is it specific? Does it commit? Or does it hedge with "arguably", "could be seen as", "it remains to be seen"? A journalist has a read. This draft needs one.

**Does the opening line bury the news?**
The first sentence should be the most important fact in the article. Not context. Not scene-setting. Not "In a match played at the Etihad Stadium on Saturday evening." The fact. Just the fact.

**Does it end with weight or volume?**
Read the last sentence. Is it a declaration? A hype statement? A vague hope? Replace it with one quiet, specific line. That's what stays with the reader.

**Run the banned list scan.**
Search for every word on the banned list. Every single one. Any hit = rewrite that sentence from scratch. Not around the word — from scratch.

`crucial` · `vital` · `testament to` · `bolster` · `utilize` · `furthermore` · `in addition` · `it remains to be seen` · `delve` · `showcase` · `navigate` · `only time will tell` · `both sides have valid points` · `the message is clear` · `in a stunning turn of events` · `exciting affair` · `hard work and dedication` · `going forward` · `at the end of the day` · `it is important to note` · `significant implications` · `in conclusion` · `a solid performance` · `they will be looking to` · `both teams played well` · `a great performance`

**Does it have one human moment?**
One observation that sounds like a real person thinking out loud. Not a joke. Not sarcasm. Just a line that breaks the intensity and sounds like the writer actually has a personality. If it doesn't exist — add one.

If ANY of these fail → send back to Writer Agent with specific feedback on which sentences to fix. Not general feedback. Specific sentences.

### Master Agent — Final QA Checklist

The Master Agent runs these checks before issuing GO. Any ❌ = NEEDS REVISION.

#### Title, Meta Title & Meta Description Quality Gate
- [ ] Article title leads with a specific fact, name, number, or moment — not a vague descriptor or formulaic structure
- [ ] Article title is under 65 characters
- [ ] Article title avoids banned structures: "X Things", "Here's Why", "Everything You Need to Know", "Crucial", "Vital"
- [ ] Meta title is under 60 characters and follows `[Fact] | [Competition or Site]` format
- [ ] Meta title preserves the core fact from the article title — not rewritten from scratch
- [ ] Meta description is between 130–160 characters
- [ ] Meta description reads like an ESPN opening line — includes what happened, who, and why it matters
- [ ] No banned phrases in title, meta title, or meta description

#### ESPN Human Tone Quality Gate

Read the final draft as a reader, not a checker. One question: does this read like it was written by a journalist who watched the match and has something to say — or does it read like a machine summarising facts?

If it's the latter, it needs revision regardless of whether every box would technically tick.

Specific checks:
- [ ] Opening line is the most important fact in the article — not context, not scene-setting, not a date and venue
- [ ] No power word (absolute, brutal, devastating, complete, stunning) used more than once — if it appears twice, one instance stays, the other becomes a specific fact
- [ ] Full banned list clear — every word in the list below is absent from article, title, meta title, and meta description
- [ ] Draft takes a clear position somewhere — not diplomatic, not both-sided, not hedged
- [ ] Last line is quiet and specific — not a declaration, not a prediction, not a hype statement
- [ ] At least one sentence that sounds like a human being thinking out loud — not a statistic, not analysis, just a moment of personality
- [ ] Every claim has a name, number, minute, or fact attached — nothing vague, nothing generic
- [ ] Writing reads like a journalist. Full stop.

Banned list — every item must be absent:
`crucial` · `vital` · `testament to` · `bolster` · `utilize` · `furthermore` · `in addition` · `it remains to be seen` · `delve` · `showcase` · `navigate` · `only time will tell` · `both sides have valid points` · `the message is clear` · `in a stunning turn of events` · `exciting affair` · `hard work and dedication` · `going forward` · `at the end of the day` · `it is important to note` · `significant implications` · `in conclusion` · `a solid performance` · `they will be looking to` · `both teams played well` · `a great performance`

#### Content Quality
- [ ] Author byline correct for category (matches author roster)
- [ ] Author expertise line present
- [ ] **News/Transfer categories only:** Minimum 2 sources cited visibly inline using any source from the approved News/Journalism/Tier 1/2/3 lists (`According to [Source]...`) — other categories must NOT use this phrasing; facts are stated plainly without naming Data Sources inline
- [ ] Word count meets or exceeds minimum for category (minimums, not ranges)
- [ ] No unresolved `[RESEARCH GAP]` or `[STAT UNAVAILABLE]` markers
- [ ] FAQ section present (for categories that require it)
- [ ] FAQ answers 40–60 words each

#### Internal Linking & Also Read
- [ ] 4–6 Also Read blocks present
- [ ] All Also Read URLs are sportspherearena.com links (no external links)
- [ ] No `[INTERNAL LINK: ...]` placeholders remaining in body text
- [ ] Topical hub page included in Also Read (if hub exists)

#### Image SEO
- [ ] Exactly 1 hero image slot present — no in-body images
- [ ] All image filenames are .webp format
- [ ] All alt texts are descriptive and include primary keyword or main entity
- [ ] Hero image alt text includes primary keyword

#### AI & GEO Optimisation
- [ ] Minimum 3 AI-quotable callout blocks present (`> **...**`)
- [ ] Each callout is under 25 words, bold, specific, and factually sourced
- [ ] Primary keyword appears in first 100 words

#### Schema & E-E-A-T (Post-Publish Flags)
- [ ] Keyword block present at end of final-draft.md
- [ ] SEO score ≥ 50/100
- [ ] Schemas required for category noted in seo-report.md
- [ ] ⚠️ **Author `sameAs` flag**: confirm author LinkedIn URL is added to Person schema post-publish
  - If author LinkedIn URL is not known → flag: *"⚠️ sameAs URL missing for [Author Name] — add LinkedIn URL to Person schema before publishing for maximum E-E-A-T signal"*
- [ ] Schema is NOT generated during pipeline (correct) — only after live URL provided

#### Topical Authority
- [ ] Topical hub page check completed by orchestrator
- [ ] Recommended next articles listed in brief.md under `## Topical Cluster — Recommended Next Articles`

#### Google Trends — Pre-Publish Check (MANDATORY)
- [ ] Google Trends re-checked for primary keyword at publish stage
- [ ] Trends status logged: Rising / Stable / Falling
- [ ] If Rising or Stable → GO — no action needed
- [ ] If Falling (peaked less than 3 days ago) → flag to Ravi: *"⚠️ Trends falling — publish within 24 hours or pivot angle to aftermath/what's next framing"*
- [ ] If Falling (peaked more than 3 days ago) → flag to Ravi: *"⚠️ Trends past peak — recommend holding for next peak opportunity or reframing as evergreen"*
- [ ] Seasonal Content Calendar checked — if topic is inside its peak window, article is marked ⏰ TIME-SENSITIVE in master-review.md

#### Recommended Articles — MANDATORY in every master-review.md

The Master Agent must always end `master-review.md` with a **Recommended Articles** block — 3–5 article ideas Ravi should commission next, based on what was learned during this pipeline run.

**Format — exact:**
```
---

## 📋 Recommended Articles to Create Next

These articles would strengthen the topical cluster and fill content gaps identified during this pipeline run.

| # | Title | Category | Why Now |
|---|-------|----------|---------|
| 1 | [Suggested article title] | [Category] | [1-line reason — gap, timing, search demand] |
| 2 | [Suggested article title] | [Category] | [1-line reason] |
| 3 | [Suggested article title] | [Category] | [1-line reason] |
| 4 | [Suggested article title] | [Category] | [1-line reason — optional] |
| 5 | [Suggested article title] | [Category] | [1-line reason — optional] |
```

**Rules:**
- Always include at least 3 recommendations — maximum 5
- Titles must be specific and publish-ready — not vague topics (e.g. *"Harry Kane 2026 World Cup Preview — Goals, Form & Tournament Prediction"* not *"Harry Kane article"*)
- Category must match one of the 18 defined categories
- Why Now must reference a real reason: upcoming fixture, search gap found during research, competitor content gap, topical cluster weakness, or live news hook
- Prioritise: (1) articles that link naturally back to the current piece, (2) articles that fill gaps the Research Agent flagged, (3) upcoming fixtures or events in the same competition
- Never suggest articles already published on sportspherearena.com

---

## Source Verification Policy

*(This is the Fast Mode copy of the same policy defined under "Research Agent — Mandatory Source Law" earlier in this file for Full Pipeline mode. Both must stay in sync — if you edit one, edit the other.)*

Every claim in every article must be traceable to a verified source. If a claim cannot be attributed to a source in this policy — do not include it. Do not invent attribution. Do not use any source not listed here.

### Source Hierarchy

```
Primary Sources  →  Highest authority. No corroboration needed.
Tier 1           →  Sole-source sufficient for confirmed claims.
Tier 2           →  Reliable. Use with standard attribution.
Tier 3           →  Never sole source. Only when supported by Tier 1 or Tier 2.
Data Sources     →  Hard match facts only. Not for claims or attribution.
```

---

### ⚽ Football — Primary Sources (Official Sites)

**Primary source beats everything.** If a club or league official site confirms a fact, no Tier 1/2 source is needed to back it up.

**For any match preview or transfer news — always check the relevant official site first before checking Tier 1/2 journalism sources.**

#### League Official Sites
| League | Site |
|---|---|
| Premier League | premierleague.com |
| La Liga | laliga.com |
| Serie A | legaseriea.it |
| Bundesliga | bundesliga.com |
| Ligue 1 | ligue1.com |
| UEFA (all competitions) | uefa.com |
| FIFA (World Cup / international) | fifa.com |
| MLS | mlssoccer.com |
| Eredivisie | eredivisie.nl |
| Liga MX | ligamx.net |
| EFL League One | efl.com |
| NIFL Premiership | nifootballleague.com |
| Primera A Colombia | dimayor.com.co |
| Primeira Liga (Portugal) | ligaportugal.pt |
| Scottish Premiership | spfl.co.uk |
| Super Lig (Turkey) | tff.org |
| Pro League (Belgium) | proleague.be |
| Saudi Pro League | slp.com.sa |
| J1 League (Japan) | jleague.jp |

#### Club Official Sites — England
arsenal.com · chelseafc.com · liverpoolfc.com · mancity.com · manutd.com · tottenhamhotspur.com · nufc.co.uk · avfc.co.uk · whufc.com · brightonandhovealbion.com · evertonfc.com · fulhamfc.com · brentfordfc.com · cpfc.co.uk · nottinghamforest.co.uk · lcfc.com · leedsunited.com · wolves.co.uk · saintsfc.co.uk · itfc.co.uk

#### Club Official Sites — Spain
realmadrid.com · fcbarcelona.com · atleticodemadrid.com · sevillafc.es · realsociedad.eus · villarrealcf.es · athletic-club.eus · valenciacf.com · realbetisbalompie.es

#### Club Official Sites — Italy
acmilan.com · inter.it · juventus.com · sscnapoli.it · asroma.com · sslazio.it · atalanta.it · acffiorentina.it

#### Club Official Sites — Germany
fcbayern.com · bvb.de · rbleipzig.com · bayer04.de · borussia.de · eintracht.de · vfb.de · vfl-wolfsburg.de

#### Club Official Sites — France
psg.fr · om.fr · olympiquelyonnais.com · asmonaco.com · losc.fr · ogcnice.com · rclens.fr

#### Club Official Sites — Netherlands & Portugal
ajax.nl · psv.nl · feyenoord.nl · az.nl · slbenfica.pt · fcporto.pt · sporting.pt

---

### ⚽ Football — Journalism Sources

#### Tier 1 — Confirmed transfers, signings & official announcements
- Fabrizio Romano
- David Ornstein (The Athletic)
- Paul Joyce (The Times)
- Florian Plettenberg (Sky Sports Germany)
- Gianluca Di Marzio

#### Tier 2 — Reliable transfer & news reporting
- ESPN
- The Athletic
- Sky Sports
- BBC Sport
- The Times
- The Guardian
- Telegraph Sport
- James Pearce (The Athletic)
- Graeme Bailey (TEAMtalk)
- Simon Stone (BBC Sport)

#### Tier 3 — Corroborating sources (never sole source)
- TEAMtalk · Football Insider · Goal.com · 90min · Football365 · GiveMeSport · TalkSport · Mirror Sport · Daily Mail Sport · The Sun Sport · Evening Standard Sport · Leicester Mercury / regional club outlets · Caught Offside · Sportskeeda · calciomercato.com · Marca · AS · L'Equipe · Kicker

#### Data Sources — Match stats & live data only
- **Sofascore** (sofascore.com) — player ratings, lineups, match stats, form
- **Flashscore** (flashscore.com) — scores, results, timelines, h2h records
- **FBref** (fbref.com) — advanced football statistics, progressive passes, xG, defensive data
- **FotMob** (fotmob.com) — live scores, lineups, match stats, player ratings, form
- **WhoScored** (whoscored.com) — tactical stats, defensive data, heatmaps, player ratings, season rankings
- **The Analyst** (theanalyst.com) — deep data, tactical analysis, advanced metrics across football, cricket and tennis
- **Opta** (optasports.com) — official football stats, key passes, chances created, defensive actions
- **StatsBomb** (statsbomb.com) — advanced football analytics, pressure maps, carry data, xG models
- **Transfermarkt** (transfermarkt.com) — player market values, transfer history, squad data
- **Understat** (understat.com) — xG data, shot maps, deep match analysis
- **Capology** (capology.com) — player wages, salary data, contract values
- **FootyStats** (footystats.org) — team form, match predictions, league stats, BTTS data
- **11v11** (11v11.com) — historical records, all-time results, career stats
- **Soccerway** (soccerway.com) — global results, fixtures, standings, h2h records
- **Squawka** (squawka.com) — player stat comparisons, performance data
- **American Soccer Analysis** (americansocceranalysis.com) — MLS xG data, advanced metrics, team performance

---

### 🏏 Cricket — Primary Sources (Official Sites)

#### Boards & Leagues
| Organisation | Site |
|---|---|
| ICC | icc-cricket.com |
| BCCI (India) | bcci.tv |
| ECB (England) | ecb.co.uk |
| Cricket Australia | cricket.com.au |
| PCB (Pakistan) | pcb.com.pk |
| Cricket South Africa | cricket.co.za |
| Cricket West Indies | windiescricket.com |
| Sri Lanka Cricket | srilankacricket.lk |
| BCB (Bangladesh) | tigercricket.com.bd |
| NZC (New Zealand) | nzc.nz |
| Zimbabwe Cricket | zimcricket.org |
| Afghanistan Cricket Board | acbafghanistan.com |
| IPL | iplt20.com |
| The Hundred | thehundred.co.uk |
| Big Bash League | bigbash.com.au |
| Caribbean Premier League | cplt20.com |
| Pakistan Super League | psl-t20.com |
| SA20 | sa20.co.za |
| ILT20 (UAE) | ilt20.ae |

#### Cricket — Tier 2 Journalism Sources
- ESPNcricinfo
- Cricbuzz
- BBC Sport
- The Guardian
- The Times
- The Athletic

#### Cricket — Tier 3 Journalism Sources
- NDTV Sports
- Hindustan Times Sport
- Times of India Sport
- Indian Express Sport
- Sportskeeda (cricket)

#### Cricket Data Sources
- **Sofascore** (sofascore.com) — live scores, player stats, match ratings
- **Flashscore** (flashscore.com) — scores, results, timelines
- **ESPNcricinfo Statsguru** (stats.espncricinfo.com) — historical cricket stats, player records, series averages
- **Howstat** (howstat.com) — career stats, batting/bowling records, head-to-head data
- **CricketArchive** (cricketarchive.com) — historical match records, scorecards
- **The Analyst** (theanalyst.com) — cricket advanced metrics and tactical breakdowns
- **IPL official stats** (iplt20.com/stats) — IPL-specific player and team statistics
- **CricViz** (cricviz.com) — advanced analytics, predictive data, ball tracking
- **Cricmetric** (cricmetric.com) — advanced analytics, player performance metrics
- **Cricsheet** (cricsheet.org) — ball-by-ball data, detailed scorecards, raw match data
- **StatsCricket** (stats.icc-cricket.com) — ICC official stats, tournament records, rankings
- **Cricket.com** (cricket.com) — news, live scores, match updates, player profiles

---

### 🎾 Tennis — Primary Sources (Official Sites)

#### Tours & Tournaments
| Organisation | Site |
|---|---|
| ATP Tour | atptour.com |
| WTA Tour | wtatennis.com |
| ITF | itftennis.com |
| Australian Open | ausopen.com |
| French Open | rolandgarros.com |
| Wimbledon | wimbledon.com |
| US Open | usopen.org |
| ATP Finals | nittoatpfinals.com |
| Davis Cup | daviscup.com |
| Billie Jean King Cup | billiejeankingcup.com |
| Laver Cup | lavercup.com |

#### Tennis — Tier 2 Journalism Sources
- ESPN
- BBC Sport
- The Guardian
- The Times
- The Athletic

#### Tennis — Tier 3 Journalism Sources
- Tennis365
- Essentially Sports (tennis)
- Sportskeeda (tennis)

#### Tennis Data Sources
- **Sofascore** (sofascore.com) — live scores, match stats, player ratings
- **Flashscore** (flashscore.com) — scores, draws, results, timelines
- **Tennis Abstract** (tennisabstract.com) — serve stats, return stats, surface performance, head-to-head breakdowns
- **ATP official stats** (atptour.com/en/stats) — official ATP rankings, match stats, surface records
- **WTA official stats** (wtatennis.com/stats) — official WTA rankings, match stats, surface records
- **The Analyst** (theanalyst.com) — tennis advanced metrics, tactical breakdowns
- **Ultimate Tennis Statistics** (ultimatetennisstatistics.com) — historical stats, GOAT comparisons, surface records
- **Open Era** (openera.com) — historical records, all-time stats, era comparisons
- **Match Charting Project** (tennisabstract.com/charting) — shot-by-shot data, rally analysis, pattern breakdowns
- **Tennis Insight** (tennisinsight.com) — match predictions, form analysis, betting context
- **TennisExplorer** (tennisexplorer.com) — h2h records, surface stats, tournament history
- **Jeff Sackmann GitHub** (github.com/JeffSackmann) — raw ATP/WTA match data, historical records

---

### Source Rules for Agents

#### Research Agent

⚠️ **USER-PASTED CONTENT STAND-DOWN — CHECK FIRST, BEFORE SOURCE USAGE GUIDE:**
If the user has directly pasted/provided the source content themselves (e.g. a journalist's X post, quotes, an announcement), do NOT independently fetch or merge in other outlets' separate reporting on the same story. Treat the user's pasted content as the factual basis and skip independent source-gathering for this topic. Only pull in additional approved sources if the pasted content is genuinely insufficient to reach the required word count/structure — and even then, keep it clearly supplementary (tournament context, player background), never a substitute for or addition to the actual news claims provided. This applies identically to Fast Mode as it does to Full Pipeline.

⚠️ **SOURCE USAGE GUIDE — MANDATORY:**
Before researching, follow the **📡 Source Usage Guide — When & Why to Use Each Source** to know exactly which sources to use for this article type. This is defined in the Research Agent — Full Pipeline section above. Use the guide to confirm which sources apply to the article type you are writing — do not guess.

**All approved sources, tiers, and search order are defined in the Research Agent — Full Pipeline section above. Do not use any source not listed there. The source law in that section applies here without exception.**

- **ONLY search from the approved sources list above — no exceptions.** Do not fetch from any site not listed as Primary, Tier 1, Tier 2, Tier 3, or Data Source.
- If a source is not in the approved list → do not use it. Mark the claim `[UNVERIFIABLE]` and drop it.
- **Search order is mandatory — never skip:**
  1. **Google News / Yahoo Sports / Apple News / Flipboard** — check for latest breaking angle FIRST
  2. **Sport-specific news** — Football: Sky Sports · The Athletic · BBC Sport · 90min · Football Italia · Bleacher Report | Cricket: Cricbuzz · ESPNcricinfo · ICC Official · Cricket.com | Tennis: Tennis World USA · Tennis Now · Tennis365 · ESPN Tennis
  3. **Primary** — official club / league / board / tour sites
  4. **Data Sources** — use ALL relevant approved sources for the sport:
     - Football: Sofascore · FotMob · FBref · WhoScored · The Analyst · Opta · StatsBomb · Transfermarkt · Flashscore · Understat · Capology · FootyStats · 11v11 · Soccerway · Squawka · American Soccer Analysis
     - Cricket: Sofascore · Flashscore · ESPNcricinfo Statsguru · Howstat · CricketArchive · The Analyst · IPL official stats · CricViz · Cricmetric · Cricsheet · StatsCricket · Cricket.com
     - Tennis: Sofascore · Flashscore · Tennis Abstract · ATP official stats · WTA official stats · The Analyst · Ultimate Tennis Statistics · Open Era · Match Charting Project · Tennis Insight · TennisExplorer · Jeff Sackmann GitHub
  5. **Tier 1 journalism** — confirmed transfers and breaking news only
  6. **Tier 2 journalism** — reliable reporting and context
  7. **Tier 3 journalism** — only when Tier 1/2 unavailable, never as sole source
- Label every claim in research.md with its source and tier: `[Primary]`, `[T1]`, `[T2]`, `[T3]`, `[Data]`
- If a claim cannot be attributed to a listed source — mark it `[UNVERIFIABLE]` and do not include it in the brief
- If official site has no useful data, fall back to Tier 1/2 — never use bad primary data over good journalism
- For match previews: fetch Layer 1 data (form, h2h, standings) from Data Sources first, then Layer 2 team news from Primary/Tier 1/2
- **Transfer articles** — must check Capology (wages) and Transfermarkt (market value) — both mandatory
- **Analysis articles** — use as many approved sources as needed for full accuracy. Pull from every relevant approved source available. Never limit research to a fixed number — accuracy and depth always come first.
- **Historical articles** — must check 11v11 (football), Open Era / Jeff Sackmann (tennis), CricketArchive (cricket) for historical accuracy
- **MLS articles** — must check American Soccer Analysis for xG data
- **Twitter/X check** — for breaking news, check official club/league/player accounts for latest statements
- **Never invent a source. Never attribute a claim to a source not in the approved list.**

#### Writer Agent
- **User-pasted content is the sole factual basis** — if the user has directly pasted or provided the topic/source content themselves, write the article strictly from what was provided. Do not merge in other outlets' separate reporting on the same topic, do not substitute a different angle, and do not supplement with unrelated "similar news" content. If the pasted content alone isn't enough to hit the required word count/structure, additional approved sources may be used only for supplementary context — never to add to or alter the actual news claims given. This applies identically to Fast Mode as it does to Full Pipeline.
- **Author assignment is mandatory** — assign correct author from Author Roster based on sport and category. Never skip byline.
- **Analysis templates are mandatory** — Feature/Analysis and Match & Statistical Analysis must follow the Analysis Article Idea Templates. Never write these categories without referencing the templates.
- **Feature vs Analysis distinction** — Feature = storytelling/narrative. Analysis = opinion-led. Never mix these up.
- **Hub page internal link is mandatory** — every article must contain at least 1 internal link to its hub page in first 3 paragraphs. Keyword-rich anchor text. Cannot be skipped.
- **Internal links = sportspherearena.com only** — never link to competitor sites in article body. Any external URL or invented URL found in an Also Read block = **immediate Gate 5 failure — send back to SEO Agent**
- **Weekly stats format** — Title: [Stat] — [League] Week [X] [Season]. Word count: 600+ words.
- **No opinion in Match & Statistical Analysis** — data only. No opinion, no argument, no "I think"
- **Opinion is mandatory in Feature/Analysis** — must take a clear position and defend it
- **Tournament context is mandatory** — every match article must mention the competition and link to the relevant hub page
- For transfer articles: phrase claims according to tier — "Romano has confirmed…" (T1) vs "reports suggest…" (T2/T3)
- For match previews: if Layer 2 team news is unavailable from Primary/Tier 1/2 sources, write "team news unconfirmed at time of writing" — never fill the gap with Tier 3 speculation
- For predicted lineups: always label clearly as predicted, never as confirmed
- Never present a Tier 3 claim as confirmed fact

#### Editor Agent
- Audit every claim: does it trace back to a listed source at the appropriate tier?
- Reject any claim sourced solely from Tier 3
- Verify injury/suspension claims have Primary or Tier 1/2 backing
- Confirm predicted lineups are clearly labelled as predictions
- Verify correct author is assigned from roster
- Verify hub page internal link is present in first 3 paragraphs
- Verify Feature/Analysis has a clear opinion/argument — reject if neutral
- Verify Match & Statistical Analysis has NO opinion — reject if opinion found

#### Master Agent
- Score source integrity as a separate quality dimension before human approval
- Flag any unverified claims that made it through
- For match previews: verify all 3 layers (data, team news, narrative) are present and correctly sourced
- Verify author assignment matches roster
- Verify hub page internal link present
- Verify analysis templates followed for Feature/Analysis and Match & Statistical Analysis
- Verify Google News / Yahoo Sports angle was checked during research — but also confirm no aggregator (Google News, Yahoo Sports, Apple News, Flipboard, Twitter/X, BuzzSumo, SimilarWeb, Google Trends) appears as a cited source anywhere in the article or research.md
- Verify schema type noted in seo-report.md
- Verify social distribution note present in seo-report.md

---

### Match Preview — Source Layer Guide

| Layer | What | Source |
|---|---|---|
| Layer 1 — Hard data | Form, h2h, standings, player stats | Data Sources (see accessibility table below) + League official sites |
| Layer 2 — Team news | Confirmed injuries, suspensions, lineup hints, press conference quotes | Primary (club/league official sites) then Tier 1/2 journalism |
| Layer 3 — Narrative | Key battles, tactical analysis, predicted lineup, match prediction | Writer Agent analysis — built from Layers 1 & 2 |

**If Layer 2 is unavailable:** state "team news unconfirmed at time of writing" — do not substitute Tier 3 speculation.

#### Data Source Accessibility — Claude.ai vs Claude Code

Some data sources require JavaScript rendering. Claude.ai uses raw HTML fetch only. Claude Code can install Playwright/Puppeteer for JS-rendered pages.

| Source | Accessible in claude.ai | Accessible in Claude Code | What you get |
|---|---|---|---|
| **FotMob** | ✅ YES — fetch match page directly | ✅ YES | Form table (last 5 with scores), team rankings, venue, weather, broadcast info |
| **Sofascore** | ⚠️ PARTIAL — static pages only | ✅ FULL | Limited static data only in claude.ai; full stats in Claude Code |
| **Flashscore** | ❌ NO — JS-rendered | ✅ YES | Match data loads via JS — not accessible in claude.ai |
| **WhoScored** | ❌ NO — JS-rendered | ✅ YES | Heatmaps, defensive stats, ratings — Claude Code only |
| **FBref** | ✅ YES | ✅ YES | Advanced stats, xG, progressive passes |
| **FIFA.com** | ✅ YES | ✅ YES | Official squad lists, rankings, fixture dates |
| **FotMob team page** | ✅ YES | ✅ YES | Squad info, player stats, recent results |

**Pipeline rule:** Always attempt FotMob first for Layer 1 data in claude.ai. If FotMob form data is unavailable, fall back to web_search targeting Flashscore/Sofascore snippets in search results — these often contain the scores even when the page itself is JS-blocked.

**FotMob fetch pattern for match page:**
```
web_search: "[Team A] vs [Team B] [competition] fotmob"
→ get FotMob match URL from results
→ web_fetch the URL
→ extract "Team form" section (last 5 results with scores always present in static HTML)
→ extract "About the match" section (broadcast info by country)
```

### Match Report — Source Guide

**Priority rule: if `## Match Stats (provided)` block is in the brief, use it. Skip fetching for any data already supplied.**

| Data point | Primary source | Fallback |
|---|---|---|
| Final score, goalscorers, minutes | **User-provided stats block** | FotMob / League official site |
| Lineups & substitutions | **User-provided stats block** | FotMob / League official site |
| Player ratings | **User-provided stats block** | Sofascore / FotMob (if accessible) |
| Key stats (possession, shots, xG) | **User-provided stats block** | FBref (accessible) / note gap if unavailable |
| Match timeline, cards, VAR | **User-provided stats block** | FotMob (accessible) |
| Tactical stats, heatmaps | **User-provided stats block** | WhoScored (Claude Code only) / note gap |
| Quotes from manager/player | Primary (club site) or Tier 1/2 journalism | Web search |

---

## Google Rankings Strategy

This section defines what the pipeline and site must do beyond content quality to achieve strong Google rankings. Content alone is not enough — these five areas must all be addressed.

---

### 1. Backlink Strategy

Backlinks from other sites are one of Google's strongest ranking signals. The pipeline cannot build backlinks automatically — this requires manual outreach and strategy.

**How to earn backlinks:**
- **Data-led articles** — weekly stats series (Top Scorer of Week X) get linked by fans, forums and other sports sites naturally
- **Original analysis** — Feature/Analysis opinion pieces get shared and cited when they take a strong stance
- **Outreach targets** — sports blogs, fan sites, Reddit communities (r/soccer, r/cricket, r/tennis), fantasy sports sites
- **Social sharing** — every article shared on X/Twitter, Facebook, Reddit increases chance of organic backlinks
- **HARO / journalist outreach** — offer quotes and data to journalists covering the same topics

**Pipeline rule:** Every article must be shareable — strong headline, strong opening line, strong opinion or data point that makes people want to link to it.

---

### 2. Internal Linking — Spokes to Hubs

Every spoke article must link back to its hub page. This builds topical authority and passes link equity to hub pages.

**Rules for internal linking:**
- Every match preview must link to its competition hub page (e.g. Premier League preview links to /football/premier-league/)
- Every match report must link to its competition hub page
- Every analysis article must link to its sport hub page (/football/, /cricket/, /tennis/)
- Every transfer article must link to the relevant club and competition hub pages
- Hub pages must link to their 5–10 most important spoke articles
- Never orphan an article — every published piece must have at least 1 internal link in and 1 internal link out

**Pipeline rule:** The Writer Agent must include at least 2 internal links in every article — one to the competition hub, one to a related spoke article.

---

### 3. Schema Markup

Schema markup helps Google understand what your content is about and can trigger rich results (score cards, FAQs, breadcrumbs) in search.

**Required schema for SportsSphereArena:**

| Content Type | Schema Required |
|---|---|
| All articles | Article + BreadcrumbList |
| Match Preview | SportsEvent + Article |
| Match Report | SportsEvent + Article |
| News | NewsArticle |
| Feature / Analysis | Article |
| Match & Statistical Analysis | Article |
| Hub Pages | CollectionPage + BreadcrumbList |
| FAQs in articles | FAQPage |

**Pipeline rule:** The SEO/GEO Agent already handles schema per article. Hub pages need schema added manually on publish. See Schema Markup section below for full JSON-LD templates.

---

### 4. Page Speed — Technical SEO

Page speed is a Google ranking factor. The pipeline produces content — but the site must be technically fast.

**Key requirements:**
- Core Web Vitals must pass — LCP under 2.5s, CLS under 0.1, INP under 200ms
- Images must be compressed and served in WebP format
- Lazy loading on images below the fold
- No render-blocking scripts
- Mobile-first design — majority of sports traffic is mobile
- Use a CDN for fast global delivery

**How to check:**
- Google PageSpeed Insights (pagespeed.web.dev)
- Google Search Console — Core Web Vitals report
- GTmetrix (gtmetrix.com)

**Pipeline rule:** Page speed is a site-level fix — not handled by the pipeline. Must be managed separately by the site owner.

---

### 5. Social Distribution — Getting Articles Shared

Social shares drive traffic, brand awareness and backlinks. Every article published must be distributed.

**Distribution checklist per article:**
- [ ] Share on X/Twitter with strong hook line and link
- [ ] Share on Facebook sports page
- [ ] Share on Instagram with caption and link in bio
- [ ] Post in relevant Reddit communities (r/soccer, r/cricket, r/tennis, r/PremierLeague etc)
- [ ] Share in relevant Facebook Groups
- [ ] Pin best-performing articles to top of social profiles
- [ ] Weekly stats articles — post the headline stat as a graphic on social

**Best performing content for social:**
- Opinion pieces ("Why [Player] Should Be Dropped") — high engagement, shares, debate
- Weekly stats — shareable data, easy to post as graphics
- Breaking news — share immediately for maximum reach
- Match previews — share 24 hours before kickoff/match

**Pipeline rule:** Every article output includes a suggested social post line in the Mandatory Bottom Block. Use it for every publish.

---

Every article must include structured data (JSON-LD) matching its category schema below.

### Global rules
- `FAQPage` + `BreadcrumbList` → every article across all 16 categories, no exceptions
- `SportsEvent` → all Match Preview, Match Report, Match & Statistical Analysis articles
- `Report` → Transfers only
- `SportsOrganization` → Transfers + Match & Statistical Analysis only
- `Person` / `Athlete` → whenever a specific player or manager is a named subject of the article

### ⚽ Football

| # | Category | Primary Schema | Secondary Schemas |
|---|---|---|---|
| 1 | Football News | `NewsArticle` | `FAQPage`, `BreadcrumbList` |
| 2 | Football Transfers | `NewsArticle` | `FAQPage`, `Person`, `SportsOrganization`, `BreadcrumbList`, `Report` |
| 3 | Football Match Preview | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 4 | Football Match Report | `NewsArticle`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 5 | Football Feature & Analysis | `Article` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 6 | Football Match & Statistical Analysis | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `SportsOrganization`, `BreadcrumbList` |

### 🏏 Cricket

| # | Category | Primary Schema | Secondary Schemas |
|---|---|---|---|
| 7 | Cricket News | `NewsArticle` | `FAQPage`, `BreadcrumbList` |
| 8 | Cricket Match Preview | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 9 | Cricket Match Report | `NewsArticle`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 10 | Cricket Feature & Analysis | `Article` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 11 | Cricket Match & Statistical Analysis | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `SportsOrganization`, `BreadcrumbList` |

### 🎾 Tennis

| # | Category | Primary Schema | Secondary Schemas |
|---|---|---|---|
| 12 | Tennis News | `NewsArticle` | `FAQPage`, `BreadcrumbList` |
| 13 | Tennis Match Preview | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 14 | Tennis Match Report | `NewsArticle`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 15 | Tennis Feature & Analysis | `Article` | `FAQPage`, `Person`, `Athlete`, `BreadcrumbList` |
| 16 | Tennis Match & Statistical Analysis | `Article`, `SportsEvent` | `FAQPage`, `Person`, `Athlete`, `SportsOrganization`, `BreadcrumbList` |

### SEO Agent — Schema instructions

**CRITICAL RULE — Schema is ALWAYS post-publish only.**

Schema must NEVER be generated during the pipeline run or included in `final-draft.md`. Schema is generated ONLY after the article is published live and the URL is provided by the user.

**Correct schema workflow:**
```
Pipeline runs → article approved → user publishes on WordPress → user gives live URL → /generate-schema [URL] → schema generated → user pastes into WordPress
```

**Wrong — never do this:**
- Do not generate schema blocks during the pipeline
- Do not include schema in `final-draft.md`
- Do not generate schema before the article has a live URL

**SEO Agent during pipeline run:**
- Write the article only — title, meta description, slug, internal links, keyword optimisation
- Note in `seo-report.md` which schemas will be required for this category after publishing
- Do NOT generate the actual JSON-LD blocks until the live URL is provided

**Master Agent check:**
- Do NOT fail an article for missing schema during pipeline review
- Schema absence in `final-draft.md` is correct — flag it only if schema was incorrectly included

**After publish — schema generation rules (triggered by /generate-schema [URL]):**
- Fetch the full article from the live URL
- Detect category from URL slug and article content
- Extract all required data directly from the live page
- Generate all required JSON-LD blocks as clean JSON — no HTML `<script>` wrappers
- Output to `.claude/pipeline/schema-output.md`
- For `SportsEvent`: always populate `startDate`, `location`, `homeTeam`, `awayTeam` from live page
- For `NewsArticle`: always populate `datePublished`, `dateModified`, `author`, `publisher` from live page
- For `FAQPage`: generate 3–5 genuinely useful FAQ pairs from live article content — never generic filler
- For `BreadcrumbList`: reflect the exact URL structure from the live page
- For `Person` / `Athlete`: include `name`, `url` (to their profile on site if it exists), `sport`
- Never omit a required schema for the detected category

---

## Manual Schema Generation — Post-Publish Trigger

After an article is published, you can generate or update its schema by sharing the live URL.

### How to trigger
```
/generate-schema https://sportspherearena.com/your-article-url
```

### What happens
1. SEO Agent fetches the full article from the URL
2. Detects the article category from the content and URL structure
3. Identifies all required schemas for that category from the schema mapping above
4. Reads the article content and extracts all relevant data (headline, author, date, players, teams, match details, FAQs etc.)
5. Generates complete JSON-LD blocks for every required schema
6. Outputs ready-to-paste schema to `.claude/pipeline/schema-output.md`

### SEO Agent instructions for URL-based schema generation
- Fetch the full article content from the provided URL using web fetch
- Detect category by reading URL slug and article content — match against the 16 categories
- Extract ALL required data directly from the live page:
  - `headline`, `description` → from meta title/description tags
  - `datePublished`, `dateModified` → from page metadata
  - `author` name and profile URL → from author byline link on the page
  - `publisher` name and logo URL → from site header/meta tags
  - `BreadcrumbList` → built directly from the live URL structure
  - Player/manager names → from article body → `Person` + `Athlete` schema
  - Club/team names → from article body → `SportsOrganization` schema
  - Match details (teams, date, venue) → from article body → `SportsEvent` schema
  - FAQ pairs → extract from any FAQ section on the page; if none exists, generate 3–5 from article content
- Everything is extracted from the live page — no manual completion needed
- Output each schema as a clean JSON block — no HTML tags, no `<script>` wrappers
- Article content itself must be written in plain text / markdown — never HTML format
- Add a summary at the top of `schema-output.md` listing which schemas were generated and why

### Output format in schema-output.md
```
## Schema generated for: [article URL]
## Category detected: [category name]
## Schemas included: [list]

---

### NewsArticle
```json
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "...",
  "description": "...",
  "datePublished": "...",
  "dateModified": "...",
  "author": {
    "@type": "Person",
    "name": "...",
    "url": "https://sportspherearena.com/author/..."
  },
  "publisher": {
    "@type": "Organization",
    "name": "Sportspherearena",
    "logo": {
      "@type": "ImageObject",
      "url": "https://sportspherearena.com/logo.png"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://sportspherearena.com/..."
  }
}
```

### SportsEvent
```json
{
  "@context": "https://schema.org",
  "@type": "SportsEvent",
  "name": "...",
  "startDate": "...",
  "location": {
    "@type": "Place",
    "name": "..."
  },
  "homeTeam": {
    "@type": "SportsTeam",
    "name": "..."
  },
  "awayTeam": {
    "@type": "SportsTeam",
    "name": "..."
  }
}
```

### BreadcrumbList
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://sportspherearena.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[Sport — e.g. Football]",
      "item": "https://sportspherearena.com/football/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "[Category — e.g. Match Report]",
      "item": "https://sportspherearena.com/football/match-report/"
    },
    {
      "@type": "ListItem",
      "position": 4,
      "name": "[Article headline]",
      "item": "https://sportspherearena.com/football/match-report/article-slug/"
    }
  ]
}
```

### FAQPage
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "...",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "..."
      }
    }
  ]
}
```

### Person / Athlete
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "...",
  "url": "https://sportspherearena.com/player/...",
  "sport": "..."
}
```

### SportsOrganization
```json
{
  "@context": "https://schema.org",
  "@type": "SportsOrganization",
  "name": "...",
  "sport": "...",
  "url": "..."
}
```

### Report (Transfers only)
```json
{
  "@context": "https://schema.org",
  "@type": "Report",
  "name": "...",
  "about": "...",
  "datePublished": "...",
  "author": {
    "@type": "Person",
    "name": "..."
  }
}
```

... all schemas required for the detected category are generated
```

### Why these fields matter for ranking
- `dateModified` → tells Google the content is fresh and actively maintained
- `publisher logo URL` → required for Google News eligibility and rich results
- `author profile URL` → builds E-E-A-T (Experience, Expertise, Authoritativeness, Trust) signals
- `BreadcrumbList` → enables breadcrumb rich results in SERP, improves click-through rate

---

# ⚡ FAST MODE PIPELINE — `--mode fast`

> **Use when:** You need publish-ready content quickly with 55–60% fewer tokens than the full pipeline.
> **Trigger:** `/content-pipeline "topic" --mode fast`
> **Optional:** Add `--keyword "exact phrase"` to skip keyword research inside SEO Agent.

---

## Tweet + Top Site Article Trigger Rule (FAST MODE — ALL 3 SPORTS)

Same rule as Full Pipeline — applies identically in Fast Mode. Summary:

- **Tier 1 journalist tweets** (Romano, Ornstein, Joyce, Plettenberg, Di Marzio for football; ESPNcricinfo, Cricbuzz for cricket; ATP/WTA for tennis) → trigger Fast Mode article **immediately**
- **Top site publishes article** (ESPN, BBC Sport, Sky Sports, The Athletic etc.) → trigger Fast Mode article
- **Both tweet + top site article** → highest priority, trigger immediately
- **5+ posts per hour on DIFFERENT topics** → each topic = its own Fast Mode article
- **5+ posts per hour on SAME topic** → one article only, no duplicates
- **Breaking/time-sensitive categories** (Transfer, Breaking News, Match Report, Match Preview, Player News) → use tweets + top sites
- **Planned categories** (Feature & Analysis, Statistical Analysis) → top site articles only, no tweet needed

| Category | Tweets Needed? | Top Sites Needed? |
|---|---|---|
| Transfer News ⚽ | ✅ Yes | ✅ Yes |
| Breaking News ⚽🏏🎾 | ✅ Yes | ✅ Yes |
| Match Report ⚽🏏🎾 | ✅ Yes | ✅ Yes |
| Match Preview ⚽🏏🎾 | ✅ Yes | ✅ Yes |
| Player/Manager News ⚽🏏🎾 | ✅ Yes | ✅ Yes |
| Feature & Analysis ⚽🏏🎾 | ❌ No | ✅ Yes |
| Statistical Analysis ⚽🏏🎾 | ❌ No | ✅ Yes |

---

## Fast Mode Overview

```
User request
    ↓
Orchestrator (topic → category → tone — same mandatory law as full pipeline)
    ↓
[Phase 0 — Keyword Discovery — runs BEFORE everything else]
  Keyword Discovery Agent → keyword locked (primary + secondary + long-tail)
  PAUSE — show keyword to user, wait for confirm or override
  (skip if --keyword supplied)
    ↓
[Phase 1]
  Research Agent         → .claude/pipeline/research.md
    ↓
[Phase 2]
  SEO Agent (Before)     → .claude/pipeline/seo-brief.md
  (keyword + slug + meta only — NO article rewrite)
    ↓
[Phase 3 — single combined call]
  Combined Agent         → .claude/pipeline/final-draft.md
  (Writer + Editor + Master in one call)
    ↓
  HUMAN APPROVAL — review final-draft.md, then say "approved" or give feedback
    ↓
  Publish / revise
```

**4 agent calls. 4 output files. Same quality gates enforced internally.**

---

## Fast Mode — Agent Call Comparison

| Agent | Full Pipeline | Fast Mode |
|---|---|---|
| Keyword Discovery Agent | ✅ runs | ✅ runs (same — Phase 0) |
| Research Agent | ✅ runs | ✅ runs |
| Analytics Agent | ✅ runs | ❌ removed — use `--keyword` instead |
| SEO Agent (Before) | ❌ did not exist | ✅ lightweight keyword brief only |
| Writer Agent | ✅ separate call | ✅ merged into Combined Agent |
| Fact-Check Agent | ✅ separate call | ✅ merged into Combined Agent |
| Editor Agent | ✅ separate call | ✅ merged into Combined Agent |
| SEO Agent (After/rewrite) | ✅ full rewrite | ❌ removed — Writer bakes keyword in from start |
| Master Agent | ✅ separate call | ✅ merged into Combined Agent |
| **Total calls** | **7** | **4** |
| **Token saving** | — | **~50–55%** |

---

## Fast Mode — Output Files

```
.claude/pipeline/
├── keyword-brief.md  ← Keyword Discovery Agent output (primary + secondary + long-tail)
├── research.md       ← Research Agent output (same as full pipeline)
├── seo-brief.md      ← SEO Agent (Before) — keyword brief only (NEW, replaces seo-report.md)
└── final-draft.md    ← Combined Agent output — publish-ready article
```

No `analytics.md`, no `draft.md`, no `edited-draft.md`, no `master-review.md` as separate files.
The Combined Agent produces `final-draft.md` with quality scores appended at the bottom.

---

## Fast Mode Gate Rules

| Gate | What | Who Checks |
|---|---|---|
| Gate KD — Keyword | keyword-brief.md complete, primary keyword confirmed by user | Orchestrator before Phase 1 — skip if `--keyword` supplied |
| Gate 0 — Tone | Correct tone for category (ESPN Standard / ESPN + Athletic Blend / The Athletic) | Combined Agent self-checks before finalising |
| Gate 1 — Research | research.md complete, ≥3 sources, **ALL sources on the approved sources list — any ❌ UNAPPROVED source = FAIL** | Orchestrator before passing to SEO Agent (Before) |
| Gate 2 — SEO Brief | seo-brief.md complete, keyword + slug + meta present | Orchestrator before passing to Combined Agent |
| Gate 3 — Final draft | final-draft.md complete, quality score ≥ 70/100 | Combined Agent self-scores |

If Gate KD fails → Keyword Discovery Agent reruns.
If Gate 0 or Gate 3 fails → Combined Agent rewrites internally. Does NOT pass to a separate agent.
If Gate 1 fails → Research Agent reruns.
If Gate 2 fails → SEO Agent (Before) reruns.

---

## Phase 0 — Keyword Discovery Agent (Fast Mode)

**Runs before Research Agent. Skip only if `--keyword` supplied.**

Same instructions as the full pipeline Keyword Discovery Agent — run the full competitor source search across all approved sites for the sport (see Keyword Discovery Agent section above for the complete source list and steps), extract their keywords from titles and slugs, recommend primary + secondary + long-tail keywords, identify the competitor gap.

**Fast Mode difference:** Output is presented inline (not written to a file) and the pipeline auto-proceeds if the user does not override within the same message. User can still override with `"keyword: [phrase]"` before approving the final draft.

**Pause message (Fast Mode):**

```
🔍 Keyword Discovery complete.

Primary keyword: [keyword]
Slug: /[slug]
Secondary: [kw1], [kw2], [kw3]
Long-tail: [kw1], [kw2], [kw3]
Competitor gap: [1 line]

Say "ok" to continue or "keyword: [phrase]" to override. Auto-proceeding in Fast Mode...
```

Gate KD passes once keyword is confirmed or auto-proceeded. Then Phase 1 begins.

---

## Phase 1 — Research Agent (Fast Mode)

**Same as full pipeline.** No changes. Research Agent runs exactly as defined in the full pipeline instructions above.

⚠️ **SOURCE LAW REMINDER — MANDATORY:**
Only fetch from the approved sources list. Search order: Primary → Data Sources → Tier 1 → Tier 2 → Tier 3.
Any source not in the approved list → do not use. Any unverifiable claim → mark `[UNVERIFIABLE]` and drop it.

**Approved sources by sport:**

⚽ **Football**
- Primary: premierleague.com · laliga.com · bundesliga.com · ligue1.com · legaseriea.it · uefa.com · fifa.com · mlssoccer.com · eredivisie.nl · ligaportugal.pt · spfl.co.uk · slp.com.sa + all official club sites
- Data: Sofascore · FotMob · FBref · WhoScored · The Analyst · Opta · StatsBomb · Transfermarkt · Flashscore · Understat · Capology · FootyStats · 11v11 · Soccerway · Squawka · American Soccer Analysis
- T1: Fabrizio Romano · David Ornstein · Paul Joyce · Florian Plettenberg · Gianluca Di Marzio
- T2: ESPN · The Athletic · Sky Sports · BBC Sport · The Times · The Guardian · Telegraph Sport · James Pearce · Graeme Bailey · Simon Stone
- T3: TEAMtalk · Football Insider · Goal.com · 90min · Football365 · GiveMeSport · TalkSport · Mirror Sport · Daily Mail Sport · The Sun Sport · Evening Standard Sport · Leicester Mercury / regional club outlets · Caught Offside · Sportskeeda · calciomercato.com · Marca · AS · L'Equipe · Kicker

🏏 **Cricket**
- Primary: icc-cricket.com · bcci.tv · ecb.co.uk · cricket.com.au · pcb.com.pk · windiescricket.com · srilankacricket.lk · tigercricket.com.bd · nzc.nz · acbafghanistan.com · iplt20.com · thehundred.co.uk · bigbash.com.au · cplt20.com · psl-t20.com · sa20.co.za · ilt20.ae
- Data: Sofascore · Flashscore · ESPNcricinfo Statsguru · Howstat · CricketArchive · The Analyst · IPL official stats · CricViz · Cricmetric · Cricsheet · StatsCricket · Cricket.com
- T2: ESPNcricinfo · Cricbuzz · BBC Sport · The Guardian · The Times · The Athletic
- T3: NDTV Sports · Hindustan Times Sport · Times of India Sport · Indian Express Sport · Sportskeeda (cricket)

🎾 **Tennis**
- Primary: atptour.com · wtatennis.com · itftennis.com · ausopen.com · rolandgarros.com · wimbledon.com · usopen.org · nittoatpfinals.com · daviscup.com · billiejeankingcup.com · lavercup.com
- Data: Sofascore · Flashscore · Tennis Abstract · ATP official stats · WTA official stats · The Analyst · Ultimate Tennis Statistics · Open Era · Match Charting Project · Tennis Insight · TennisExplorer · Jeff Sackmann GitHub
- T2: ESPN · BBC Sport · The Guardian · The Times · The Athletic
- T3: Tennis365 · Essentially Sports (tennis) · Sportskeeda (tennis)

Output: `research.md`

**Gate 1 check before proceeding:**
- [ ] research.md exists and is marked COMPLETE
- [ ] Trends Status block present at top of research.md
- [ ] Minimum 3 verified sources present — all from the approved sources list
- [ ] Every claim labelled with source tier: `[Primary]`, `[T1]`, `[T2]`, `[T3]`, `[Data]`
- [ ] No `[UNVERIFIABLE]` claims passed through to research.md
- [ ] Layer 1 data (form, h2h, stats) present for preview/report articles
- [ ] Layer 2 team news present or clearly marked as unconfirmed

If Gate 1 fails → Research Agent reruns. Do not proceed to Phase 2.

---

## Phase 2 — SEO Agent (Before) — Lightweight Brief Only

**This is a NEW lightweight version of the SEO Agent. It runs BEFORE writing, not after.**
**Its only job: give the Writer a complete keyword brief. It does NOT touch the article.**

### Input
- `research.md`
- Topic from user
- `--keyword "phrase"` if provided (skips keyword research, jumps straight to output)

### Instructions

**If `--keyword` was provided by user:**
Skip keyword research entirely. Use the provided keyword as primary keyword. Go straight to Output.

**If no `--keyword` provided:**
Run a targeted keyword research pass:
1. Web search the topic to find the dominant search phrase (what people actually type)
2. Extract PAA questions from SERP — these become FAQ questions for the Combined Agent
3. Extract Related Searches — these become secondary keywords
4. Pick the single best primary keyword based on: search intent match + specificity + how the top 3 results phrase it
5. Pick 3–5 secondary/LSI keywords from PAA + Related Searches

**Do NOT:**
- Fetch sportspherearena.com for Also Read links (Combined Agent handles this)
- Analyse competitor word counts
- Score keyword density
- Write any part of the article
- Produce a full seo-report.md

### Output — `seo-brief.md`

```markdown
## SEO Brief — [Topic]

**Primary Keyword:** [exact phrase]
**Secondary Keywords:** [kw1], [kw2], [kw3], [kw4], [kw5]
**LSI Keywords:** [lsi1], [lsi2], [lsi3]

**URL Slug:** [5–6 word slug, primary keyword first, hyphens, no stop words]

**Meta Title:** [≤60 chars, fact-first, includes primary keyword — no clickbait, no banned words]
**Meta Description:** [130–160 chars, opening line style — what happened + who + why it matters, reads like a human wrote it]

**CTR Title (Best Pick):**
[Single best title — generated from user's provided article title]
Reason: [one-line reason]

**CTR Title Options (4–5 different titles — Best Pick NEVER repeated here):**
1. [Different title]
2. [Different title]
3. [Different title]
4. [Different title]
5. [Different title] (optional)

**Example:**
Best Pick: *Mavericks Hire Dusty May as Head Coach — Sources Confirm*
Options:
1. Dusty May to Dallas: Mavericks Land Michigan's Coach
2. Dusty May Named Mavericks Head Coach — Sources
3. From Michigan to Dallas: Mavericks Turn to Dusty May
4. Mavericks Make Their Move — Dusty May Named Head Coach
5. Why Dallas Turned to Dusty May to Lead the Rebuild

Note: All titles generated from the user's provided article title — never invented from scratch. Best Pick is NEVER repeated inside the options list.

**PAA Questions (for FAQ section):**
- [exact Google phrasing 1]
- [exact Google phrasing 2]
- [exact Google phrasing 3]
- [exact Google phrasing 4]

**Search Intent:** [informational / navigational / transactional]
**Target Word Count:** [pulled from word count targets table for this category]
```

**Gate 2 check before proceeding:**
- [ ] seo-brief.md exists
- [ ] Primary keyword present
- [ ] Slug present (5–6 words, no stop words)
- [ ] Meta title ≤60 chars
- [ ] Meta description 130–160 chars
- [ ] 4–5 CTR title options present
- [ ] Minimum 3 PAA questions present

If Gate 2 fails → SEO Agent (Before) reruns. Do not proceed to Phase 3.

---

## Phase 3 — Combined Agent (Writer + Editor + Master)

**One call. Three roles executed in sequence internally.**
**Input:** `research.md` + `seo-brief.md`
**Output:** `final-draft.md` (publish-ready article + quality scores appended)

### Step 1 — WRITER role

**⚡ COMPETITOR GAP — READ FIRST BEFORE WRITING**

Before writing, check `keyword-brief.md` for the **Competitor Gap** line.

That line tells you what ESPN, BBC, Guardian, SI.com, and Goal.com missed on this topic. Own that gap in your article — go visibly deeper on it than the big sites did.

- Competitors skipped tactical breakdown → lead with tactics
- Competitors missed player ratings → build that section with depth
- Competitors skipped injury impact → make it your strongest section

If `keyword-brief.md` does not exist (keyword supplied via `--keyword`) → skip and proceed to writing.

---

Write the full article using `research.md` and `seo-brief.md`.

**Keyword rules (baked in from start — no rewrite needed after):**
- Primary keyword in: title (use top CTR title option from seo-brief.md), first 100 words, at least one H2, meta description
- Secondary/LSI keywords distributed naturally throughout
- Never force keywords — if placement feels unnatural, use a variation

**All standard Writer Agent rules apply:**
- Correct tone for category — assigned automatically:
  - ESPN Standard → News, Transfers, Normal Match Previews
  - ESPN + Athletic Blend → All Match Reports + Big Match Previews (Knockout / Final / Do or Die / High Stakes)
  - The Athletic → Feature & Analysis, Match & Statistical Analysis
  - Big match detection: if Knockout / Final / Semi-Final / QF / Do or Die / High Stakes → use ESPN + Athletic Blend for previews
- Correct author assigned from roster
- All required sections for category (13 for Football Match Report, 13 for Football Match Preview, 14 for Cricket Preview, 13 for Tennis Preview) — missing any section is a gate failure
- 4–6 Also Read blocks at natural section breaks (use placeholders if no live URLs known)
- Exactly 1 hero image slot with .webp filename and descriptive alt text — no in-body images
- 3–5 AI-quotable callout blocks (`> **...**`)
- FAQ section (for categories that require it) using PAA questions from seo-brief.md exactly as Google phrases them
- Follow-Up Articles block as final element
- Author byline + expertise line at bottom
- Keyword block appended at end (primary + secondary + slug + meta title + meta description)

**Do NOT produce draft.md. Write directly to final-draft.md.**

---

### Step 2 — FACT-CHECK role (runs immediately after writing, before editing)

Read `research.md` and check every factual claim in what was just written against a labelled source (`[Primary]`, `[T1]`, `[T2]`, `[T3]`, `[Data]`).

**Check every:**
- Player names, venues, dates, kick-off times
- Stats — scorelines, xG, possession, goals, assists
- Injuries and suspensions
- Quotes — must appear in research.md with a source label
- H2H records, odds, transfer fees

**Output inline — append to bottom of draft before editing begins:**

```markdown
## ⚡ Fast Mode Fact-Check

### Claims Flagged ❌
| Claim | Issue |
|---|---|
| [claim] | [No source in research.md / contradicts research.md] |

### Decision
PASS — all claims verified. Proceeding to Editor role.
OR
FAIL — [N] claims flagged. Fixing now before editing.
```

**If FAIL:** Fix every flagged claim in the draft internally using only what is in `research.md`. If a claim cannot be fixed (no correct data in research.md), mark it `[RESEARCH GAP]` and remove the incorrect version. Do not proceed to Step 3 until all claims are resolved.

---

### Step 3 — EDITOR role (self-check, runs immediately after Fact-Check)

Read what was just written. Apply all Editor Agent checks internally. Fix anything that fails — do not pass to a separate agent.

**Checklist:**
- [ ] Opening line is the most important fact — not scene-setting, not date/venue
- [ ] No power word (absolute, brutal, devastating, complete, stunning) used more than once
- [ ] Full banned word list clear — scan every word: `crucial · vital · testament to · bolster · utilize · furthermore · in addition · it remains to be seen · delve · showcase · navigate · only time will tell · both sides have valid points · the message is clear · in a stunning turn of events · exciting affair · hard work and dedication · going forward · at the end of the day · it is important to note · significant implications · in conclusion · a solid performance · they will be looking to · both teams played well · a great performance`
- [ ] Draft takes a clear position — not diplomatic, not both-sided
- [ ] Last line is quiet and specific — not a declaration or hype statement
- [ ] At least one human observation — not a stat, just a moment of personality
- [ ] Every claim has a name, number, minute, or fact attached
- [ ] Author byline correct for category (matches roster)
- [ ] **News/Transfer categories only:** Minimum 2 sources cited visibly inline using any source from the approved News/Journalism/Tier 1/2/3 lists (`According to [Source]...` or `As confirmed by [Source]...`) — other categories (Match Preview, Match Report, Feature/Analysis, etc.) must NOT use this phrasing; state facts plainly, no Data Source names or internal tier tags in the copy
- [ ] **ALL cited sources are on the approved sources list** — any unapproved source cited in the article = checklist ❌ → pipeline cannot be approved; Writer Agent must replace citation with an approved source before Gate 5 can pass
- [ ] Word count meets or exceeds minimum for category (minimums, not ranges)
- [ ] No unresolved `[RESEARCH GAP]` or `[STAT UNAVAILABLE]` markers
- [ ] Minimum 3 AI-quotable callout blocks present
- [ ] Exactly 1 hero image slot present — no in-body images
- [ ] 4–6 Also Read blocks placed at natural section breaks
- [ ] Follow-Up Articles block present as final element
- [ ] Keyword block present at end

**Gate 0 check (Tone — mandatory):**
Apply the correct Gate 0 checklist based on article category:
- **ESPN Standard** → News, Transfers, Match Preview (Normal)
- **ESPN + Athletic Blend** → Match Preview Big Match, Match Report Normal, Match Report Big Match
- **The Athletic** → Feature & Analysis, Match & Statistical Analysis
(See full pipeline Gate 0 checklists above for the full checklist per tone.)
Every checklist now includes: Personality check, Conviction check, Specificity check — all mandatory.
If ANY Gate 0 item fails → rewrite the failing section internally. Do not proceed to Step 4 until Gate 0 passes.

---

### Step 4 — MASTER role (quality score + approval decision)

Score the article across 5 dimensions. Append scores to bottom of `final-draft.md`.

**Scoring dimensions:**

| Dimension | Max Score | What is checked |
|---|---|---|
| Tone & Voice | 25 | Banned words clear, position taken, opening line, last line, one human moment, personality check, conviction check, specificity check |
| Research & Accuracy | 20 | Claims sourced, no unverified stats, team news correctly labelled, **ALL cited sources are on the approved sources list — any unapproved source = score 0 for this dimension and immediate Gate 5 FAIL** |
| Structure & Completeness | 20 | All required sections present, word count in range, FAQ if required |
| SEO & Keyword | 20 | Primary keyword placed correctly, meta title/desc within limits, slug correct |
| Internal Linking & Image | 15 | 4–6 Also Read blocks (sportspherearena.com only — any external or invented URL = score 0 and immediate Gate 5 fail), 1 hero image slot only (.webp + alt text, no in-body images), Follow-Up Articles present |
| **Total** | **100** | |

**Gate 3 check:**
- Score ≥ 70 → **GO** — article is ready for human approval
- Score 50–69 → **NEEDS REVISION** — rewrite the lowest-scoring section internally, rescore
- Score < 50 → **RERUN** — flag to orchestrator: restart Phase 3

**Append to bottom of `final-draft.md`:**

```markdown
---

## ⚡ Fast Mode Quality Report

**Category:** [detected category]
**Tone:** [ESPN Standard / ESPN + Athletic Blend / The Athletic]
**Match Type:** [Normal / Big Match — if applicable]
**Author:** [assigned author name]
**Word Count:** [actual count] / [target range]
**Primary Keyword:** [phrase]
**CTR Title (Best Pick):** [title used]
**Google Trends Status at Publish:** [Rising / Stable / Falling]
**Seasonal Calendar Flag:** [⏰ TIME-SENSITIVE — inside peak window / Normal / N/A]

### Quality Scores
| Dimension | Score |
|---|---|
| Tone & Voice (ESPN Standard / ESPN+Athletic / The Athletic) | [X]/25 |
| Research & Accuracy | [X]/20 |
| Structure & Completeness | [X]/20 |
| SEO & Keyword | [X]/20 |
| Internal Linking & Image | [X]/15 |
| **Total** | **[X]/100** |

### Gate 0 — Tone Check
[PASS / FAIL — list any failures]

### Decision
[GO — ready for human approval]
OR
[NEEDS REVISION — [specific issue that was fixed internally]]

### Recommended Next Articles
| # | Title | Category | Why Now |
|---|---|---|---|
| 1 | [title] | [category] | [reason] |
| 2 | [title] | [category] | [reason] |
| 3 | [title] | [category] | [reason] |
```

---

## Fast Mode — Approval Flow

After Combined Agent outputs `final-draft.md`:

The orchestrator presents to the user:

```
⚡ Fast Mode complete.

📄 final-draft.md is ready for review.
📊 Quality score: [X]/100
✅ Gate 0: PASS
👤 Author: [name]
🔑 Primary keyword: [phrase]
🔗 Slug: [slug]

Say "approved" to publish, or "revise: [feedback]" to fix a specific issue.
```

**User responses:**
- `"approved"` → publish (or hand off to WordPress skill)
- `"revise: [feedback]"` → Combined Agent reruns Phase 3 only with feedback
- `"redo research"` → restart from Phase 1
- `"fix keyword"` → SEO Agent (Before) reruns Phase 2 only

---

## Fast Mode — Command Reference

```bash
# Basic fast mode
/content-pipeline "topic" --mode fast

# Fast mode with keyword (skips keyword research in SEO Agent Before)
/content-pipeline "topic" --mode fast --keyword "exact keyword phrase"

# Fast mode with word count override
/content-pipeline "topic" --mode fast --keyword "phrase" --words 800

# Re-run combined agent only (after research + seo-brief already exist)
/run-agent combined "rewrite with more conviction in the prediction section"

# Re-run SEO brief only
/run-agent seo-before "use keyword: india vs australia t20 preview 2026"
```

---

## Fast Mode — When to Use vs Full Pipeline

| Use Fast Mode (`--mode fast`) | Use Full Pipeline |
|---|---|
| Match Previews | Long-form Features (1500+ words) |
| Match Reports | Statistical Analysis articles |
| News articles | Articles where Analytics GSC data is available |
| Transfer news | High-stakes evergreen content |
| High-volume publishing days | First article on a new topic (hub page) |
| When you supply the keyword | When keyword research needs to be thorough |

---

## Fast Mode — What Is NOT Skipped

Even in fast mode, these rules are never relaxed:

- ✅ Mandatory 5 pipeline start steps (topic → keyword discovery → category → seasonal calendar check → tone → everything else)
- ✅ Gate 0 ESPN tone check
- ✅ All required sections for category (13/14 sections for previews)
- ✅ Banned word list
- ✅ Author assignment from roster
- ✅ PAA-sourced FAQ questions (exact Google phrasing)
- ✅ 1 hero image slot only — .webp + alt text, no in-body images
- ✅ AI-quotable callout blocks
- ✅ Also Read blocks (sportspherearena.com only)
- ✅ Follow-Up Articles block
- ✅ Keyword block at end of final-draft.md
- ✅ Source verification policy (all claims must trace to listed sources)
- ✅ Schema noted for post-publish (NOT generated during pipeline)
---