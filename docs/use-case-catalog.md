# Use-case catalog

A running list of every real use case of a decision model coupled with an LLM (or used in a process an LLM feeds) that research turns up. Every daily run adds what its full research finds. Posts draw from here; the post queue is built from here (Peter, 2026-10-31 14:46Z, "Change all five").

**Labels:** **published case** (a named company's deployment, self-reported by the company or vendor), **vendor claim** (a vendor's own demo or docs, no named customer), **community demo** (a builder's post or repo, self-reported), **independent result** (third-party or peer-reviewed). **Unverified** means we saw it only second-hand. Keep thin items in with their label; drop only what is fabricated or contradicted.

Columns: what the LLM does, what the decision model does, the numbers as published, source, label, date checked.

## Published deployments at scale

| Company (industry) | LLM does | Decision model does | Numbers as published | Source | Label | Checked |
| --- | --- | --- | --- | --- | --- | --- |
| Jack & Jill (hiring) | Before: a low-cost LLM (Gemini 3.1 Flash Lite) gave all 6,000 candidates per role a first score; a higher-power model still reviews the top 2,000 | Jev replaced the LLM for the first score of every candidate | 88% lower cost; median 20.3s to 10.3s; on 150 live roles Jev kept 94.6% of the candidates hiring managers later asked to meet vs 93.9% for Gemini (not significant); fully live within 10 days of the first test; $265K now, $500K projected; 15+ workflows | typesafe.ai/blog/jack-jill-jev-case-study | published case | 2026-10-31 |
| Datadog (software ops, AI agents) | The AI agent writes shell commands | Scores the risk of each command before it runs | 40x faster p95 than frontier models, comparable accuracy | OpenAI Decisions API GA, via unite.ai | published case | 2026-10-31 |
| Box (documents, insurance certificates) | Box Extract pulls the data | Routes certificates of insurance; lower confidence goes to reviewers | About 5x faster routing at the same accuracy | OpenAI Decisions API GA, via unite.ai | published case | 2026-10-31 |
| Sierra (customer service) | The agent converses | Chooses the next action | Under 280ms p95, about 3x faster, 90% lower cost per call, no drop in outcomes | OpenAI Decisions API GA, via unite.ai | published case | 2026-10-31 |
| Ramp (finance) | n/a in source | Attributes AI costs to the work behind them | 4x faster, 30% cheaper, no loss of accuracy | OpenAI Decisions API GA, via unite.ai | published case | 2026-10-31 |
| Speak (education, real time) | The tutor converses | Decides the next action | 1.4s to 0.13s | TechCrunch; unite.ai | published case | 2026-10-31 |
| Invoices (accounts payable) | An LLM-based reader pulls invoice details | Judges each detail; wrong ones stopped | Alone 1 in 5 details wrong; coupled, every call right (small published test: show mechanism, not a rate) | TypeSafe OCR cookbook | vendor claim | 2026-10-31 |

## Ad copy and creative (full research 2026-10-31)

Full report: /mnt/project-files/decision-layer/reports/Decision models for ad creative.md. Notes: /mnt/project-files/decision-layer/research_notes/Decision models for ad creative/. No company has published an ad case study with outcome numbers; no build validates against real CTR, CPA or ROAS.

| Build (who) | LLM does | Decision model does | Numbers as published | Label |
| --- | --- | --- | --- | --- |
| Competitor ad teardown (@TheMattBerman, StealAds), Sep 17 | none named | Jev labels hook, format, offer, CTA, awareness stage, landing-page mismatch | 724 live ads, 37 brands, about 40s, about $0.09; 6,817 likes, 1.1M views | community demo (builder sells the tool) |
| Synthetic focus group (@TheMattBerman) | none named | 30 personas judge stop or scroll | 723 ads, 21,690 decisions, $0.22 | community demo |
| Higgsfield, Sep 19 | DeepSeek and Higgsfield generate the ads | Jev filters and picks the assets | no numbers | vendor claim |
| Ad Lab (artemnovitckii/ad-pattern-lab) | optional chat model writes briefs | Jev classifies format, hook, angle, offer, proof, objection, CTA from images; reviews briefs for brand fit and claim support | one verified call: 911 ms | community demo |
| openai-decisions-marketing (same author) | writes briefs | gpt-6-luna on /v1/decisions, same labels | mocked tests only | community demo |
| jev-adrank (leepokai) | none | Compliance review at ingest plus ad ranking | 23 creatives in 1.3s: 5 of 5 planted violations caught, 0 false positives; simulated auction +29% revenue (author: not a production benchmark) | community demo |
| Grüns competitor scan (@raph_guilhem, Pletor), Sep 23 | Opus 5.5 finds competitors, pulls ads, writes the code; Pletor makes new versions | Jev scores 120 ads on 7 questions incl. health-claim risk; code shortlists 10 | 120 ads, 12 competitors | vendor claim (he works at Pletor) |
| Resilia ad library (Maxfusion founders) | Maxfusion describes video shots | Jev labels funnel stage and style; scores shots | 1,891 ads in 19s for $0.12; 450+ video ads under 3 min | community demo (vendor) |
| TikTok ads (@frevana_ai), Sep 24 | n/a | Sorts into winners, watches, dogs | 294 ads, 68 brands, 20s | community demo (vendor) |
| Jev for Marketers (brent-phillips) | Claude or another LLM writes | Messaging fit, pillar, unsupported-claim check; persona and funnel tags; auto/review/human bands at 0.85 and 0.60 | test set of 50 made-up leads only | community demo |
| n8n template #21820 | GPT-4o mini drafts or rewrites a social post | Jev scores quality, overclaiming, weak hooks; loop until it passes, failures to a person | none | community demo |
| Shhots AI reference design | Claude writes briefs; Shhots generates | Jev tags past ads (joined to CPA/ROAS in code), then checks each creative against its brief | no end-to-end run published | vendor claim |
| TypeSafe docs, "Advertising" use cases | n/a | Creative and copy evaluation, brand safety, prohibited claims, ad-to-landing-page fit | none | vendor claim |
| Fastino GLiDE docs | n/a | Advertising policy and regulated-claims checks | none | vendor claim |

**Independent evidence on predicting ad performance:**

- LLM-only judging is weak. In LOLA (Upworthy A/B tests), pure LLMs were barely above random; arXiv 2609.25010 found Kendall τ = 0.361.
- Training on outcomes helps. Meta's AdLlama gave +6.7% CTR, but this is company research.
- Kantar LINK AI matches its surveys about 7 in 10 times. That is a vendor claim.
- Nielsen attributes about 47% of sales lift to creative.

**Defensible use:** high-volume labelling and compliance flags, joined to the advertiser's own results or used as the prior for A/B tests, not as a replacement for testing.

## YouTube creators (research 2026-10-31)

Full report: /mnt/project-files/decision-layer/reports/YouTube creators decision model use cases.md (about 75 creators, 7 languages, ranked by business use cases). No transcripts were available; every item rests on the creator's title, description and chapters or a secondary write-up, as the creator described it. Strongest coupling evidence: Builder.io's public benchmark (BuilderIO/jev-computer-use-tests): decision model first, then gpt-6-luna, matched Luna alone at 96.5% success at about 30% lower cost per success; the decision model alone managed 34.6-37.3%.

# 25 strongest business use cases of decision models on YouTube (Sep 15 – Oct 31, 2026)

No transcripts were available. Every row rests on the creator's own title, description and chapters, or on a transcript-based secondary write-up (Riley Brown, Builder.io). Numbers are as the creator described them. Video URLs are https://www.youtube.com/watch?v=ID. The decision model is Jev unless a row names another.

| Use case (creator, video ID, date) | Industry / function | LLM does | Decision model does | Numbers as described | Label |
|---|---|---|---|---|---|
| Speed-to-lead remodel leads (Derek Cheung, nhqpqGH7IH4, 2026-10-08) | Home services / sales | Image, video and TTS "reveal" for hot leads; Claude Opus 5.5 built the workflow | Judges each lead: hot, unsure (to owner in Slack) or tire-kicker | ~$0.27 per hot lead; $27 vs $180/mo video; 3 real leads | Own run |
| Inbox gate + reply drafts (Creator Magic, 3lBmrYFREZU, 2026-09-21) | Ops / email | Claude drafts replies | Needs a reply? Urgency, tone and category | 250 emails for ~1 cent vs Opus 5: 14 min, $1.39 | Own run |
| Real-estate agency urgent inbox (Julio Barroeta, ywaHzjEqCmY, 2026-09-24) | Real estate / customer ops | One Haiku agent per specialty acts | Type and urgency; second-level applicant screen | 200 msgs live, cost per decision on screen | Own run |
| "Bouncer in front of Claude" (Sharbel A., IBONLMfA3Cw, 2026-09-27) | Research / content ops | Claude reads the sources that pass | Screens 173 sources, passes 33 | 78% fewer expensive-model tokens | Own run |
| Shop chatbot model router (Kris AI2ROI, LzCwSlZUyJs, 2026-09-22) | E-commerce support | Tiered LLMs answer | Type, difficulty, harm risk; code picks the tier | $1,425/mo baseline at 5K q/day; cost factor 98 live | Own run |
| Google Ads search terms, 70% rule (Nir Dovrat, rhsZ_9F18Ck, 2026-10-08) | Paid search marketing | Opus takes items under 70% confidence | Classifies search terms | 472 terms: 1.41 s vs 104 s (74x) | Own run |
| Lead temperature vs Claude (Nuno Tavares, jO8uzewZGwo, 2026-09-25) | Sales | Claude as baseline | Hot / warm / cold | 89/100 same as Claude; $0.002 vs $0.27 | Own run |
| 100K-row ICP race (Avi, XE8IItiX8Ts, 2026-09-28) | B2B GTM | Codex builds; GPT 5.6 Sol is comparator | ICP fit per row | 100,000 rows in 4m06s; GPT >3x spend, few thousand rows in | Own run |
| Google Ads negatives (TrueClicks, nlb_1AGzIzc, 2026-09-21) | Paid search | Claude Code orchestrates, pushes negatives | Classifies search terms | 10,000 terms in 2 min for $0.29 | Own run (vendor) |
| Lead-gen signal scoring (Instantly, IoQgnCIjYEs, 2026-10-11) | Outbound sales | Not described | Scores businesses; signals, cleaning, suppression | 1,000 businesses in 6.8 s, ~4.5 cents | Own run (vendor) |
| ICP scoring + Claude writing (Automate with Marc, iMEd03HRvK0, 2026-09-23) | Sales | Claude drafts criteria (human approves), writes | Scores contacts 1–4 | 100 contacts for $0.002; ~90–95% match (by eye) | Own run |
| Ticket routing, Decisions API (AI Bri, YkmVagxvxEQ, 2026-10-16) | SaaS support | None | gpt-6-luna Decisions API: queue + "enough detail?" | 8/8 answered, 7 exact, 1 alt; 5 auto, 3 human; ~$0.0003 | Own run (fictional tickets) |
| Jev vs Decisions API, support inbox (Hyperautomation Labs, zb4TCFrfHoU, 2026-10-07) | Support | None ("two judges" trick) | Classifies labelled items | 505 labelled items; 1–2 pt gap = tie | Own run |
| Decisions API latency (Omar Kamal, hLYJtIFdd64, 2026-10-07) | Support | Responses API as comparator | Routes support tickets | Median 169 ms vs 1,194 ms (~7x; OpenAI says 10x), 20 tickets | Own run |
| Voice query to Dataverse (Andreas, bfwdq9QeKs4, 2026-10-11) | Enterprise data / CRM | GPT-6 Luna reasons, calls Dataverse | Microsoft-Decision-1 picks intent, suggests tools | None given | Own run |
| WhatsApp CRM irritation guard (Rafael Melgaço, CDxt2r-aau4, 2026-09-25) | Customer service | AI agent writes replies | Detects irritation, pauses agent, hands to human | Under 1 s; fraction of a cent | Own run |
| Support screenshot check (The AI Automators, V-fTrJqkG7k, 2026-10-15) | Software support | Not described | Does the screenshot back the reported bug? | 200 public bug reports + 1,000 synthetic cases | Own run |
| Clinic multi-channel inbox (Josema Fernández, CxUjwh9iHXE, 2026-09-24) | Healthcare clinic | LLM answers routine messages | Urgency of WhatsApp, email, Instagram msgs | Race vs GPT-6 Luna (figures not in description) | Own run |
| 50 finance workflows (The Fintech Builder, cDhFRtHKS7E, 2026-09-22) | Finance / risk / back office | Not described | Reconciliation, three-way match, AML, fraud triage, etc. | 50 workflows; replays, synthetic or mixed data | Own run (replayed) |
| Salesforce lead enrichment (Salesforce For Everyone, eNYg9aH7TMw, 2026-09-26) | CRM / sales ops | None | Lead quality, opp type, buying intent, with confidence | None given | Own run |
| Meta ad library tagging (Alex Moreau, Zpov--rKnmk, 2026-09-26) | Advertising | LLM writes ("Jev judges") | Labels ads by hook, format, offer | 724 ads in 40 s; 20,000 terms ~7 cents (computed) | Own run + calculated |
| Restaurant lead scoring in n8n (Saswati Gorai, _8sp2yMfTZY, 2026-10-09) | Agency sales | OpenRouter models in n8n | Scores leads | 138 leads live; LLM cost comparisons estimated | Own run |
| SEO jobs on a real client site (Oliver Hodgson, PNs0IZi2nqI, 2026-09-21) | SEO | Claude Code orchestrates with GSC, Ahrefs, DataForSEO | Freshness, links, teardown, page-one checks | 2,100+ pages; 20 searches | Own run |
| Own-inbox email triage (Greg Isenberg / Ryan Vogel, 4mTLpuQpB80, 2026-09-18) | Ops / email | None (traffic-cop idea: mid tier to LLM) | Category, priority, spam, reply likelihood | 1,700 emails; 4.2M in / 0.5M out tokens; $0.18 | Own run |
| Inbox monitor + scam flags (Riley Brown, o1CogAtWdBk, 2026-09-18) | Creator business ops | None in run (LLM could reply) | Category, importance, brand deal, scam | 500 emails; 55 flagged, not checked | Own run |

## Named builds and tests (research 2026-11-01, daily run)

Added by the Nov 1 run. Labels as given; every source was opened by the researcher.

# New use cases to append to the catalog (research run 2026-11-01)

Checked against /mnt/project-files/decision-layer/use-case-catalog.md and the known list (Jack & Jill, Harness, Brizz, GlassFlow, Box, Construct, Datadog Decisions API, Sierra, Ramp, Speak, Better Stack, Fabio Akita, Builder.io and the 25 YouTube rows). Everything below is new. Each source was opened on 2026-11-01 unless the row says otherwise. Quotes are the source's own words. X posts were read through X's public embed endpoint (cdn.syndication.twimg.com). Some long posts come back cut off, and the row says so where that happened.

Format: **Who (industry)**: LLM does / decision model does. Numbers. Source, date. **Label.**

## A. Named companies: production, or company tests on their own data

- **Microsoft XBOX Research (gaming, player research)**. LLM: none in the loop; GPT-6 Sol is the comparator. Microsoft-Decision-1: sorts "more than 10,000 open-ended pieces of feedback and reviews from surveys, STEAM, and Twitter/X... into a fixed set of themes established by researchers". Numbers: "competitive on quality with GPT-6 Sol while running over 14 times faster and 200 times less expensive." Source: https://commandline.microsoft.com/microsoft-decision-1-model-foundry/ (Achint Srivastava, 2026-10-09). **Published case (vendor's own team, internal test).**
- **Microsoft Copilot team (AI assistant quality control)**. LLM: Copilot writes the chat and agent responses. Decision-1: grades their quality. Numbers: "competitive with GPT5.6 Luna and 100 times faster." Source: same Microsoft post, 2026-10-09. **Published case (vendor internal).**
- **Microsoft on-call engineering (incident response)**. LLM: "Our on-call engineers use AI to retrieve relevant knowledge to respond to live incidents." Decision-1: does the knowledge retrieval step. Numbers: "performed better and faster than an LLM for knowledge retrieval" (no figures given). Source: same post, 2026-10-09. **Published case (vendor internal, no numbers).**
- **Microsoft Discovery (scientific R&D agents)**. LLM: the agent "evaluates a previous experiment, revises its approach". Decision-1: gives the rubric grades that drive replanning. Numbers: "46 times more consistent than the LLM-based score at three times the speed and resulted in nearly four times the speed on adaptive replanning". Source: same post, 2026-10-09. **Published case (vendor internal).**
- **Browserbase / Stagehand (browser automation)**. LLM: the fallback for any action below a 0.7 acceptance threshold. Jev: answers "which candidate is best" and "does any candidate match" for each `act()` call. Numbers: "In early testing, Act median latency drops from 1.97 seconds to 0.46 seconds which is about 4.3× faster (or 77% less time)." Source: https://www.browserbase.com/blog/what-is-jev (2026-09-21); repeated in LangChain's https://www.langchain.com/blog/building-prod-with-jev-and-langgraph (2026-09-25). **Published case (company's own framework, early testing).**
- **Browser Use (browser agents)**. LLM: "small LLM fallback to type". Jev: picks the element to act on at each step ("new action space every step"). Numbers: "Findings flights took 7s and cost only $0.0039". The repo browser-use/jev-ultrafast had about 23k stars on 2026-10-15 (madewithjev count). Source: https://github.com/browser-use/jev-ultrafast, Gregor Zunic's X post (via https://madewithjev.com/builds/browser-use-flights) and HN item 49735979 (2026-09-17). **Community demo (company-built, open source).**
- **MotherDuck (cloud data warehouse, SQL analytics)**. LLM: the older path classified rows with an LLM. Jev: `prompt_jev()`, a SQL function that returns a label, score or yes/no for each row. Numbers: "Text classification in MotherDuck just got about 50x faster at about 1% of the cost... On a 100,000-row benchmark it matched frontier LLM accuracy in 40 seconds for fifty cents. The comparable LLM took more than half an hour and cost $37." Their table: Jev 89%, $0.50, 40 s; gpt-5.6-terra 88%, $37.58, 31m59s; gpt-4o-mini 80%, $1.93. The benchmark is AG News (a public dataset), not customer data. Shipped "on all paid MotherDuck plans". Source: https://motherduck.com/blog/motherduck-supports-jev/ (2026-09-21). **Published case (shipped product feature; vendor benchmark on public data).**
- **Rox (AI for sales teams)**. LLM: the Rox agent answers the user's query. Jev Score: grades retrieved chunks from "transcripts, emails, CRM notes, news, and documents" on a four-level scale, so they can be reranked. Numbers: "We used Jev to retrieve sales data 20x faster, 10x cheaper, and 12% more accurate than GPT-5 Mini." Method: "75 production-realistic queries against a benchmark set by GPT-6 Astra on high reasoning." Source: https://x.com/rox_ai/status/2104642687534293353 and the method post /2104642689455292721 (2026-09-28). **Published case (offline test, company post).**
- **Glean (enterprise search)**. LLM: the existing baseline for routing and for citation judging (GPT-5.6 Luna). Jev: picks an expert route, reranks up to 50 results, and judges citation coverage. Numbers: on routing, 66.8% agreement and a "median per-entry speedup of 8.1×"; on reranking, "$0.00044 per query and 0.195 s at p50 offline", but production-order tie-breaks lifted Recall@6 from 40.2% to 44.3%, which the author flags; on citations, more repeatable than Luna even at xhigh reasoning. "We plan to launch Jev in some of these use cases" once data residency and other operational readiness are in place. Source: Tony Gentilcore's X article "Is Jev overhyped? We tested it on 4 real enterprise tasks" (https://x.com/tonygentilcore/status/2104639390266036251, 2026-09-28). The body was read in an Arabic repost (https://youmind.com/ar/landing/x-viral-articles/jev-enterprise-benchmark-test). **Published case (offline eval; original article body not directly opened).**
- **Sanity (content platform; internal agents)**. LLM: 66 company-built agents in Slack do the work. Jev: the router. It returns "the probability and confidence of each agent being the relevant one"; "If the confidence is below 0.4, it will return a list of the three most likely agents for the user to pick", and it answers yes or no on whether an agent should reply in a watched channel. Numbers: none on performance; 66 routable agents in a 300-person company; "we could adopt it in our router two weeks into the project." Source: https://www.sanity.io/engineering/how-we-built-our-company-agent-harness (2026-10-22). Knut Melvær on X: "Jev is used for the router and has worked pretty well so far!" **Published case (internal production, no metrics).**
- **Isotopes AI / aidnn (enterprise data-analytics agents)**. LLM: the "full team" of agents and guardrails behind the decision path. Jev: interprets a follow-up question in a Neutron App (grouping, dates, filters) and decides whether it can be answered from the data already loaded. Numbers: across three runs of 88 scenarios, "Jev 1.13 passed 100%, Jev 1.14 passed 93.6%, OpenAI passed 68.2%, and Microsoft passed 62.1%"; median time 0.807 s Jev 1.13, 1.546 s OpenAI, 2.708 s Microsoft. In production: "our production experience has been roughly 2–5× faster for this workflow... We're keeping Jev 1.13 as our default." Source: https://isotopes.ai/blog/decision-models (runs 2026-10-14, posted about 2026-10-15). **Published case (production, plus a three-vendor comparison).**
- **Abnormal Security (email security)**. LLM: frontier comparators (sonnet-5.5, luna-6). Decision models: attack yes/no, mail type and attack type, all in one request. Numbers: on 1,985 synthetic emails modelled on hard production cases, "The OpenAI Decisions API is the standout, catching most of what luna-6-max does at a fraction of the cost and latency"; "Jev the best calibrated of any model we tested"; their fine-tuned kev-4b lifted "recall at 99% precision from 7% to 66%". Their current stack costs "about a cent per thousand emails"; decision models moved "LLM-class judgment from dollars per thousand emails to cents", which makes them viable "behind prefilters", not on every email. Source: https://builders.abnormal.ai/p/classifying-emails-with-jev-and-the (2026-10-08). **Independent result (company's own eval; not deployed).**
- **Entagl (AI customer messaging; WhatsApp and web chat)**. LLM: the product's routing decisions came from "frontier Google Gemini and OpenAI GPT models", and the larger model stays as backup. Jev: routing, intent, prompt-injection and stop-messaging checks. Numbers: "5x faster (a median 329 ms vs 1,598 ms), 25x cheaper, and almost exactly as accurate (98.5% vs 99.0%)" on 1,357 labelled decisions; with an 85% confidence gate, "Jev handles 88% of decisions at 99.75% accuracy"; it then replayed "402 real routing decisions" from two client workspaces (a Middle East professional-services firm and a healthcare support service). Weak spots: Gulf Arabic dialects, and context missing from the prompt. Source: https://entagl.com/blog/typesafe-jev-benchmark-ai-decision-models (2026-09-23). **Published case (test plus shadow replay of real traffic).**
- **Proq (construction; plan sets to bills of materials)**. LLM: "an LLM pipeline we built on GPT-4.1" produces the bill of materials. Jev: classifies each sheet of the plan set. Numbers: "Jev classified an entire 26-sheet plan set in 2.9 seconds for $0.0052. It matched GPT-4.1 and GPT-6 Astra on 100% of sheet-level classifications while running 17–21x cheaper and 5x faster than our production pipeline." Source: https://x.com/hari_trinay/status/2101118529936519453 (Trinay Hari, 2026-09-19). **Published case (founder's post, one plan set).**
- **Every (media company; editorial judging)**. LLM: Fable 5.1 as comparator. Jev: 21 questions on each of 37 documents. Numbers: 1,709 judgments for under a cent; median 0.35 s per passage vs 8.83 s for Fable 5.1; found 6 of 7 planted defects (as summarised by madewithjev; the article is paywalled). Dan Shipper: "in our testing was 25x faster and 600x lower priced". Source: https://every.to/also-true-for-humans/mini-vibe-check-typesafe-s-jev-judged-everything-i-ve-written-in-0-7-seconds and https://x.com/danshipper/status/2099947471518474522 (2026-09-15/17). **Published case (company test, small).**
- **EmDash CMS (plugin marketplace moderation)**. LLM: the old pipeline "needed two general-purpose models to agree on text, plus another pass for images". Clef (Cloudflare): asks nine text questions and eight image questions; "A result of 0.45 or higher sends the listing to an operator for review. The model never has the final say." Numbers: "Across three repeats of 21 public text fixtures, Clef made the expected pass-or-review decision in all 63 runs... latency was 1.64 seconds at p95"; "passed all 37 plugin profiles and all 43 listing images". Jev "underperformed our baseline". Source: https://emdashcms.com/blog/how-emdash-uses-clef-to-moderate-the-plugin-registry (2026-10-07). **Published case (in production; vendor-affiliated, since EmDash is "brought to you by Cloudflare").**
- **Arcjet (security for AI coding agents)**. LLM: the monitored agents (Claude Code, Codex, Cursor, GitHub Copilot). Clef-flash: reviews batches of session activity for behaviour drift and credential theft, with separate thresholds for highlight, lock and contain. Numbers: none; "The model is very new, so we're still building evals from our data." Clef-flash was chosen over Clef because "the review runs frequently and needs to respond quickly". Source: https://arcjet.com/blog/how-we-built-ai-agent-behavior-drift-analysis-with-cloudflare-clef (2026-10-14). **Published case (shipped feature, no metrics).**
- **Cloudflare Threat Intelligence and other internal teams (security)**. LLM: gpt-oss-120b as comparator. Clef: classifies website domains (fashion, ecommerce, phishing) through Browser Run. Numbers: "This classification took our Clef model 2.2s to fetch, render, and classify the website. In contrast, our fastest general LLM gpt-oss-120b took 4.7s in the same workflow, and only returned two classifications." Also, with no numbers: the public docs GitHub repo "uses Clef to instantly detect and close spam issues", and the DLP team scans for PII such as government IDs. Sources: https://blog.cloudflare.com/clef-decision-models/ (2026-10-01) and https://blog.cloudflare.com/clef-faster-cheaper-multimodal/ (2026-10-09). **Published case (vendor internal).**
- **SREGym (SRE / incident diagnosis research)**. LLM: none in this pipeline; GPT-6 Astra grades, and LLM agents are the comparators. Jev: picks the root-cause component and the supporting evidence from collected cluster state. Numbers: "Jev passed 76.2% of diagnoses, close to GPT-5.6 Sol (medium)'s 77.8%, while running about 7× faster and costing about 200× less per diagnosis"; median 14.6 s. Source: https://www.sregym.com/blog/jev-driven-sre-diagnosis (about 2026-10-07; HN item 49986765). **Independent result (benchmark).**
- **Parallel Web Systems (search API)**. Decision models: rerank results and classify page changes. Numbers: top-K overlap on reranking was "Parallel fine-tuned reranker 75.21, Jev 71.45, Perplexity 70.68, Liquid d1 70.51... OpenAI Decisions 68.38"; "Jev... offers the best combination of cost and latency among the models we tested"; "Our small fine-tuned reranker scored 3.8 percentage points above the best decision model." Source: https://parallel.ai/blog/are-all-system-one-models-created-equal (2026-10-14/15). **Independent result (company eval on its own data).**
- **Navya AI (AI infrastructure consultancy)**. Test: 200 calls on AG News against human labels. Numbers: "Jev is the clear accuracy winner, 87.5–88% compared to 70–83% for cheaper LLMs... It costs more, though: $18.57 per million decisions versus $16.30 if you build it yourself"; 357.7 ms p50 from India. Source: https://navyaai.com/blog/jev-typesafe-limitations-production (2026-09-21). **Independent result.**
- **UiPath (enterprise automation)**. LLM: "reasoning agents or humans for tougher decisions". Jev (TypeSafe connector, preview): routing, grading agent output, document field choice. Numbers from "early internal experiments": "94% agreement with an LLM-as-a-judge system"; "7.7x lower cost and 4x-20x faster than the equivalent LLM judge." Source: https://www.uipath.com/blog/product-and-updates/typesafe-connector-bring-jev-models-to-uipath (2026-10-20). **Vendor claim (partner integration).**
- **LiteLLM (AI gateway; Auto Router)**. LLM: the selected model answers. Jev: picks the tier (simple, medium, complex, reasoning) before routing. Numbers: "TypeSafe JEV classified requests 5.43x as fast as Haiku... 126.81 ms versus 688.40 ms. Registry-priced classifier cost was 96.12% lower"; "JEV matched our benchmark's expected tiers on 95.00% of calls, versus 73.75% for Haiku" (240 calls, labels written by the same author). Source: https://docs.litellm.ai/blog/jev-auto-router-benchmark (2026-09-20). **Vendor claim (integrator benchmark, synthetic cases).**
- **TrueFoundry TrueForge (agent harness; client follow-ups)**. LLM: Opus reviews low-confidence matches. Jev: matches each client request to the right GitHub issue. Numbers: "tested it on 40 requests, and it was as accurate as letting Opus make every match, at 150x lower decision cost"; the Opus review "caught 5 wrong matches". Source: https://x.com/akshay_pachaar/status/2109909532352917658 (2026-10-13; full text via madewithjev). **Community demo (vendor-affiliated).**
- **Unsiloed AI (document extraction)**. LLM/VLM: Unsiloed extracts the fields. Jev: a Noul on each medication row asks whether the dose is plausible; code combines that with Unsiloed's confidence scores to send rows to review. Numbers: a demo on six rows only. Source: https://www.unsiloed.ai/blog/document-review-unsiloed-typesafe-jev (about 2026-10-01). **Vendor claim.**
- **LlamaIndex / Jerry Liu, DocJev (document processing)**. VLM: LlamaParse optional for complex pages. Jev: classifies document packets and splits them. Numbers: "6x faster than gpt-5.6-luna at equivalent accuracy" (madewithjev's summary; the X text is cut off at "It is 6x"). Source: https://github.com/jerryjliu/docjev and https://x.com/jerryjliu0/status/2102479924032577686 (2026-09-22). **Community demo (founder's open-source library).**
- **Datadog Labs, reflex (observability; circuit breakers)**. Jev: proposes Open, Probe or NoChange from Datadog telemetry; code checks the constraints before acting. Numbers: none; simulator only. Source: https://github.com/datadog-labs/reflex (about 2026-10-07; not opened directly, seen in the onlyoasis/awesome-jev-cases catalog). Separate from Datadog's Decisions API item. **Unverified (repo listing only).**
- **Vercel (developer platform)**. Jev is "the default model for its evaluate step" in Vercel's open eve agent framework. Adoption: "13% of its paid AI Gateway users were using Jev within 24 hours of its launch, which represents twice as many teams as any previous model launch" (TechTarget, citing a Vercel post). Sources: https://madewithjev.com/builds/vercel-eve and https://www.techtarget.com/it-infrastructure/news/366650696/Jev-decision-model-touted-as-quicker-cheaper-LLM-alternative (Sep 2026). **Vendor claim (adoption figure, not an outcome).**

## B. Builder demos and small business posts (self-reported)

- **Hassan El Mghari (fraud email screening)**. LLM: Kimi K3 takes every prediction under 95% confidence. Jev: classifies legit vs fraudulent. Numbers: "Jev classified 100 emails in 1.42 seconds... 31 emails fell below that threshold... The full pipeline got 96/100 correct for only ~$0.07." Source: https://x.com/nutlope/status/2100614659690713543 (2026-09-17). **Community demo.**
- **Kyotofin, tax-doc-classifier (tax preparation; document intake)**. LLM: before, "Claude Sonnet with the form registry in the prompt". Jev: picks one of 261 IRS forms and 7 page kinds for each page, with a 0.95 gate. Numbers: "$0.039 vs $0.00115 per page, 34× cheaper; ~3.3 s vs ~0.5 s, 6× faster"; 314 filled pages, 0 errors; "We ingest thousands of tax documents using an LLM pipeline built last tax season." Source: https://github.com/kyotofin/tax-doc-classifier (2026-09-18). The org's identity was not confirmed (the GitHub API returned nothing). **Community demo.**
- **Todd Dailey (home security camera)**. LLM: Gemma 4 26B describes the frame; DeepSeek V4.1 Flash wrote captions. Jev 1.14: "is a person in this frame?" across 4 frames, then a Box crop. Numbers: the old setup "caught only 14 of 23 people"; Jev "got all 23 in a test, with zero false alarms, in about 200 ms"; Gemma's descriptions went from 16/23 to 21/23; "about $0.00008 per event". Source: https://madewithjev.com/builds/doorbell-cam-jev-box (2026-10-15). **Community demo.**
- **Ghostfeed (short-video content tool)**. LLM: Gemini. Jev: labels 1,066 reaction videos by structure, reaction and who is on camera. Numbers: 1,066 videos in one weekend; no cost or accuracy given. Source: https://madewithjev.com/builds/ghostfeed-reaction-library (Meet Shukla on X, 2026-09-23). **Community demo (company post).**
- **Drape (virtual try-on)**. Jev: reads the transcript and the outfit, then picks from the closet in real time. Numbers: "$0.0011 per decision", "~620ms per decision". Source: https://madewithjev.com/builds/drape-virtual-try-on (Nailthy Tang, 2026-09-22). **Community demo.**
- **WhatsApp booking business (services; Mauricio Suárez)**. LLM: the production pipeline kept answering customers. Jev 1.13 ran in shadow on intents (quote, complaint, payment, job seeker). Numbers: 703 real turns from 105 phones (Sep 20–Oct 1); "Jev entregó una clasificación en 128 de esos 131" turns where the main provider failed; p50/p95 548/1220 ms; cost ratio "aproximadamente 25–75×", estimated rather than measured. The author's verdict: "no tengo evidencia para reemplazar al LLM". Source: https://mauriciosuarez.dev/es/articulos/typesafe-jev-part-2/ (2026-10-02). **Community demo (real-traffic shadow).**
- **Contact-form spam filter (Japanese property and API business, matsubokkuri)**. Jev: a four-way Choice (legitimate, sales pitch, wrong company, junk); at 0.8 or above the email gets a [SPAM] subject tag, and every email is still delivered. Numbers: on 181 past enquiries, "営業は全部 0.94 以上、正当な問い合わせは全部 0.35 以下" (all sales pitches at 0.94 or above, all legitimate enquiries at 0.35 or below); "1回あたり 0.01〜0.04 円程度（推定）" (about ¥0.01–0.04 per check, estimated). Source: https://zenn.dev/matsubokkuri/articles/2026-10-23-contact-form-spam-typesafe-jev (2026-10-23). **Community demo.**
- **Ask HN, "Anyone using Jev / other decision models?" (thread 50072702, 2026-10-13)**. A video editor team: "exposes 100+ possible tools to LLMs. We use Jev to decide which subset of tools to send to the LLM." Another commenter replaced a GPT-5.6 Luna ranker sub-agent with Jev: "Saved 5-10s in each round, no precision loss." Others swapped Haiku-based prompt-injection judges and moderation checks for Jev. Source: https://news.ycombinator.com/item?id=50072702. **Unverified (anonymous comments).**

## C. Workflow templates (n8n; fill the "still to research" industries; no numbers)

- **Insurance claims triage (n8n #19969, Divyanshu Gupta, 2026-09-26)**. Jev: "classify claim type, score severity, and estimate fraud risk and customer distress with confidence values"; uncertain or risky claims go to Slack for a person. DeepSeek (LLM): "calculates a suggested payout". https://n8n.io/workflows/19969. **Community demo.**
- **Accounts payable intake (n8n #19907, Khairul Muhtadin, 2026-09-24)**. Jev: checks the invoice for PO, amount, vendor and bank details, plus a completeness score, then routes it to the payment run or vendor follow-up. OpenAI: writes a daily backlog brief. https://n8n.io/workflows/19907. **Community demo.**
- **Privacy gate before external sends (n8n #20452, 2026-10-05)**. Jev: scores outbound records for personal data; "at or above 0.85 the send is blocked, at or below 0.15 it is allowed", and anything in between is held for the privacy officer. gpt-6-luna is in the flow. https://n8n.io/workflows/20452. **Community demo.**
- **Incident severity routing (n8n #20451, 2026-10-05)**. Jev: SEV1–SEV4 lanes, with low confidence held for the incident commander. GPT-6-Luna: monthly trend brief. https://n8n.io/workflows/20451. **Community demo.**
- **Trust and safety report triage (n8n #20450, 2026-10-05)**. Jev: five policy categories at a 0.6 threshold, each with its own SLA queue. https://n8n.io/workflows/20450. **Community demo.**
- **Gmail triage plus drafted replies (n8n #20705, Dr. Firas, 2026-10-09)**. Jev: urgency, needs-reply, upset sender, and department route. OpenAI: drafts the reply. https://n8n.io/workflows/20705. **Community demo.**
- **UK regulatory news filter, FCA RSS (n8n #19786, 2026-09-21)**. Embeddings dedupe; Jev scores and approves stories. https://n8n.io/workflows/19786. **Community demo.**

## Research 2026-11-02 (daily run)

Most hosts could not be opened by the research tools this run (network policy); items marked "not opened" rest on search summaries only. Kiva and Isotopes AI were opened directly.

- **Kiva Inc. (Japan; Samurai App, a work platform with AI agents)**. LLM: the agents read, write and act; before, a fast general LLM also made every backend call with a self-reported confidence ("no absolute meaning": 0.95-0.97 on right screen moves, 0.70 on wrong ones). Jev 1.13 (via OpenRouter): ten backend calls (document attack check, company-rule check, did the scheduled task succeed, should the AI reply in team chat, weekly duplicate check, tool shortlist, skill choice, approval needed, next screen move, next browser move), moved in two days from 2026-09-18. Numbers on Kiva's own test cases: of 7 compared, 3 better, 4 equal, 0 worse (task success 51/54 to 54/54; document check 57/60 to 60/60); 1.6-4.5x faster; cost 1/8 to 1/11. Lessons: bar on the safe answer's probability, not the top pick's confidence; fix option descriptions, not the bar; backup LLM needs its own bar and must return probabilities. Not yet measured on real tenant data. Source: https://zenn.dev/kiva/articles/c325f91bd8eab8 (CTO "uchida", 2026-09-21, Japanese). **Published case (company test, small own test sets).** Used for the 2026-11-02 post.
- **Isotopes AI (aidnn; analytics agents)**, re-opened 2026-11-02: 0.50 confidence gate on a "Reflex" fast path for dashboard follow-ups; unresolved questions go to the full agent team; "our production experience has been roughly 2–5× faster for this workflow"; Jev 1.13 passed 264 of 264 attempts vs OpenAI 180 and Microsoft 164 on its private suite. Source: https://isotopes.ai/blog/decision-models (Prasanth Jayachandran, 2026-10-15). **Published case.**
- **OpenAI Decisions API customers (Box, Sierra, Ramp, Datadog, Speak)**: quotes from named people (Box: Biswaroop Palit, VP Product; Sierra: Ajeet Grewal; Ramp: René Sultan; Datadog: AJ Stuyvenberg; Speak: Andrew Hsu, CTO) appear only on OpenAI's GA page (Oct 22, 2026), which returns 403 to our tools. Box's own demo (X post Oct 15 and a dev.to tutorial) used 30 certificates and sends every route to a person. **Vendor claim; not opened.**
- **Musubi PolicyLM-1.7B (content moderation)**: policy-conditioned scores plus a threshold; 84.2% vs 90.9% for gpt-oss-safeguard-20B on Musubi's benchmark; no named customer. TechCrunch 2026-10-06. **Vendor claim; not opened.**
- **Classmethod (Japan; trade-document page types)**: about 20 OCR'd pages; every page Jev got wrong had a low probability. https://dev.classmethod.jp/articles/typesafe-jev-doc-type-classification/ **Community demo; not opened.**
- **Kartha Health (medical coding review on Jev)**: "LLM-free clinical agents"; demo only, no numbers. LinkedIn. **Community demo; not opened.**
- **Litigaze (eDiscovery)**: CEO Len Hickey interviewed on decision systems; no numbers. Artificial Lawyer, 2026-10-13. **Unverified; not opened.**
- **HAQQ (legal AI)**: own test found Jev scored fabricated citations above real ones. https://www.haqq.ai/blog/jev-legal-ai-hallucination-detection.html **Independent result; not opened.** A caution for hallucination judging.
- **Check Point Research (security)**: prompt injection flipped Jev's verdict in 25 of 27 runs (as reported by StationX). **Independent result; not opened.** A caution for auto-acting on confident calls.
- **Kyoto (kyotofin, tax-doc-classifier)**, re-checked: Kyoto is "an AI Financial Advisor grounded in your tax liability", not a tax firm; "314 filled pages, 0 errors" is a TaxCalcBench row, not Kyoto's documents.
- **Hassan El Mghari (fraud emails)**, re-checked: his repo says 92 of 100 and about $0.102, not the post's 96/100.
- **New models (launches, no customer)**: vLLM Semantic Router + AMD d3-ultra (27B open, Oct 26); Liquid AI LFM3 with d1-2B and d1-omni-2B (Oct 27); Parallel Decisions API, web-grounded with citations (Oct 22 or 25). **Vendor claims.**

## Research 2026-11-03 (daily run; every source opened with curl)

- **Trellis (charity fundraising software; donor matching into Raiser's Edge NXT)**. LLM before: Qwen3 235B on Bedrock decided the matches rules couldn't. Jev: a Choice (which candidate, if any) plus a Score. Replay of 2,024 real production decisions (1,908 held out), disagreements bucketed by code and every case against Jev read by a human: correct 97.3% vs 94.6%; wrong 23 (plus 31 policy cases) vs 109; Qwen linked a relative 12 times, Jev declined every one; $0.17 vs $5.51; 151 ms vs ~4 s. Still in shadow, not switched. No LLM in the after (decision model replaces it). Jay Bell, CTO and co-founder, 2026-09-18. https://tech.trellis.org/blog/2026-09-18-Jev-vs-Qwen-Better-Constituent-Matching-at-3-Percent-of-the-Cost/ **Published case.**
- **Recruitly (recruiting CRM)**. Jev live on nine decisions (reply type, risky agent action, needs a human, per-attribute scores, does the retrieved text answer the question); "When it is unsure, the case goes to the language model exactly as it did before"; the LLM writes. On 274 real cases with known answers: 267 right every run, 0 confidently wrong (80% bar) vs 26 for Qwen Decision. No before/after against the old LLM path; no volume. Author "Siva", 2026-09-18 and 2026-09-27. https://recruitly.io/resources/decision-model-in-production-the-day-it-was-released and https://recruitly.io/ai/model-benchmarks **Published case.**
- **Astronomer (managed Airflow)**. Job-title classification (250,000 titles), Snowflake Cortex AI_CLASSIFY vs Jev on a 4,000-title sample: 66 s and $0.16 vs $11-$21; on 44 confident disagreements the written rules sided with Jev 41 times; below a bar Airflow asks a person. Julian LaNeve (CTO), Kaxil Naik, 2026-09-22. https://www.astronomer.io/blog/what-jev-will-do-to-data-engineering/ **Published case (vendor sells Jev access).**
- **OpenRouter (Banking77 bank-support intents)**. Cascade: Jev at a 0.90 bar, the rest to Claude Opus 5: "76% of traffic bypasses Opus", accuracy within 0.4 points of Opus alone, cost cut 3.5x (upper bound: same examples). Kenny Rogers, 2026-09-22, updated 2026-10-16. https://openrouter.ai/blog/insights/jev-vs-claude-opus-5-classification/ **Independent result on a public dataset.**
- **YTAL (Japan; knowledge platform, entity resolution)**. Production-log replay, 0.85 bar, holds back to the LLM process: model about 96% cheaper per call, but whole system about 4.1% MORE expensive because holds sent whole batches back; did not adopt. 2026-09-17. https://ytal.io/blog/typesafe-jev-entity-resolution-production-replay/ **Published case (counter-example).**
- **Southbridge AI (entity resolution, Ohio campaign-finance records)**. https://www.southbridge.ai/blog/jev-entity-resolution **Vendor claim.**
- **Weathernews (Japan; auto-approval of AI agent actions)**. Dev PoC on made-up cases. https://zenn.dev/weathernews/articles/jev-auto-approval-poc **Published case (PoC).**
- **Metaview (recruiting agents)**. CTO on X claims about 10x; blog says 18x; no data. https://www.metaview.ai/resources/blog/october-2026-botless-notes-faster-agents **Company claim.**
- **KOIYAL (Japan; weekly four-way triage)**. Parallel run on 8 then 30 items, with a threshold table. https://koiyal.com/blog/jev-harness-parallel-run **Published case (small).**
- **distil labs (accounts payable pay-or-hold)**. Synthetic data: Jev 0.79 vs 0.98 for a fine-tuned small model. https://www.distillabs.ai/blog/jev-or-a-fine-tuned-small-model-we-built-a-pipeline-with-both-to-see-the-real-difference/ **Vendor claim (competitor).**
- **AI Neversleep (Korea; inquiry routing in Slack)**. No results yet. https://www.aineversleep.com/blog/jev-decision-model-inquiry-router/ **Community demo.**

## Research 2026-11-05 (daily run; every source opened with curl)

- **Southbridge AI (entity resolution, Ohio campaign finance) — USED Nov 5.** Three-way test on 200 hard groups: LLMs alone (GPT-5.6 Luna + Gemini 3.7 Flash) 199, 30.12¢, 715 s; Jev alone 195 (1 wrong, 4 declined), 3.37¢, 56 s; Jev + Luna reviewing the 5 least-sure groups 199, 4.35¢, 115 s; Fable alone 200, $9.83. Ten reviews: fixed 5, broke 1. Answer key model-built (Luna helped), mistakes hand-audited. Data files published (economics.json, research-results.json). Hrishi Olickel, 2026-09-20. **Company report (pipeline-tool vendor).**
- **Microsoft (Microsoft-Decision-1, internal teams)**. Xbox Research: 10,000+ feedback items into themes, "competitive on quality with GPT-6 Sol", 14x faster, 200x cheaper; Copilot QA "competitive with GPT5.6 Luna and 100 times faster"; Discovery uses it as the grader inside an LLM agent loop, "46 times more consistent". No method. Achint Srivastava, 2026-10-09. https://commandline.microsoft.com/microsoft-decision-1-model-foundry/ **Vendor claim.**
- **Cisco AI Defense (safety classification)**. Jev vs Cisco's fine-tuned 1B classifier on 6 datasets incl. 18k multi-turn: recall at 0.5% FPR 61% vs 34%; Jev beat a Gemma 4 31B judge on AUC in 7 of 8. LLM-made labels; no cost. 2026-10-05. **Independent result (competitor).**
- **Torq (security alert triage)**. Public dataset: Jev 21.13%, Gemini Flash 46.48%, Torq's classifier 80.28%. 2026-09-24. **Negative result (competitor).**
- **Databricks / MLflow (answer judging)**. 72 hand-built answers: Jev agreed with humans on 64, GPT-OSS-120B on 72; Jev about 7x faster; sending Jev's 0.2-0.8 band to GPT-OSS gave 72/72 with 12-13 rerouted (band chosen on the same data). 2026-09-25. **Community/vendor demo.**
- **Proceda (community demo)**. Qwen + Jev on 360 public cases: 29.6% fewer LLM calls, 26.6% lower cost, 360/360 vs 357/360. 2026-10-12. **Community demo.**
- **Follow-ups:** Trellis has no post after Sept 18 (still shadow). Recruitly's benchmark page now shows Jev 302/310 (was 267/274), undated. The Startup Fortune TypeSafe "leak" report is unconfirmed; AIToolsRecap retracted its copy on Oct 31.

## Research 2026-11-10 (daily run; every source opened with curl)

- **Hightouch (marketing platform; checking customer profiles for wrongly joined people) — USED Nov 10.** 1,000 made-up profiles: Claude Opus 5.5 alone 99.0% at $3.86/1k; Jev alone 95.7% at $0.05; Jev with Opus on its 30-90% zone 98.8% at $0.88 (77% less), 22% sent. Harder set: Opus 95.1% $5.39, coupled Jev 95.3% $2.94, coupled GPT-6 Luna 91.6% (overconfident). 2026-11-04. https://hightouch.com/blog/llm-judges-identity-resolution **Published case (company test, synthetic data).**
- **Amazon internal ticketing (AWS Strands Decider replaced Claude Sonnet 4.6 on 20 ticket categories).** Side-by-side on live traffic, every disagreement judged; about 98% lower cost per ticket, 4,215 ms vs 897 ms, "millions" saved a year; no accuracy figure. 2026-11-09. https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider/ **Vendor claim (replacement, not coupling).**
- **OpenRouter Auto Router (production).** A decision model rates each request, then a policy picks the LLM; routing step 0.65 s vs 1.96 s at p90; 4x fewer invalid tool calls in beta; Auto Code "in line with" Opus 5.5 at 74% less per task. 2026-11-06. **Company claim.**
- **Salesforce Koa Decisions (Agentforce routing).** 26 ms vs 1.4 s for an LLM. 2026-11-06. **Vendor claim.**
- **Ragic (no-code database).** 10,000+ runs about $200 on Gemini Flash; 97-98% saving with Jev estimated from price lists. 2026-11-06. **Press release, estimate.**
- **Kiva (Japan) follow-up.** Decision model decides whether a chat needs a reply before the LLM writes one; no numbers. 2026-11-06. **Published case (architecture only).**
- **AWS how-to.** Decision model screens every agent turn; an LLM judge reviews only flagged ones; no numbers. 2026-11-04. **Vendor how-to.**
- **Vercel AI Gateway index.** Decision models are 26% of gateway requests and 0.53% of spend. 2026-11-09. **Vendor data.**
- **Follow-ups:** no change at Trellis, Recruitly (302/310), Southbridge, Entagl, Harness, Jack & Jill, Microsoft, Cisco, Torq, MLflow, Proceda, Astronomer, Weathernews, YTAL, KOIYAL, distil labs, Paraform, Metaview.

## Research 2026-11-11 (daily run; every source opened with curl)

- **Amazon internal ticketing — USED Nov 11.** See the Nov 10 entry: Strands Decider replaced Claude Sonnet 4.6 on 20 labels after a three-way switch; 98% lower cost per ticket, 78% less time per call; no accuracy figure. **Vendor case study (replacement).**
- **AWS Builder Center demo (Nick Ihm, security-camera frames).** Strands Decider 2B screens frames before a vision LLM writes the alert. In front of Gemma 4 31B: cutoff 0.1 sends 92% to the LLM, saves 7%, accuracy unchanged at 88.0%; cutoff 0.2 sends 66%, saves 32%, accuracy 85.2%. Simulated from stored answers, cutoffs tuned on the test set. 2026-11-10. **Community demo (AWS employee).**
- **CodeCut (Khuyen Tran, product matching on public Abt-Buy).** Embeddings shortlist 3, Jev picks one or none; at p > 0.7, 808 merges with 1 wrong vs 318-341 wrong for free tools; about $0.03 for 1,081 questions. No LLM in the loop. 2026-11-11. **Independent result.**
- **Sardine (fraud/KYC).** Jev caught 27 of 29 fraudulent transactions in one real ring vs 18 for Claude Sonnet and 26 for rules, about 1/25th the cost. Replacement, tiny sample. 2026-11-02. https://www.sardine.ai/blog/typesafe-ai-jev-fraud-detection **Published case.**
- **Ahrefs Reviewotron (AI code review).** Jev approves or rejects which LLM security-analysis agents run; on 14 real reviews kept 20/20 findings, mean net saving $0.16 per review (counterfactual replay). 2026-09-22/28. https://github.com/ahrefs/reviewotron **Published experiment (coupled).**
- **Audiala (travel app).** Jev router rolled back after 23 minutes; hybrid gain did not repeat. 2026-09-22. https://audiala.com/blog/jev-in-production **Published case (negative).**
- **Hirundo study.** Decision models on Qwen backbones show a China-topic bias; Jev 1.13 marked 12 of 20 neutral China explainers not brand-safe. 2026-11-09. **Independent result (vendor of a fix).**
- **Korean launches (Upstage Solar Decide, Trillion Labs, Dachi Cloud).** No customer data. 2026-11-11. **News.**

## Research 2026-11-12 (daily run; every source opened with curl)

- **Currents News API (media, news briefings): USED Nov 12.** Jev screens each article's headline and summary before an LLM (Claude Sonnet 4.6, Gemini 3.8 Flash, GLM 5.3 Flash) writes a briefing. 2,000 live articles, blind panel of 4 AI judges: at a 0.70 bar LLM input fell 16-18%, 5 of 6 quality cells too close to call; net positive with Sonnet, negative with GPT-5 Mini by Currents' price math. Company report, Sept 20, 2026. https://currentsapi.services/en/blog/cut-llm-token-costs-typesafe-jev-prefiltering
- **Google Gemini Notebook (consumer AI, model routing).** The Gemini Decisions API sends each query to a model tier and thinking level, "with up to 40% lower latency". Also Stitch, CC and a Search safety layer. Vendor claim, no share routed or accuracy. Launch Nov 11, 2026. https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/
- **Alibaba Cloud HiRoute (agent tooling, cheap vs flagship model per turn).** Decision model answers three questions per turn; code picks the model. Jev 1.14 policy accuracy "54.86% → 100.00%" (math) on synthetic reviewed checkpoints; no realized savings. Vendor research, Qiita Nov 10. https://qiita.com/alibabacloud-sa/items/dabbd16e1d1f26f2ae4a
- **Momentuum blue / Coforge (insurance underwriting).** Four decision models swapped into an LLM pipeline; Jev 8 of 8 rule-derived outcomes; an agreement step with the LLM caught a bad approval. Synthetic, tiny. https://www.momentuumblue.si/whitepaper/decision-models-under-audit
- **CIO column, Pete Johnson (MongoDB): Pac-Man planner.** Code beat Jev beat Claude Haiku; "I don't know of any customers running System One models in production yet." Nov 12. https://www.cio.com/article/4247450/jev-and-the-era-of-model-tetris.html
- **sao.dev (tagging): OpenAI Decisions vs a fine-tuned 4B model.** 0.77 vs 0.91 macro F1; OpenAI answers "overconfident". Independent result, Oct 15. https://blog.sao.dev/decision-models-need-labels/
- **OpenRouter tutorial (support intake): LLM extracts fields, Jev labels intent and needs_human.** 24 messages only. Nov 10. https://openrouter.ai/blog/tutorials/structured-output-llm/
- **Development Seed stac-zap (geospatial search).** Jev picks the satellite catalog, collection and place; no LLM in the loop. README only. https://github.com/developmentseed/stac-zap

## Research 2026-11-13 (daily run; every source opened with curl unless marked)

- **Subworkflow / Ragextract (legal discovery, document extraction): USED Nov 13.** Search shortlists 15 pages; Jev judges each page against each column question; the LLM reads the top 6. No page over a 0.30 bar means "not found" and no LLM call. Made-up 300-page file, 30 questions: answer page first 19 of 20 vs search 12; 8 of 10 absent questions caught with no answerable lost (search 3). Not shipped: Subworkflow won't send customer files to Jev over TypeSafe's MCA telemetry clause. Company report, Oct 18, 2026. https://subworkflow.ai/blog/ragextract/rag-vs-jag
- **Parcha Labs / AgentRun (KYC/KYB, merchant underwriting).** Jev reads each document page; code thresholds route to valid, invalid or a person; one LLM call writes the report; the agent runs only when the workflow isn't sure. 19 of 20 invented documents (thresholds tuned on the same 20), 4 of 4 unseen pages. Company report, Oct 30, 2026. Runner-up Nov 13. https://agentrun.ai/blog/you-may-not-need-an-agent-after-all
- **Google Developers Blog, Sergio Villani (coding agents, model routing).** Jev flags complex tasks so Flash-Lite escalates to Flash; 34 of 34 unseen tasks, router solved all 50; with a capped model the router cost slightly more than skipping it. 50 hand-labelled prompts, one run. Nov 3, 2026. Runner-up Nov 13. https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/
- **Perplexity Decider v1.3 (AI search, agent security logs).** Vendor's own use: 7,000 agent sessions led to 14 proposed rule fixes, 6 shipped; 93.98% agreement with LLM judges on 1M requests. Primary post blocked (Cloudflare); secondary only (Unite.AI, AI-written). Nov 12. https://www.unite.ai/perplexity-releases-decider-v1-3-models-with-text-span-extraction/
- **SlopCop / Mjolnir, Jonathan Ellis (developer tools, relevance classifier).** Buyer's bake-off: GLiDE AP 0.736, Jev 0.650, Gemini Decision 1 0.596, OpenAI Decisions 0.528; chose GLiDE. Lesson: labels filtered through the incumbent made Jev's recall look 0.91, 0.57 against an independent panel. Company report, Nov 12. https://blog.slopcop.com/comparing-jev-gemini-and-openai-decision-models/
- **Tech Times / Artificial Analysis AA-Paperclip (document work, context).** Best decision model passes 63% of documents needing all 15 answers right vs 92% for Claude Haiku 5.5; an argument for an LLM fallback. Independent result (summary), Nov 13. https://www.techtimes.com/articles/330611/20261113/google-gemini-decisions-api-cuts-20-check-cost-16x-top-decision-model-passes-63-documents.htm
- **JEV Paper Radar, Eliot5566 (healthcare, systematic-review screening).** Jev screens literature; an LLM writes TL;DRs for the top 10. On 4 unseen Cochrane reviews: 96.9% of included studies kept, 78% of reading removed; thresholds fitted on the same judgments. Community demo, README via raw.githubusercontent.com. https://github.com/Eliot5566/JEV-Paper-Radar
- **ZJU / Baidu preprint (agent training).** Frozen Jev scores each agent action as a training signal; ALFWorld 72.8% to 82.9%. Simulated, baselines not matched. Nov 12. https://www.alphaxiv.org/abs/2611.17167
- **OrbitronAI "System 1 Models" (banking, government, Gulf).** Locally hosted launch, waitlist, no customer or numbers. Nov 12.
- **Inception Mercury API shutting down Dec 28, 2026** (Inception email as posted on HN 50470335). Drop Mercury Decide from the product list after that date.

## Research 2026-11-14 (daily run; every source opened with curl)

- **PostHog (developer tools, product analytics): USED Nov 14.** Production: two narrow yes/no decision-model questions screen each Replay Vision recording summary for personal details; at 0.4 or above Gemini rewrites it and it is checked again; "In production, 98.7% skip the LLM call entirely." Also a Slack-bot answer filter (0.85 on two questions), a choice-question model router, a rerank after embeddings (about 25% better on 20 queries), a Jev chart picker; failures: PR-review ranking AUC 0.52, a chained job that flooded the model server, bars that moved between model versions. Own model Jeeves (9B, MIT, reasons when unsure) is the default. Company report, Jina Yoon, Nov 9, 2026 (HN Nov 14). https://posthog.com/newsletter/decision-models
- **Altis AI (P&C insurance claims for repair shops).** Jev decides which technical documents reach the frontier-model reasoner; bar keeps sources behind more than 90% of previously reviewed suggestions; fails open; 30% reasoner-cost cut in the title only. Company report (CEO Nayan Kote), Oct 6, 2026. Runner-up Nov 14. https://hackernoon.com/using-jev-to-reduce-our-reasoner-cost-by-30percent
- **Parcha Labs / AgentRun (KYB) deep dive.** Demo code recovered from tag v0.1.0-beta.33 (removed from main Nov 11): exact questions, thresholds, answer key. All 4 "unseen" pages were valid, so 4 of 4 never tests catching a defect; no agent baseline for documents. Runner-up again.
- **Emuyn LLC (education apps, Japan).** Jev scores 1,727 dictionary groupings; Claude Code reviews only 60 (about 3.5%) and fixes 42 errors; Jev about $0.06; 150-pair pilot AUC 0.973. Company report, Qiita, Nov 14. https://qiita.com/emuyn/items/50bbed74e49e49198587
- **Takatama (public-sector FAQ search, test).** Gemini Decision 1 replaces Gemini Flash as reranker on 587 municipal-FAQ questions: median 2.43 s to 0.38 s, cost $1.447 to $0.177, top-1 84.7% to 82.8%. Single developer's test, Qiita, Nov 14.
- **Google Developers Blog router (Nov 3) deep dive.** Jev router 50/50 for $0.02287 at 1.90 s vs best no-router setup 50/50 for $0.02632 at 3.55 s (about 13% cheaper, 46% faster, our arithmetic); the post's own advice: start with Flash on low thinking (52% cut, no router).
- **Perplexity Decider follow-up (FourWeekMBA, Nov 13).** Flagged log records go to an agent that proposes rule fixes; a security engineer approves each. Primary post still blocked.
- **Cmpnd / Drew Breunig (Nov 13).** An LLM edits a decision model's weights; +6.5 to 20.0 accuracy points with threshold refitting. Benchmark only.
- **Amplitude (late Sept).** Jev as first-pass chart-anomaly screen, escalating to an LLM or analyst; synthetic.
- **Deep Noodle decide CLI (Show HN Nov 13).** Decision model scores every function; Claude reads the top 15.
- **Nace.AI (Business Wire, Nov 13).** Drex Max tops a decision index; vendor claim, no named customer.

## Research 2026-11-15 (daily run; every source opened with curl)

- **Rakuten Ichiba (retail marketplace search): USED Nov 15.** Search retrieves up to 50 candidates; a decision model "that leverages LLM for intent-understanding" returns match or not "with a probability" from product photos, description and full context; results re-ordered. A/B test vs production baseline, Oct 2026: conversion +32.3% (p < 0.01), "Combined effect: Decision Model + Next-Generation Search Engine. The test does not isolate the Decision Model contribution." Plan: decision models for "search, recommendation, and ads". Company report (Q3 FY2026 deck, slides 55-56, Nov 13). https://global.rakuten.com/corp/investors/assets/doc/documents/26Q3MAINPPT_E.pdf ; PPC Land Nov 14 (Ting Cai quote).
- **Crissy Field GmbH (security research, Hamburg).** Local elephant-1 decision model screened Supabase data from 24,664 Lovable sites at an 85% threshold; "nearly 4,000 websites leaked" privacy-sensitive data; results to Lovable's head of security. HN comments by the author only (Nov 14). Runner-up.
- **Hiroyamayu (household school-letter calendar, Japan).** Gemini extracts events, Gemini Decision 1 picks one of 8 calendars for 203 candidates, Flash Lite writes names; about 10 yen to about 3 yen per run; 0.5-0.6 band to the person. Individual, Zenn Nov 15. Runner-up.
- **Plainlamp (Dutch pre-launch startup, lesson gating).** Bake-off of 8 decision models on 339 descriptions; Perplexity Decider V1.2 336/339, none better; test cost US$0.434; Claude wrote and marked the test set. Nov 13-14.
- **Sumibi IME (Japanese input method, one developer).** Decision model decides when to convert per keystroke: Gemini 26/28, Jev 25/28, OpenAI 12/28; p50 373 ms Gemini vs 229 ms Jev. Zenn Nov 15.
- **Altis AI deep dive.** 30% appears only in title/metadata; body gives no cost or volume; enforce mode not confirmed; company facts unconfirmable outside the post. Downgrade evidence to 2.
- **Aurora Mobile GPTBots.ai (Sep 22).** Router, retrieval filter and intent classifier on Jev, GPT and Claude for reasoning. Vendor claim, no customer numbers.
- **Parloa (Oct 6).** CX-agent company tested Jev as an evaluation judge vs 13 generative models; "most accurate and the fastest"; no numbers; not in live pipeline.
- **LG U+ (telecom).** "Model routing" cut costs over 25-30% in internal tests; not shown to be a decision model. Adjacent only.

## Added Nov 16, 2026 (research r1116)

- **Hiroyama Yu, household school-letter calendar (Zenn, Nov 15). USED Nov 16.** Gemini Decision 1 picks one of 7 calendars or "don't add" for ~200 events in one request; Flash Lite merges and names; code does dates (jpholiday); fallback to old 3.6 Flash. Old LLM was secretly merging, naming and writing notes, so a straight swap was rejected. ~¥10 to ~¥3 per run (70%); monthly ~¥110 to ~¥40. Self-report, one household, days in production.
- **Japan Trading Card Center x-pulse (Zenn, Oct 22 and 26). Production since Oct 3.** Jev judges every X post (relevance, 8 types, 5-level sentiment); negatives to CS in Slack. ~$5/month, ~0.7 s/post; batching 75 questions: one-per-request was 6.3x slower, 1.3x costlier. Ported to OpenAI Decisions: $7.75 vs $16.55/month. No LLM in loop. Company report.
- **Thorsten Meyer publishing fleet (Sep 29).** Three Jev uses live, ~90,000 decisions; Jev is fallback when the primary LLM classifier errors; 78,889-article language scan for $2.01; 89% agreement with a frontier LLM, 97-99% at 0.8+. Self-reported.
- **TOKIUM invoices (Zenn, Oct 8).** Gemini Flash-Lite extracts; Clef, OpenAI Decisions, Jev asked if each value is right. Fixed 0.9 line rejected 40-45% of good values; shared-OCR misreads scored high. Image re-read plus code checks: 94.5% accepted, 0 errors. Synthetic documents, test only. Negative finding for decision-model-only gating.
- **Mastra GitHub issues.** Jev matched the maintainer ~10 of 78. Company's own test.
- **chot Inc. website inquiries.** Jev replaced gpt-5.6-luna for routing to HubSpot forms: 290/290 vs 288/290, median 375 ms vs 1,605 ms, 29 rewritten real messages.
- **Kusuri no Madoguchi phone agent.** Jev reads partial speech so GPT starts early: 2,583 ms to 1,296 ms reply delay. Prototype.
- **Sapeet HR.** Jev scores engineer-to-project fit; made-up data.
- **Zoom `zoom-decisions`.** New vendor decision model; one developer demo only.
- **Forecall (miraistudio).** Jev before and after Claude/GPT in an MCP-tool failure knowledge base; production, few numbers.
- **Emuni Inc. hackathon.** Four Jev manufacturing uses; one team has Jev score and an LLM write.
- **Akhil Koduri claims triage (Nov 5).** Jev vs Claude Opus 5 on 46 synthetic claims. Prototype.
- **Plannotator sem-jiff (Show HN, Nov 15).** Rules, then Jev, then Clef tie-break in code review: finds 66% to 87% of 193 cases, wrong 1 to 5.
- **Hirokazu Fujihira (Zenn, Nov 15).** Gemini Decision 1, Jev, GPT-6 Luna on 300 Japanese intent questions: 250, 250, 246.
- **Not opened:** TypeSafe CEO AI Engineer talk (Nov 15, YouTube 429), Databricks ai_decide() vs Jev (Medium 403), Snowflake blog (403).

## Added Nov 17, 2026 (research r1117)

- **SellScale / Selix (Sept 22). USED Nov 17.** Production. Decision model decides speak / stay quiet / bring in teammate in Slack group chats (unsure = stay quiet); LLM writes the reply. Eval-data pipeline: decision model labels records, unsure to the LLM, every label logs its source. Bar 99% to replace a working LLM step, 96% for the new group-chat feature; "About half of the workflows we tested were acceptable"; rubric questions 60-70%. Jev 100-120 ms vs 280-600 ms for fast LLMs. No volumes or costs. Company report.
- **Lightpanda (Nov 10), release 1.0.3.** Jev makes page judgments (login wall, CAPTCHA, which button), chat model writes; sign-in 0.34 s vs 5.0 s with Claude Haiku 5.5; semantic tree cut wrong answers ~2/3; 30-site crawl. Company report, small tests.
- **CMU preprint arXiv 2609.26550 (Li, Miao, Krishnan, Padman).** Jev-as-a-judge within 3 points of GPT-6 where verdict readable from text, at 0.36% of fee; cascade 0.9 points more accurate than GPT-6 on 1,610 pairs at 41% of fee; live test matched exactly. Independent research.
- **IEEE Spectrum (Nov 16).** Cloudflare's internal decision-model uses (spam PRs, phishing, prompt injection, outage emails); Michelle Chen: "offload 80 percent". Journalism; no Cloudflare numbers.
- **OpenRouter chart (Nov 17, via FourWeekMBA).** Jev served 31% of OpenRouter classification requests, week of Nov 9. Market share, not a case.
- **TypeSafe CEO talk and 20VC (Nov 15-16), via BigGo AI summaries only.** "a third of the Fortune 500" usage; real automation "tied at roughly 0%". Unverified against video.
- **kyotofin tax-doc-classifier (@nedwize).** Jev replaced Claude Sonnet page classifier: ~97% cheaper per page, ~3.3 s to ~0.5 s, 0 wrong on 314 forms. Org unnamed; production unclear.
- **SCSK TechHarmony.** Jev vs Sonnet 4.6 on accounting-support triage: 149x cheaper, 6.5x faster, 299/300 agreement; recommends Jev then LLM in series. Synthetic.
- **Dataiku.** Eight decision models as router in a supplier-onboarding agent: OpenAI Decisions 91% vs GPT-6.1 Sol 92% at ~4% of cost. Synthetic.
- **Karl Weinmeister (Google Cloud Community, Nov 17).** Gemini Decision 1 router in front of Gemini tiers cut spend "nearly 40%" on 150 tasks. Community demo.
- **Nicholas Lisac (HackerNoon, Nov 17).** Clef-Flash router in RAG made retrieval worse. Negative independent result.
- **Others:** FlatkeyAI (OpenAI Decisions for ticket routing, Qiita), Liquid d1.2 launch, Advancing Analytics (ai_decide behaves like OpenJev), bamboo_nova proofreading plugin (Jev between linter and LLM), Tankariya FDA recall router (logistics demo), arXiv 2609.22753 edge admission control.
- **Thorsten Meyer deep dive (r1117/meyer.md):** only 2-3 uses live; relevance gate may be shadow; all self-reported; "every article" was wrong (78,889 of 1.1M+).

## Added Nov 18, 2026 (research r1118)

- **Microsoft Copilot / Cowork on Microsoft-Decision-1.1 (Nov 17, Ignite GA). USED Nov 18.** Production. Decision model chooses Copilot chat vs Cowork for each request "as accurately as a large language model, 2.2x faster and at 4.4x lower cost" (about 77% lower); in Cowork it powers Auto (reasoning effort per task). 4,000+ customers in about five weeks; early adopters Epic ("exploring": Emmie, Art, Penny), Equinor, Atos, Raiffeisen. No volumes, no baseline LLM named. Company report.
- **Workday / Sana + Jev (Oct 13 release; iTWire Oct 15; IT Leaders Nov 18).** Production. Jev picks the UI component (form, calendar, approval card) on every keystroke in about 300 ms; Sana agents do the work. Leave requests >80% faster is Sana as a whole, not Jev. Company report.
- **AWS Korea Laya (Nov 16).** Fine-tuned open decision model screens requests for Korean personal data before Bedrock; LLM writes training data. 398 unseen sentences: errors 53 -> 5 after two retrainings, 35-39 ms; Jev untrained 4 missed / 20 wrongly blocked; Haiku 5.5 7 / 1 at ~1,250 ms. LLM cheaper below 3.3M checks a month. Vendor test.
- **UPGRADE Inc. (Zenn, Nov 18).** Jev auto-routed 33/42 inquiries, Luna Decisions 15/42, both no errors (thresholds not portable); fixed-format LLM router most accurate (16/16) but 4-5x slower. Consultancy test, fictional data.
- **Vercel eve 1.0 (Nov 17).** Ambient mode: decision model screens each channel message before the LLM agent takes a turn. Vendor product, no numbers.
- **TechCrunch (Nov 17, Tim Fernholz).** >1 in 4 Vercel AI router requests went to decision models in October; OpenRouter >1.5B TypeSafe queries in a week. Market data.
- **Esri (Nov 16).** "Exploring" Jev and OpenAI Decisions to pick map layers and fields instead of embeddings. Not in production.
- **Ingenix Thalamus Decision (Nov 17).** RNA-seq decision model: 62.6% of decisions automated at 5% target error (6.3% realised). Vendor claim, no LLM coupling.
- **AWS ML blog (Nov 17).** "Code for rules, models for judgment": rule, then decision call, unsure escalates to right-sized model. Guidance.
- **Single Grain (Oct 14).** Jev sorts leads hold/route/recommend, fails closed at 0.55, human yes before bot acts. Scenario numbers only. Sales.
- **Community demos:** Ananmay Sharan pen sketches to UI components; Alginte CVE severity triage in Kafka Streams; jimbanks/ad-library-saver (Jev tags Meta ad cards: format, CTA, funnel stage; ad creative); gauravlahoti/Switchboard (IT service desk).
- **Lightpanda deep dive (r1118/deep.md):** coupling confirmed in code (12 yes/no page questions, threshold 0.5, chat model drives and calls Jev as a tool); "two thirds fewer wrong answers" compares input formats, not Jev vs LLM; no cost, no named users of the Jev feature.
- **kyotofin deep dive (r1118/deep.md):** pure replacement, no LLM in repo; org unidentified; cost is an estimate; ~97% cheaper per page, 0 wrong on 314 synthetic forms.

## Added Nov 19, 2026 (research r1119)

- **Channel3 (Oct 5, Evan Fenster). USED Nov 19.** Retail product catalog (tens of millions of products a day). Embedding search returns top 30 categories (Recall@30 >99%); Gemma 4 31B picked 81.9% right; Jev picking from the 30: 97.2% "at roughly the same cost" ($0.0005/product), ~85% fewer errors. Tree walk failed (youth bicycle -> motor vehicle); scoring all 6,000 categories 98.0% but ~2,000x cost. vs batched cheap open models, costs "nearly identical". Production not stated; no test size. Company report.
- **Workday / Sana deep dive (r1119/workday.md).** Subprocessor entry Oct 9 ("Intent classification; Confidence scoring"); Jev gets every design-system component, no hard-coded selection (The New Stack via RSS); Adaptive GM: Jev routes simple things in Decision Intelligence, cost "dropped pretty significantly". Leave-request figure (>80% or >90%) is Sana overall, method undisclosed; "255 components" is Jev's option limit, not Workday's.
- **Pulumi Delivery (Nov 18).** Agents ship infra changes; Jev risk score gates promotion (maximumRisk 0.1), risky ones wait for a person. Agents' share of operations 15% (Apr) -> 40%+ (Oct), not credited to Jev. Public preview. Company report.
- **Dialpad (arXiv 2611.22949, Nov 17).** 9 decision models vs 13 LLMs on contact-center tasks; Jev 97.1% at p>=0.9 vs 78.7% overall on intent; decision APIs $0.09-0.23 per 1,000 vs $0.29 GPT-6-Luna; recommend accept confident, send rest to stronger LLM. Offline, synthetic intents. Company research.
- **Sionic AI (Qiita, Nov 19).** decider-4b picks continue/end/transfer, gpt-6.1-sol writes; vs single LLM cost -42.7%, latency -17.8% on 6 cases x 10 runs. Company test.
- **Continua (Oct 2).** Lending: LLM drafts credit memo, Jev answers supports/contradicts/says_nothing per claim; ~1.34% of GPT's cost, 1.1 s vs 40-60 s, same false-positive rate. Internal tests. (Framing caution: decision model judging LLM output.)
- **Hostinger (Oct 7).** Phishing domains: Jev 88.5% vs Gemma 90.0%, 5.3x faster; support-chat product labels 79.3% vs GPT-5 mini 86.9%. Honest split; not deployed.
- **There There / Spatie (Sep 18/30).** Production helpdesk: Jev screens bounces/auto-replies/spam so the LLM doesn't summarize them; picks assignee, unclear leaves unchanged. 639 ms for three questions. No accuracy/cost.
- **AIMultiple router benchmark (Nov 18).** Jev as router 29.4% vs GPT-6 Luna alone 38.8% (sent 98.29% of calls to one model). Independent counter-evidence.
- **RENCI / NCATS Translator (Nov 18).** Jev drops unsupported text-mined edges: 110,469 of 336,369 (33%) for $38; precision ~0.93-0.97 vs Claude-made labels. Public research infrastructure.
- **ASPI (Nov 19).** Qwen-based decision models (incl. Clef) biased on CCP-sensitive topics in hiring/moderation tests. Independent risk result.
- **Disney Imagineering + AWS (Nov 18).** "Fast-decision models handle quick reactions, while larger models help weigh the bigger picture" in robotic characters. Prototype, no numbers.
- **Others:** Leonis Capital (659 YC companies, 7 s, $0.03), GC AI hackathon (Jev 89% F1 vs 57% regex on clauses), Housecat email labels, satoshi_yoneda mail gate (live), Eason Lai ICD-10 fine-tune (58.3% -> 98.8%, synthetic), Telnyx decision models (voice branching), Cloudflare Clairic open weights, KDnuggets Gemini Decision 1 spot check, Rayline ARC, riurretx arXiv screen-then-extract.

## Added Nov 20, 2026 (research r1120)

- **Unblocked (Sep 22, Morteza Milani).** Production. Jev (fan-out, 20 notes per request) replaced a cross-encoder at picking which saved notes the LLM agent sees "on every question, in production". On 292 production questions / 12,927 LLM-labelled pairs: precision 34.8% -> 46.4%, recall 63.8% -> 77.6%, silent-when-irrelevant 48.4% -> 59.4%; $1.87 -> $1.76 per 1,000 questions; p50 0.20 s -> 0.35 s. Per-pair Jev lost (-0.0333 nDCG@5). Tune threshold, not prompt. One workload. Company report.
- **pgEdge AI DBA Workbench (Nov 19).** Open-source beta (v2.0). Jev answers "Is this a real issue that requires attention?" for Postgres anomaly alerts (suppress at 0.5); LLM explains a verdict only on demand; reasoning model on failure, else fail-safe alert. 150 candidates from 30 days: Jev 89% agreement with stored (Haiku-made) decisions, ~US$0.04 vs ~US$1.93 per 1,000, ~200 ms vs ~3 s; never suppressed a stored alert; OpenAI Luna decisions 79%. Agreement, not accuracy; no named users. Company report + test.
- **Gen-AX (Zenn, Nov 20).** Contact center / FAQ (X-Ghost voice product). 4 decision models vs 4 LLMs checking FAQ answers: clear defects AUROC 0.977-0.995 for Jev/Decisions/Clef 27B, same as LLMs; Jev median 0.16 s, cost 1/3-1/25 of LLMs; all decision models missed >80% of subtle omissions; Jev gating cut fixing-LLM calls 20-40% (pass rate 0.927, 2 pt lower). Advice: Jev first pass, LLM for subtle checks. Public JaGov data. Company test.
- **Gen-AX X-Ghost search filter (Zenn, Oct 30).** Jev picks the FAQ or "no match" before the voice LLM reads it out; Jev-only filter beat the default LLM filter on recall and specificity (JaGov only). Category pick weaker than gpt-5.4-mini (0.57 vs 0.65 at 55 candidates) but 0.19 s vs 1.47 s, $0.07 vs $1.16 per 1,000. Company test.
- **Airbnb (Nov 3, Clay Gibson, Adel Elmalaha).** Production pricing/payment-policy classifier (thousands of calls/min, 200 ms budget): Jev "the most accurate off-the-shelf model we tested under 100ms", but fine-tuned Gemma4-E2B F1 0.563 -> 0.902 at 35 ms median and ~1% of frontier cost won; Jev cost quadruples with long prompt (no cached-input discount). Jev not deployed. Company test; counter-evidence.
- **Vercel (TechCrunch, Oct 16).** "using it to replace GPT-6 Luna for classifying harmful commands"; Jev reached 35% of paid AI Gateway teams in two weeks. One sentence, no numbers. Company report via press (primary source for the r1117 anecdote).
- **Snowflake Decision public preview (Nov 20).** AI_COMPLETE; choice/score/true-false with probabilities; $0.042 per million tokens, ~1.58 ms per row; no accuracy or customers. Vendor claim.
- **H2O.ai H2O-Lightning-4B (Zenn demo, Nov 19).** New open (Apache 2.0) text+image decision model on Qwen3.5-4B; order vs delivery-note matching 4/5 right, blank spec field passed as match. Fictional documents. Community demo.
- **Baige Online / 白鴿在線 (Nov 19).** Insurance: opens "AI風控決策大模型" by API to 3 property insurers for underwriting and claims risk control. No numbers; model class unverified. Partnership announcement.
- **We Build Databases (Oct 31).** Consultancy ran 21 TypeSafe cookbooks on 307 database-work examples; 0.31 s typical, $0.033 total. Fictional data. Consultancy test.
- **Vals AI RollerCoasterTycoonBench (Nov 19).** 9 decision models run a theme park 96 weeks; best 71/100 (Decider V1.3); chosen-option probability 37-48% regardless of score. Independent benchmark.
- **Community demos:** Moonbounce (own decision model checks coding-agent output via Cursor hooks, "Saves us money on LLM code reviews"); Dorbit PR Labeler (Jev labels PRs, skips GPU tests, $5/month); Patrick John Kelly on Gemini Decision 1 (800 scenarios: support routing ~100%, pushback 46%); andygrave jev-model-router (-84.9% simple, +235% hard tasks) and jevgrep (-31.8% to +14.9%); kokagex Jev-explore (41 vs 42 of 57 files, half the round trips); eliot5566 Paper Radar adds Gemini Decision 1; Gemcook Liquid d1 webcam expressions (~0.1 s); ninehills/x-ai-detect.


## Added Nov 21, 2026 (research r1121)

- **Procurement Mind at RTK (Sep 29, Alvar Laigna, Altos Engineering).** Public sector (Estonian below-threshold public purchases), proof of concept in early live use. Jev (jev-1.13.0) races the LLM planner on message routing (planner cancelled when Jev is confident), scores 12-16 retrieved passages, preselects a CPV code from ~25 candidates. Routing ~0.8 s vs ~7.5 s planner (planner was ~2 US cents per call); 60 decisions in 4-5 days, no errors or timeouts, < 1 US cent total; 11/11 confident routes agreed with planner. Live/shadow/off per decision, pinned version, pseudonymised text. Small, partly internal sample; no outcome metric. Company report.
- **Tabbit (智源社区 repost, Nov 21).** Browser agent / AI browser. Jev + Kimi K3: page-state accuracy 95.2% on 165 screenshots (= K3), 0.76 s vs 8.54 s median; click target 35/36 vs 36/36. But Jev-first cascade with K3 on low confidence: only 2 of 118 steps decided by Jev, no fewer K3 calls; planner+Jev-clicker variant made 0 clicks. Jev kept for verified narrow steps only. Small internal test. Company test; counter-evidence.
- **Examplary (Sep 29, Thomas Schoffelen).** Education / AI marking. 14,659 teacher-reviewed student answers: Jev exact agreement 62.0% (QWK 0.65) vs incumbent model 81.5% (QWK 0.83); ~3,000 ms -> 300 ms. Not adopted: no EU region, text only, 32k context limit, no reasoning/feedback text. Suggested for safeguarding flags instead. Company test; negative result.
- **WEEL (PR TIMES, Nov 11).** Japanese AI consultancy whitepaper (38 pages). 150 Japanese inquiries: Jev 94.0% correct department vs 91.3-94.7% for GPT-6 Luna / Gemini 3.1 Flash-Lite / Claude Haiku 4.5; unchanged answer across 3 sends 96.7% vs 73.3-86.7%. 45 fictional reviews: 28 auto-decided all correct, human review down to 17 (~60% fewer); injected "no reply needed" emails sent to humans, not misjudged. Assumed/fictional data. Consultancy test.
- **Givery / ギブリー (PR TIMES, Nov 3).** Security operations (Japan). "Givery Active Cyber Defense AI": Jev judges email threat category and score; RAG over 10 years of public security info + generative AI explains; rule-based detection continues if AI is unavailable; email bodies not stored. No accuracy or volume figures. Product launch (company report).
- **Vals AI, independent evaluation of Jev (Oct 6, Connor Frank).** 400 SEC-filing claim-verification items: Jev 0.975 at $0.02 per 1,000 cases, tied with GPT-6 Astra / GPT-6.1 Sol / GPT-6 Luna (about 1/500 of Astra's cost); last of 12 on a preregistered LegalBench slice; 1% error budget: automated 95% at 1.6% error (exceeded). Independent result.
- **Denney & DiGiuseppe, political-science replications (arXiv 2610.06625, Oct 5).** Seven published studies: Jev matches or comes close to LLMs; "no cost advantage over GPT-6 Luna at OpenAI's batch prices"; calibration better than Luna's token probabilities but not consistently better than Qwen3.8-27B. Independent result.
- **Baseten / Base Labs bison-1 and groundhog-1 (Nov 20).** Open-weight Gemma 4-based decision models (31B dense, 26B MoE), 131,072-token context, text + images; bison-1 76 on AA Decision Index v2.1 (1st of 19, Brier 0.14); $0.10 and $0.035 per million tokens; groundhog-1 unscored. No customers. Vendor claim.
- **Community demos:** koji0705 Liquid d1-3B LoRA on 77-class inquiries (83.0% -> 88.0%) and d1-2B on Mac (388-434 ms); snaga Obsidian Smart Tagging (Jev tags in ~150-200 ms, Gemini only for unknown domains); yoshi47 YouTube game-video blocker via Cloudflare Worker; saharh6683 AgriTech leaf test, Jev vs Gemini Decision 1 ("neither is ready to run unsupervised in production"); Ru-Jev maintainer's four evaluation bugs (90.3% validation leakage); Kudos AI group-chat roasts; zodwick failed Jev router via yes/no probes; Copilot Studio workflow Classify node defaults to Microsoft's decision model (Ignite BRK267, per tadanok).

## Added Nov 22, 2026 (research r1122)

- **Strala x TypeSafe AI (Nov 20 LinkedIn/X; JevMade Nov 21).** Insurance claims (San Francisco AI-native TPA; "9 of the top 25 carriers", "40+ enterprise customers"). Strala "uses Jev to find dependencies between individual parts of the claim lifecycle, identify bottlenecks and test which product improvements could speed up claims and lower costs"; partnership made official, "more insurance challenges" to follow. TypeSafe claims "the 9s of reliability" (undefined). No metrics, no LLM coupling described, analytical rather than per-claim decisions; Strala's published auto-glass results (75% first-contact resolution) do not mention Jev. Company report (partnership announcement); thin.
- **David J Knudson, three decision APIs at a 0.9 threshold (Towards AI, Nov 21).** Pre-registered test, 300 SNLI pairs with five annotators each, 3,600 calls. At 0.9: Jev promised ≤1.7% wrong and was 17.4% wrong against the five annotators (8.5% against the majority label); Gemini Decisions 4.7% -> 17.1% (8.7%); OpenAI Decisions (gpt-6-luna) 1.8% -> 36.7% (30.1%). Majority-label accuracy: Jev 82.6%, Gemini 81.6%, OpenAI 63.7%, Claude Sonnet 5.5 88.8%. Higher thresholds always meant fewer errors; Jev's top choice flipped on 1.3% of pairs across reruns. Independent result.
- **Raindrop, "A practical guide to choosing decision models" (Afika Nyati, Nov 18; amplified by TypeSafe's CEO Nov 21).** 11 decision models on 1,005 questions: GLiDE v1.2 94.9%, Jev 88.8% (3rd), Microsoft Decision-1 84.3%; LLM baselines 99.4%. On 214 binary items Jev had the fewest misses (3 vs GLiDE's 6) but more false alarms (5 vs 1). Hosted APIs: Jev 219 ms median, $0.028 per 1,000 requests, against Astra's 3,217 ms and $7.319. Raindrop weighs misses because its "systems frequently judge whether suspicious agent behavior should be flagged for human review"; no adoption stated. Independent result (company-run benchmark).
- **Claim Technology, "TypeSafe AI Is Having a Moment. But Is It Safe Enough for Insurance?" (Michael Lewis, Oct 27).** UK claims-software vendor's critique: the zero-hallucination claim covers the output form, "not establishing that the choice itself is correct"; coverage questions differ from claim determinations. Opinion, no test. Vendor commentary (interested party).
- **Agnes AI Labs, Agnes Harness + Agnes Sys1.0 (量子位 via 智源社区, Nov 21).** 9B decision model (System 1) picks the next tool, wait/act and whether to call the LLM (System 2). Simulated household-leak task: 0.53 s vs 7.6 s for the LLM; luggage-room test, 100 decisions: about $0.000091 vs $0.00247 per call; simulated robot dog: task time 32.9% shorter. Simulations only, no customers. Vendor claim.
- **Frigade, "Jev Plays Pokémon Red" (Christian Mathiesen, CTO; stream Sep 25–26, re-reported Nov 22).** Harness reads game RAM and lists legal options with facts; Jev picks every menu, battle and route choice; A* pathfinding handles movement. 37h 40m, 16,150 decisions, ~39.2M input tokens, ~$1.65 total, ~0.4 s median per decision. Raw button-press control failed ("Jev couldn't leave Pallet Town"). Community demo (game, not business).
- **Cadence Maestro AI Model Portfolio (Nov 21).** EDA / chip design: "domain-specialised large language models (LLMs), trained decision models and self-improving agent skills"; up to 30% better quality of results and up to 5X token efficiency (not decision-model-specific). Decision models' role not described. Vendor launch; thin.
- **Community demos:** ulusage (Qiita) Jev writing Japanese replies one character at a time: 0.211 s to first character but 7.955 s to finish, against 0.739-0.822 s for generative LLMs; explicit target-ID questions 96/96 vs 64/96 for direct replies (synthetic data). loadline (dev.to): Gemini writes a training-review avatar's lines, Jev checks them, code makes numeric judgments. webmaster-ramos multilingual moderation benchmark: Jev 94.0% on 520 comments vs Gemini Flash-Lite 95.4%, ~250 ms p50, ~$0.05 per 1,000 (maker-reported). New onlyoasis/GitHub projects: orca-fairway (shadow-mode agent routing, confidence ≥0.6), earshot (smart-glasses voice menu, ≥0.7), focuslock, account-state-check, NewJev, firstlook (complaint routing, unsure to LLM), jev-migration-analyzer, prompt-grader, Gemini 4 NYC Hackathon Decisions API apps; TypeSafe official smart-home demo (vendor).

## Added Nov 23, 2026 (research r1123)

- **EarthLink Network, promptflow confidential-data filter and model-tier routing (Qiita/Zenn, Nov 23).** SaaS data protection and LLM routing (Japan). Own regex masks five pattern-shaped secret types first; Jev sees only the masked text and adds context-dependent secrets, and picks the L0–L3 model tier; LLM tiers write the answer. On 120 synthetic Japanese items × 3 runs (4,320 calls, ~$0.31): confidential recall 0.25 (regex only) -> 0.95 with jev-preview (OpenAI Decisions API 0.92, gpt-5.4-mini 1.00 at over 10x the cost); tier exact match 0.25 -> 1.00; jev-preview median 146 ms, $1.1–1.4/month at 2,000 decisions a day; answer flips 1/80 vs 14/80 for gpt-5.4-nano; Decisions API returned 2 empty HTTP 200s in 720. Shipped to production in shadow mode only (logs Jev's answer, 3 s timeout, $2/month cap; switch-over after 5,000 decisions and approval). Company test + company report (shadow production); synthetic data.
- **Sai Vamshi Atukuri, "System-1 Orchestration for Enterprise Conversational Agents: Typed Decisions Beside the LLM on τ²-Bench Airline" (preprint; repo Nov 22).** Airline customer-service agent. One Jev call per customer turn, beside the LLM, decides whether a tool is needed, which reservation, whether flight status matters, whether the customer confirmed a write, and flight-search route and date; code issues tool calls and checks writes against policy. 50 tasks × 4 trials, three agent models: code issued 77–84% of tool calls, pass^4 +10.7 points on average, policy-forbidden writes 43 -> 10; Jev $0.0006–0.0009 per conversation. Independent result (benchmark, simulated customer).
- **dagap, recalibench (GitHub, Nov 22).** Claims and incident triage calibration on public data (OSHA, workers' comp). Jev 1.14 on 3,000-case tasks, 600 held-out: workers'-comp "costliest 10%" ECE 0.117 -> 0.005 after calibration; OSHA amputation 0.034 -> 0.004; at a 95% threshold auto-handled share 81% -> 94% at 99% accuracy; Dirichlet calibrator lifted 7-way accuracy 89.8% -> 92.6%; a calibrator reused across tasks was five times worse (0.025 vs 0.005). Independent result.
- **杉数科技 (Shanshu / Cardinal Operations) on Jev (钛媒体, Nov 23).** Energy, aviation and logistics optimization (China). Internal evaluation: Jev-type models "可以成为复杂业务流程中的判别组件，却无法单独替代数学规划引擎" [can be a discriminator component in complex processes, but cannot alone replace a mathematical-programming engine] for unit commitment or cross-region power clearing; generative LLMs "顾此失彼" [fix one constraint, break another] when patching plans. No numbers. Company test (reported in a profile).
- **"AI大模型应用实践", four scenarios × five models × three difficulty levels (53AI, Nov 23).** Ticket triage, evidence checking, tool selection, memory updates; 600 AI-generated Chinese cases. Jev and DeepSeek Flash both above 95%; Alibaba decision-model preview 81.3%; Qwen3.5-0.8B fine-tune 72.5%; 16 Jev call errors; local 0.8B model 245 ms median (579 ms on tool selection); open sub-1B decision models judged not ready to go live. Independent result (community team); synthetic.
- **Perplexity Monitor API (launched Nov 16; The Decoder Nov 22).** Web monitoring for agents. Perplexity's own decision model (Decider) checks each result for relevance, source credibility, novelty and timeliness against a natural-language goal, and sends a webhook with a confidence score only if every per-check threshold is met. Vendor-reported: 63 fresh, relevant pages in the first 8 hours across 60 topics, against 20 for Firecrawl, 15 for Exa, 10 each for Parallel Core and Lite; $1 per 1,000 runs. Vendor claim.
- **asyoroa, "Jev を試してみたけど、結局入れなかった話" (Qiita, Nov 23).** Quote-to-master matching in a hobby app. Asked Jev small per-candidate questions with code IF-statements deciding; Jev and gpt-4o were about equally accurate, Jev faster, cheaper and more stable, gpt-4o "0.9" even when wrong; not adopted because "今の規模では差が効かない" [at this scale the difference doesn't matter]. Community demo (non-adoption).
- **Community demos:** Alinme-Co ComplaintTriage (pharma complaint triage tutorial; 40 synthetic complaints, Jev 1.14 100% primary category, 12/12 urgent recall, $0.052 per 1,000; rules and Jev each caught 11/12, together 12/12; QA reviewer confirms every result). whk-jev-analysis (Jev 1.14 legibility checks on tire-sidewall OCR panoramas, 824 items: exact P 0.36 / R 0.95, tolerant P 0.70 / R 0.83 / Acc 0.96, single-character items Acc 0.067). jev-position-audit (first slot +0.127 on identical copies; order reversal changes 47.5% of decisions below 0.6 confidence, 0.1% at ≥0.9). New jevmade pages: mani-aiml jev-demos (Jev-first agent 1.7x faster, 5.8x cheaper than Claude alone on 8 tasks; 106/300 prompt-injection attacks passed, 1 with narrow wording plus a detector question), jev-vs-open-decision-models (logistic regression on a few hundred to a few thousand labels beats every zero-shot system), arxiv-jev-digest, shipit-gate, Routing OpenCode Tasks with Jev, research_desk, jev-msw, Jev-is-odd, jev-eight-ball. Unverified: Sthānika "Sieve Reaches 20 Enterprises … Eyes Financial Services Market" (BW Disrupt, Nov 23; page blocked).

## Added Nov 24, 2026 (research r1124)

- **Rehab for JAPAN, "0.3秒で答えるAIは、暗算でつまずく ― Jev・OpenAI・Geminiの判断APIを165問で比べた" (Zenn, Nov 24).** Care-record and inquiry routing, rule checks (Japan, care tech). CTO's technical verification before deciding whether to adopt decision APIs; Claude Code wrote the 165 questions on 51 fictional care/inquiry documents, called the APIs and ran the statistics; Jev 1.14, OpenAI Decisions (gpt-6-luna) and Gemini Decision 1 answered. Overall accuracy Jev and OpenAI 78.2%, Gemini 87.3%; reading and inquiry routing above 95% for all three with no difference; calculation/rule questions Gemini 80.0%, Jev 65.3%, OpenAI 63.2% (52 of 54 split questions); mean latency 148 / 296 / 317 ms; all 63 Jev answers at ≥0.9 correct; OpenAI said "OK to give" at 99% on a medication-interval violation; ECE 0.069 / 0.062 / 0.060. Planned design: compute in code first, chain dependent answers in code, keep a human check on medication even above 0.9. Company test (synthetic data); not adopted yet.
- **EliseAI, Jev photo mode for appliance serial-plate retakes (EliseAI on X, Nov 12; TypeSafe–EliseAI a16z panel announced Nov 23).** Property-maintenance field service (US rental housing). In the Maintenance App, Jev answers two readability questions in one call; a retake is requested only if both scores are ≤0.60; OCR and field assignment are separate. On 140 human-labelled training photos: ROC-AUC Jev 0.9952, Sol 6.1 0.9989, Opus 0.9951; median check 0.094 s vs 2.83 s and 2.99 s; estimated cost per 100 photos $0.013 vs $0.65 and $1.68; at 0.60 Jev caught 32/35 unreadable photos with 2/105 false retakes, Sol and Opus 35/35 with 10 each (Sol at 0.10: 35/35 with 3). Company test (training set, experimental photo mode, not held out); no production rollout stated.
- **RVC, "Labeling remote jobs: Jev against Claude Haiku 5.5" (Eventum.ai preview; data repo Nov 24).** Job-board posting labels (remote work). Jev 1.14 with RVC's rules in the option definitions labels every posting worldwide-remote / remote-in-country / hybrid / on-site, against Claude Haiku 5.5, RVC's production model at the time; Opus 5.5 made the reference labels. On 200 postings: Jev 97.1% vs Haiku with reasoning 94.5% (called a tie), 0.18 s vs 9.0 s (50x faster), $0.23 vs $1.32 per 1,000 (6x cheaper), 98% vs 91–92% same answer across runs; all 73 Jev answers above 99% confidence right. A first generic question set scored 76% on RVC's check set and RVC went back to the LLM; adding RVC's 16 edge-case rules lifted it to 90% (test set 88.6% -> 97.1%). Company test; preview page not yet approved by the tester, production switch unconfirmed.
- **AWS, Strands Decider v2 (Strands blog, Nov 23).** Agent evaluation and model routing. Decider v2 powers custom evaluators in Amazon Bedrock AgentCore Evaluations, screening every interaction and passing a case to an LLM evaluator only when it flags an unsupported claim or is uncertain; as a router between Claude Haiku 5.5 and Sonnet 5.5 it solved 94% as many tasks as Sonnet alone at 44% of the cost (11.7 more tasks per 100 than a random split); routing half of Llama-2-13B's least-trusted answers to Llama-2-70B recovered 94–99% of the larger model's gain vs 50% for a random half; v2 31B six-benchmark average 82.1 (v1 70.0), ECE 0.027 (v1 0.062). Used only internally so far. Vendor claim + company report (the Amazon ticketing figures are an earlier, already-used case).
- **Bineric AI, Zuse decision models (Cybernews Nov 23; All About Security Nov 24; arXiv 2611.06238).** Banking customer-service routing in European languages (Norway). Zuse routes and flags messages; a language model still writes answers and summaries. Vendor test on MINDS-14 bank calls and CFPB complaints vs Claude Sonnet 5.5: short calls Zuse 9B 93% at $16 per million decisions vs Claude 95.6% at $1,322; longer complaints Zuse 9B 72.5% ($49), 27B 78.5% ($304), Claude 80.4% ($2,046); at a 90% threshold Zuse 9B covered about four in five calls at 98.9% accuracy; 405 vs 940 input tokens per complaint. On English public suites behind Jev and Kev. Vendor claim.
- **John Snow Labs, Medical Decision Models (press release, Nov 23).** Clinical document review, including coding and prior authorization, cohort identification, adverse drug events and de-identification QA. Typed answers with probabilities inside the customer's own environment; low-confidence cases routed to human review; generative models kept for summarisation and drafting. Medical DM Small 0.917 composite across nine clinical task areas (0.958 cohort identification), Nano 0.901 (0.972 adverse drug events); Small ~40 ms per note, one million notes for $13.00–15.60 in GPU compute, Nano $7.85–9.42; PHI Guard v0.7 0.986 PR-AUC, one million notes in ~1.8 hours on one CPU thread. No customer named. Vendor claim.
- **abe_masanori, "Snowflake Decision を X データで試してみた（Jevとの比較あり）" (Qiita, Nov 23).** Post classification in a data warehouse. One yes/no question (is the post about a DBMS product?) via Snowflake `AI_COMPLETE(model => 'snowflake-decision')` and Jev: run time 57.8 s vs 11.7 s; input tokens 527,160 vs 1,158,233; cost $0.0221 vs $0.0486; Jev processed 1,774 posts at 151.6 per second; scores correlate (Pearson 0.847, Spearman 0.561); Snowflake Decision's 50/50 point sat near 0.70–0.75 on ~150 labelled posts, and on sampled disagreements Jev was mostly right. Community demo.
- **lensmith-ai, jev-credit-proxy-audit (GitHub, Oct 1).** Lending (synthetic). Jev 1.13 chooses APPROVE / MANUAL_REVIEW / DENY for 1,000 synthetic applicants with financial fields held fixed; 37,800 calls for $0.78. Adding a ZIP code moved P(APPROVE) by about 1 pp (meaningless field 1.2 pp, DTI ±20 points 13.3 pp, noise floor 0.31 pp); demographic contrast +0.02 pp; an "ignore geography" instruction halved shifts from extra fields (ZIPs 0.97 -> 0.49 pp). Says nothing about credit-risk accuracy or any lender. Independent result (preregistered).
- **Birch, "Jev guide for advertisers" (bir.ch, Oct 8), with named practitioner runs.** Ad creative and paid media. Gloria Pu: 4,367 Meta ads from 38 AI companies tagged by format in 39 seconds for $0.27, then checked for survival; Joshua G. (acquisition, Function Health): 1,000 live ads from 52 brands in under a minute for under $0.06; Alex G.: 29,919 judgments on 112 live Meta ads, 80% of judgeable ads (37 of 46) land on a page that drops the ad's promise, five pointed at a 404; Caleb Kruse: a coding agent turned two years of his account decisions into criteria Jev applies to score ad sets for scaling; counter-test Fedor Kovalev: Jev missed 40% of 83 contacts his reference model marked worth contacting. Community demos (author-reported, not reproduced).
- **Community demos and tests:** AutoPasha jev-inbox-triage (Russian agency; Jev via Polza.ai sorts requests into sales / support / other / clarify; 40/40 in each of three runs, 0.84 rubles total, about 6.97 rubles per 1,000 short messages; synthetic). ReachMind gemini-decisions-api-vs-llm (fictional Tokyo supplier inbox of emails, photos, recordings and PDFs; Gemini Decision 1 3–7x cheaper and about twice as fast as Gemini 3.5 Flash-Lite but not more accurate; emails $0.08 vs $0.39 per 1,000 items). Neuphonic NeuDecide (43 MB audio-to-tool-call model; 97.0% tool selection on Fluent Speech Commands vs 90.1% for a Parakeet + Needle cascade; 46–206 ms on one CPU thread; vendor claim). kamogashira Kiro Update Judge (Strands Decider 2B assigns attention, importance and category to Kiro updates). danvega jev-comment-moderation (Spring AI 2.1 Decision API; Jev answers spam / type / tone, plain Java decides publish / hold / reject). superjammy JevExperiment (Jev triages easy vs tricky customer letters before Claude). 35b-jev (Jev-class judge reranking Codex CLI attempts, +11.1 pt on 24 Terminal-Bench 2 tasks). jev-harness-rsi (27B Jev decision head selects AppWorld actions). Poisson Labs "The same request twice" (near-cut flips 159/858 at 0.50, 48/900 at 0.90 while action rates moved a point or two). Novyn looped-decider-0.9 (210/231 public JevBench vs Jev 1.14 209/231). Follow-up: Atukuri's τ²-Bench preprint now has a Zenodo DOI (10.5281/zenodo.24501211); no follow-up on EarthLink Network's promptflow post.

## Added Nov 25, 2026 (research r1125)

- **Rust Foundation, "Needles, Haystacks, and Numbers Between 0 and 1" (Rust Foundation blog, Nov 23; HN Nov 25).** Software supply-chain security (malicious-package screening on crates.io). A decision model (not named) scores every newly published crate 0.0–1.0 for active maliciousness; anything over the threshold goes to a crates.io team member or the Foundation's security initiative for review, and the normal takedown process follows; no automated actions; frontier LLMs ruled out as too costly for the firehose. After a ~1,000-crate pilot, 135,548 crate files published Nov 11–21 were scanned: at ≥0.35, 332 flagged with 4 true and 240 false positives; at ≥0.7, 15 flagged with 4 true and 6 false; at ≥0.9, 4 flagged, all true. Threshold set at 0.7 or above; the model over-scores crates with embedded non-source data; false negatives to be assessed in January; scanning to go back to Nov 1 and continue until at least Dec 31. Company report (live experiment; model and cost not disclosed).
- **Judgment Labs, "Long-Horizon Trajectories, Small Questions: Evaluating Agents with System One Models" (blog, Nov 23; X and jevmade, Nov 24) and "Eval Optimizer" (Nov 19).** Agent evaluation and monitoring. An LLM agent writes preprocessing code that extracts the evidence a rubric needs from each trajectory (median 117K tokens down to under 500), Jev answers the eval question, and the eval falls back to an agent judge when the script fails, the evidence is too large or Jev's confidence is below 0.5. On 1,536 SWE-chat evals (Opus 5.5 labels): agreement Jev 82.5% vs GPT-6 Luna on the full trajectory 79.8% (Luna on the extract 81.4%); cost per 1,000 evals $0.04 vs $21.76 ($0.11); median latency 0.15 s vs 6.9 s (1.7 s), about 600x cheaper and 47x faster, with most savings from preprocessing. On 87 trajectories from a customer's analytics agent (human-verified labels): Jev on the opening question 86.2% at $0.05 per 1,000 evals and 123 ms, same agreement as the agent judge ($0.74, 15.0 s) and above the full-trajectory LLM judge (83.8%, $33.70). In production "up to 80%" lower eval cost; one customer about $0.0016 per eval vs an estimated $0.045–0.075 for an LLM judge (30–50x). Company report (reviewed by TypeSafe; customers unnamed).
- **U-ZERO, "jev の精度は「問いの書き方」で変わる。Sonnet との比較で見る使いこなしのポイント" (Zenn, Nov 25).** Workplace feedback-message quality and commit-history triage (Japan, HR tech). Jev 1.14 and Claude Sonnet 5 score whether praise messages contain good and bad elements; ambiguous answers (0.3–0.7) are meant to go to a person or Sonnet; Claude writes summaries. At a 0.5 cutoff accuracy jev 0.74–0.97 vs Sonnet 0.89–1.00; at 0.7 jev 0.89–1.00 vs Sonnet 0.87–1.00; AUC jev 0.86–1.00 vs 0.91–1.00; 0.3–0.7 band jev 3–26% vs Sonnet 0–18%; jev about 0.2 s per call vs Sonnet about 3 s for 21 questions; input price about 1/50 of Sonnet. Rewording one criterion cut the error distance from 0.59 to 0.08 (Sonnet 0.56 to 0.07). Applied to honojs/hono: 2,315 commits judged for $0.26 in about a minute; re-ask difference 0.015. Company test (small author-labelled sets).
- **iPresence (intern), "判断モデル Clef を Jetson で動かし、一言メモからタスクの優先順位を決めるツールを作った" (Qiita, Nov 25).** Task prioritisation on an edge GPU (Japan). Clef-flash 9B on a Jetson AGX Orin (or Cloudflare Workers AI Clef) estimates category, importance, urgency, deadline and effort with probabilities from a one-line note; code computes priority from the probability distributions and asks the user one question only when its answer would move the task about 1.5 places or more; no LLM. About 0.7 s per Clef call, about 2 s per task (two calls); Clef 27B (about 54 GB of weights) did not fit the 64 GB device. Community demo (internship project, no accuracy data).
- **Larridin, "The Classifier Hiding in Your LLM Bill: What Our CTO Learned Testing Jev" (blog, Nov 13; CTO Ameya Kanitkar's LinkedIn post).** AI-adoption analytics (scoring agent sessions for AI fluency). Larridin scores sessions on dimensions such as context management, prompt clarity and agent steering, today mostly with LLMs; Jev answers all dimensions in parallel in one call. In a 24-hour test on an early eval set, close to 99% accuracy at roughly 1/100th the cost of the current LLM approach; the CTO would wait for clearer data-handling documentation before sensitive workloads (TypeSafe has since listed SOC 2 Type II). Company test (no set size or baseline model given).
- **Community demos and tests:** Sorsix intent-tests (plain-English Playwright UI tests where a decision model picks the element or answers yes/no per step and the step fails below threshold; demo clinic check-in; no numbers). Tripwire (Jev pre-screens every agent tool call for destructive / off-task actions; Claude only when Jev is unsure). atoyangeor jev-rubric-judge (InFoBench: Jev first, expert on the rest, expert cost $117 vs $464, 2.0 vs 7.9 hours, 94.9% vs 93.3% correct). Yupol02 jevclaude (Claude plans an Android flow once, Jev makes per-step calls: 47 s and about $0.0008 vs 90 s and about $0.28 for plain Claude Code). phonebench (real-iPhone control: Gemini Decision 1 82%, Jev 1.14 71%, Clef Omni 46%; Jev about 220 ms vs Gemini 880 ms per decision). CitruzAI Indic smoke test (en/hi/ta sentiment and routing across Jev, Microsoft Decision 1.1, Perplexity deciders, Baseten bison-1/groundhog-1 and Sarvam Prism). rfq-desk (Chinese B2B RFQ inbox: Jev sorts new RFQ / revision / non-RFQ / suspicious; confidence below 0.8 or top-two gap below 0.2 goes to a person). DeciderModelRouter (Bedrock gateway; Decider 47/87, Liquid 58/87, H2O 57/87 end-to-end acceptance). jagreehal bank-fee support demo (Jev judges, TypeScript decides, an LLM drafts; Jev 119–291 ms per call, $0.000034 per message). Kiran Karkera (GLiNER2.5-Decide makes 8 classification decisions to build SQL, escalating to an LLM). u1and0 (Ollama d3:2b emergency-number choice in 0.3 s). NetworkChuck video (Oct 27 review: Jev for comment moderation, model routing and a live teleprompter; led OpenAI Decisions and local models on 20 bot and 107 fan comments). Vendor claim: Conqueror "Jev for SEO" (no data; Conqueror's pages do not mention Jev). Follow-ups: no change on EliseAI, Rehab for JAPAN or RVC.

## Added Nov 26, 2026 (research r1126)

- **Tencent (Venus algorithm team with QQ Music), "JEV决策模型落地QQ音乐实践：把决策延迟打到25ms" (腾讯云开发者 [Tencent Cloud Developer]; 53AI repost and 智东西 report, Nov 26).** Music streaming conversational assistant (routing + intent, China). An in-house 9B decision model post-trained in the JEV paradigm on a Qwen3.5-series base answers routing and intent in one forward pass from structured state (preference slots, current track, dialogue history, query) and is deployed in production; LLMs stay off the request path, cleaning training data (a 27B teacher relabels, GPT-6-Astra cross-checks, people arbitrate disagreements). Off-the-shelf decision models fell short: a 27B JEV model reached joint accuracy 0.43, and TypeSafe's Jev API was "not enough to go live". About 35–40% of the suspicious samples turned out to be mislabelled; about ten thousand cleaned samples were used. On a cleaned test set of a few hundred real samples the delivered 9B model raised joint accuracy from 0.38 to 0.78 (question-level accuracy +24.9 points, option-swap flip rate 6.5% → 1.0%) and beat jev-1.14.0 by 18.4 points (question-level) and 32.2 points (joint), on rules the public API never saw. FP8 equals BF16 at 0.926 accuracy and fits one L20; 9B, 4B and 2B are within 0.5 points; 2B p50 latency 25 ms. Company report (secondhand copies of a WeChat post; no traffic, cost or user metric).
- **MediaCivic (Charlie Krueger), "One Small Question Before Every Big Answer" and Technical Companion (GitHub milo-M4/jev-case-study, Nov 25; white paper dated Nov 22).** Agent-fleet model routing and safety gating (household and small business). Before any LLM runs, Jev answers two questions per request (which of six capability tiers, and whether it is security-critical); policy can only raise the choice (security ≥ 0.50 forces the expert tier, confidence below 0.60 escalates one tier), and local small models or a cloud frontier model do the work. Oct 13–Nov 22: 18,416 requests judged across two fleets for about $2.79 at list price (TypeSafe usage export, within 3% of the router log); median/p90 latency 195/270 ms; security flag 7,266 times (41.9%); 64% of calls escalated for low confidence; about a quarter of the busiest week's 4,234 tasks served locally; 25 of 17,380 calls failed. A looping agent on Oct 30 escalated 400 cloud requests ($6.39) and falsely reported "local model only". No savings claimed. Company report (independent operator, own production logs; not reviewed by TypeSafe).
- **Community demos and tests:** sarvar_04 refund-tool gate for an AWS hackathon (Strands Decider 2B on 16 refund cases: 7 of 11 bad requests stopped vs 9 of 11 for a Nova Pro judge, injection scored allow at 0.95, 0 of 5 legitimate blocked; on CPU mean 9.6 s vs 0.60 s; LLM judge cheaper below about 0.3M calls a month). rustam_kolumbayev batch build (frontier model writes, Jev checks each claim and flags added facts; $0.42 of Jev checks for 4,077 combinations). Sonya Supposedly's four creative web apps (Jev picks zine content, quotes and images; Kimi writes while Jev decides in a startup-cleaning pipeline). Talira (software search for agents; Jev filters and reranks; beta). cobusgreyling decision-model cookbook (support desk, 8 questions per call, 10/10 actions on a 10-message desk check). jev-world-map (193/193 countries in one call for $0.0018). jev-guard and src-guard-jev (Jev gates risky Bash commands / pentest egress). msk-report-finder (gemini-decision-1 ranks 671 radiology report templates). Datamuta (Jev picks ambiguous Postgres field mappings; vague meanings at p 0.77 go to review). Independent-of-vendor benchmark: donttrustme.ai PRISM v4 vs Jev on Bayesian arithmetic (Jev 0/50 exact, 55/100 wrong releases; competitor-run). Vendor claim: Nace AI Drex Max v1.2 (71.1 Decision Index, $0.04 per million tokens; finance uses listed, no customer). Follow-ups: Workday announced the Sana / Workday Home rollout on Jev in Korea (Nov 26; covered); pgEdge restated (covered); no follow-up seen on U-ZERO, Larridin or the Rust Foundation.

## Added Nov 27, 2026 (research r1127)

- **スマサテ株式会社 (Sumasate), "類似事例の並べ替えを OpenAI Decisions API に任せてみた：店舗・事務所の賃料査定での実験" (Zenn, Nov 27).** Real estate: rent appraisal for shops and offices (Japan). The current hand-built similarity score retrieves 30 nearby buildings. The OpenAI Decisions API (gpt-6-luna, one 0–4 score question per candidate) reranks them, in some runs with GSI aerial photos, maps or Mapillary street photos. Code averages the top 3 rents. There is no generative LLM in the loop. Results: 7,366 requests and 187,072 questions for about $11.7, 0 refusals, median 0.41–0.48 s (1.2–3.6 s with images), about 1,100 targets. Appraisal accuracy did not improve. For shops the median error moved −0.6 to −0.9 pt (not significant). For offices it worsened by 2.1–2.5 pt. An oracle ordering would have cut error by about 24 pt (shops) and 16 pt (offices), and the model captured almost none of that. The aerial and map signal was mostly distance, while street photos carried real signal (0.045–0.056 partial correlation). Not adopted; next they will use an LLM to read listing text for filters. Published case (company test on own data; negative result).
- **Kult, "The Blueprint: How Kult built a gaming companion that actually knows your game" (Google Cloud Blog, Nov 19; Korean edition Nov 27).** Consumer gaming companion (London). Gemini Flash runs every voice turn and writes grounded answers. The lightest Flash tier builds per-game knowledge bases, and top Gemini models do heavy reasoning once per game. Jev answers the routine judgments (which game, whether a lookup is needed, whether the answer covered the point): "Confident cases are settled in a fraction of a second at a fraction of the cost, and uncertain ones escalate to a larger Gemini model." It covers 100+ games and is in alpha with first players. No Jev metrics. Notable because Google's own customer series names TypeSafe's Jev, not Gemini Decisions. Published case (architecture only).
- **Fuseforks / Outcasts, "「別のモデルに検証させれば安心」は間違いだった：2,563ターンのマルチエージェントのログを数えてみた" (Qiita, Nov 27).** Multi-agent desktop app with LLM agents from several vendors (Meta, Google, Anthropic, OpenAI, xAI, DeepSeek). Before tool results reach the agents, Jev drops irrelevant paragraphs, and agents can read them back with an `omitted` tool. Over Aug 9–Nov 27 (2,563 turns, 11,045 tool calls), Jev ran 1,031 times and pruned 202 (19.6%; the rest were skipped by rules). Pruned text fell 61.4% (3.52M to 1.36M characters) for about 10M Jev tokens, roughly $0.42. Agents read back 7.0% of dropped text overall: gemini-4-hydrogen 40.4%, gemini-4-argon direct 21.3%, Claude 3.5%, GPT 1.2%. The author says the logs cannot show who was right. Community demo (one user's real logs).
- **Smart Mobile House, "Clinical Trial Decision Lab" (GitHub, locked run Nov 25; Show HN Nov 27).** Healthcare evidence work (systematic-review screening). Predicting the published include/exclude decision for 1,210 papers from 79 reviews, given title and abstract. Balanced accuracy: GPT-6 Luna 62.9%, Bespoke Nimble 4.1 61.2%, Perplexity Decider 1.3 60.9%, Gemini Decision 1 60.7%, XGBoost 60.4%, Claude Haiku 5.5 59.9%, logistic regression 54.8%. Decider cost $0.0134 per 1,000 papers (17.6% of Luna) and repeated 99.3% of its answers. Acting only on Decider's confident answers was right on 65/91 exclusions and 151/201 inclusions ("not reliable enough to act alone"). Four of five hosted systems had a worse Brier score than always saying 50%. Pre-registered; a correction rerun left the verdicts unchanged. Independent result.
- **ehutt, "When are decision models confidently wrong?" (GitHub, runs Nov 26).** Judge tasks (agent and eval quality). Jev 1.14 vs OpenAI Decisions (gpt-6-luna) on 2,380 questions from ProofWriter, JudgeBench and HaluBench. Accuracy: Jev 90.6% / 77.9% / 78.3% vs Luna 65.7% / 63.5% / 77.2%. Wrong answers in each model's own top confidence quartile: Luna 17–20% vs Jev 0% and 3.9%. ECE 0.02 vs 0.17. Luna picked the first of two answers 74% of the time. Opus 5.5 reference: 99.3% / 96.1% / 90.1%. This matters for any threshold-then-escalate design. Independent result.
- **Alyasska, "Drex teardown" finance mini-benchmark (GitHub, Nov 27).** Finance operations. Drex Max, Drex for Finance, Jev 1.14, Microsoft-Decision-1.1 and Liquid d1.2-ultra, zero-shot via OpenRouter. Credit (200 German Credit applications): AUC 0.54–0.58, against 0.814 for a 20-line logistic regression trained on 800 cases. CFPB complaint routing (160 → 8 queues): 76.2–81.9%. Cash reconciliation (100 synthetic payments, auto-post at p ≥ 0.9): Microsoft-Decision-1.1 made 12 wrong auto-posts, every other model 0, and all five got 0/15 wire-fee short payments. $10.96–$23.81 per 1M calls. Independent result (small; reconciliation synthetic).
- **Öztürk & Elsässer, "Pretrained Decision Models in Bioinformatics" (paper and repo, Nov 26).** Life-sciences R&D. Jev 1.13 and d3-ultra against each practitioner's usual tool. Study screening, work saved at 95% recall: 0.74 vs ASReview 0.70 (upper bound). Drug-trial contradiction F1: 0.796 vs 0.793 for the best published model. Cell typing: behind the CellMarker database in pancreas (75.6% vs 81.8%) but ahead in heart (48.1% vs 19.8%). Mass-spec PSM rescoring: 18,906 matches accepted vs mokapot's 27,047, with no gain as an extra feature. "The further the input moved from language toward measurements, the less the decision models added." Independent result (academic).
- **Snowflake Japan (澁井, Field CTO), "Snowflake Decision : 「判定専用モデル」の実力と使い方のコツ" (Zenn, Nov 26).** Data-warehouse ticket and document workflows. In SQL, Decision answers topic, urgency, refund and needs-human in one call. Rules route tickets, AI_AGG (an LLM) summarises each agent queue, and for documents Decision picks the type before AI_EXTRACT runs. On 10,252 public and synthetic rows, accuracy for Decision vs claude-haiku-4-5 vs llama3.3-70b was Banking77 0.880 / 0.764 / 0.742, AG News 0.907 / 0.863 / 0.880, and Japanese ticket urgency 0.956 / 0.662 / 0.764. Price is $0.042 per 1M input tokens (0.004–0.021 credits per 1,000 rows); the author claims "under 1/10 the cost" of small LLMs. Written by an employee as a personal view; public preview; no customer. Vendor claim.
- **Sqwish Labs, kettei decision models and OneHot ($3M pre-seed; Tech Startups Nov 17, Cambridge Independent Nov 26).** Decision-model vendor (Cambridge, UK). kettei handles quick in-agent choices and passes hard ones to large LLMs. Customers train a bespoke kettei "in minutes on its own examples". The company reports #1 among hosted models on JevBench and #1 of 64 on ImageJevBench, and says pairing kettei with Claude Opus 5.5 "matched the larger model's accuracy at roughly one-third of the cost in its tests". From $0.02 per 1M input tokens; core and dot models have open weights. No named customers. Vendor claim.
- **Community demos and tests:** airtanker agent-browser-decisions (Zenn, Nov 27). Claude Code records a browser task once and replays drop from about 20 s and $0.13 to 1.5 s and $0, with a decision model asked only on label mismatches. A renamed button heals in 2.9 s for about $0.00001 vs 48 s and $0.44 with Claude Code. On 28 cases with code guards: Liquid d1.2-ultra 28/28, Microsoft 1.1 27/28, gpt-6-luna-decisions 26/28. Raw, the three non-Liquid models were overconfident (0.689–0.870) on a four-identical-button trap. akartit (dev.to, Nov 26): Microsoft Decision 1.1, now on Gemma 4, scored 81/82 on a 22-model benchmark ($0.0037 per 1,000 calls) vs Gemini Decision 1 at 80/82. n8n #23533 (Nov 24): Gemini writes ICP yes/no questions from past customers' homepages, TypeSafe scores new leads, and leads at 0.7 or above go to Slack. Treg lead enrichment: Jev kept 27 of 50 companies as ICP fits, giving 20 verified emails for $0.58 (vendor receipt, Sept 23). AgentDuel: Jev tagged battles, and GPT-6.2 Astra won 65% in coding vs 30% in writing (HN, Nov 26). chtsngn BSM 549 (60,480 calls, Turkish and English): Jev and Gemini Flash-Lite flip 1.7–4.6% of decisions under rewording, Laya up to 24.5%, Jev ECE 0.04–0.10. meeting-copilot (Jev judges whether a call question is addressed to you; Claude Code answers). coldcall (Deepgram plus Jev tag call stage and stance). adaptive-effort (Jev picks Claude Code reasoning effort). site-scan (Jev triages broken links, fail closed). systemone-d1-hermes (local Liquid d1 gates for Hermes Agent). nakanishitf Strands-Decider 2B action check (6 of 9). microsoft-decision-lab (synthetic logistics-fraud presales kit). Context: Modaic's "Jev is probably Qwen3.5-35B-A3B" (HN Nov 25, 343 points) is a competitor claim from latency and self-identification prompts and was widely re-reported in Chinese and Korean crypto and tech press.

### Added Nov 28, 2026

- **Alibaba Cloud (STAROps root-cause-analysis agent)**: DeepSeek and Qwen LLMs run the fault investigation. Twelve decision models (internal Clef-style 9B/27B, Jev, Decider, Drex, Microsoft Decision 1, Liquid) handle steps like picking data, reading evidence, choosing tools and checking results, and low-confidence answers go to Qwen3.8 Flash. The internal Pilot model was 2.52 points more accurate than Flash with an 80.3% shorter P95. In full reruns on 10 faults, Decision 1 at task assignment added 6.40 points and Clef 27B at progress checks added 7.20, but at data selection no decision model beat the original LLM workflow. Internal evaluation, not stated as shipped. Published case. https://www.alibabacloud.com/blog/from-generation-to-decision-an-empirical-evaluation-of-decision-models-for-agenticops_603817
- **Glean (Glean Assistant)**: LLMs write answers and generate follow-up candidates, while Jev handles query classification, expert routing, follow-up ranking, citation-support judging and the first phase of security screening. The talk reports about 8x faster routing, 99.2% vs about 90% of follow-ups delivered on time, zero invalid suggestions, and security recall up from 31.5% to 90.2% after replacing per-customer T4 classifiers. Production or A/B stage after golden evals and internal soak. Published case (AI Engineer talk, video Nov 27; numbers via a secondary summary, so check the video). https://www.youtube.com/watch?v=K5_ST-kMrvY
- **Cloudflare (CI-triage agent demo)**: Clef-flash prunes 40 tools, the Clairic extraction model (spelled Cleric in earlier notes from auto-captions) pulls the PR number and the log error, and one LLM call makes the final call. Chen's run: 17.2 s down to 9.2 s, 72% cheaper, 5 LLM calls down to 1, 40,000 tokens down to 1,800, with the same answer. Demo. Vendor claim. https://www.youtube.com/watch?v=cYcYfM9Mvwo
- **Antfly (OCR routing for large PDF corpora)**: A small OCR model reads pages and a decision model flags bad output so only hard pages go to an expensive VLM. GPT-6-Luna costs ¢0.38 a page and also provided the labels. On 325 pages, Jev 1.14 with the page image reached AUROC 0.81 for $0.15 per 1,000 pages, and local Clef Omni reached 0.80. Laya scored 0.43 and others sat near chance, and Jev "picks the wrong one about 20% of the time". Lab test. Independent result. https://antfly.io/team/rowan/lab/multimodal-decision-models-and-very-expensive-piles-of-pdfs
- **LinkedIn (hiring-assistant memory research)**: LLMs infer recruiter priorities, and an open Jev-class model (H2O-Lightning-4B) replaces LLM navigation of an episodic-memory index. That cut conversation turns by 25–31% and generative requests from 1.725 to 0.916 per call. But low-priority F1 fell from 0.89–0.95 to 0.82–0.88, and 90.5% of its errors were missed evidence. Simulation. Independent result (company research paper). https://arxiv.org/abs/2611.34576
- **grasp (code retrieval for coding agents)**: A 12B decision model ranks candidate files for Claude Sonnet 5.5, Codex and smaller agents, which then edit and test. On a private 6,593-file production monorepo it cut agent cost 42.6% (Claude) and 26.5% (Codex) against Explore subagents at the same 9/9 pass rate. It was slower in wall time. Open-source tool. Community demo. https://github.com/markojak/grasp
- **MiniCPM receipt agent (local receipt bookkeeping)**: A thinking VLM plans and checks the arithmetic, and a local Jev-format scorer rates every OCR read, resampling anything below 0.5 and flagging it for review. On degraded receipts no wrong total went through unflagged, against 10 for the VLM alone. The cost was 3x the time and a 37% review queue, and Jev's own accuracy gain was not significant. Demo. Community demo. https://github.com/DogukanUrker/minicpm-receipt-agent
- **Tanaike (document and image auditing with the Gemini Decisions API)**: One gemini-decision-1 call checks a PDF, draft or ad image against dozens of yes/no, choice and score rules, and Python applies weights and sends anything between 0.15 and 0.85 to human review. Five audits with 83 criteria cost $0.0015 in total at about 0.7 s each and caught all planted defects. Synthetic documents. Community demo. https://dev.to/gde/auditing-documents-images-with-gemini-decisions-api-4ho3
- **Alexander Galea (SEC contract screening, AI Tinkerers Toronto)**: Jev scores every new SEC contract for change-of-control risk, and a GPT model reads only the flagged ones. Jev matched lawyers on 8 of 8 CUAD contracts vs 7 of 8 for GPT-6-Luna, and ran 750 contracts for $0.17 vs $0.39. Demo. Community demo. https://github.com/zazencodes/jev-sec-firehose-talk
- **Katato, Masakari Guard (live-stream comment moderation, Kobe study group)**: Claude Code built the app. At runtime Jev classifies each comment's safety and type, and only "OK" at 0.85 or above posts automatically. The rest goes to a human, with Clef-flash as fallback. In a live run, 18 of 27 comments (67%) posted automatically at 164 ms and $0.0014 in total. On a 100-item bench Jev beat Clef-flash 83 to 71. Real use, small. Community demo (deck Oct 28, resurfaced Nov 28). https://speakerdeck.com/katayamatg/200-hito-no-haishin-komento-zenbu-jev-ga-shiwakemasu-o-tsuku-te-mita
- **voice-jev (scripted phone calls)**: Audio decision models answer closed questions (person or machine, confirm or decline, wants a human) for a deterministic call flow, with no LLM or speech-to-text. On a six-clip smoke test, Clef-omni and Gemini Decision 1 got 12 of 12 at about 1 s, and AudioJev said every caller wanted a human. Demo. Community demo. https://github.com/alerios/voice-jev
- **Örsdemir et al. (LLM penetration-test harness)**: An LLM proposes three scan commands and Laya approves one before it runs. In a simulation calibrated on a 30-node testbed, this raised port recall from 75.5% to 89.0% on small networks and avoided decoy tarpits, but slowed frontier models early on. Simulation. Independent result (academic). https://arxiv.org/abs/2611.23947

### Added Nov 29, 2026

- **ZoomInfo (agent-step judging in Agent Teams / GTM Studio)**: The agents are LLMs. Jev reads each step's tool records and report, then answers accept/redo/stop plus seven yes/no checks. Steps scoring between 5% and 30% go to the LLM judge. On 500 human-checked production steps the LLM judge was right 65% of the time. In a 37,000-decision shadow run Jev caught 623 of 728 tool failures vs the judge's 294, at "roughly 10x" the speed and "40x lower cost". Shadow mode, with the LLM judge still deciding. Published case (talk; numbers via BigGo summary). https://www.youtube.com/watch?v=DQwcuXgAIA0 (summary: https://finance.biggo.com/podcast/af404ea171767ca6)
- **Gabriel Rojas / Nagomi Studio (bank search bar routing to 210 agents)**: One Jev call picks among 210 agents plus "none" and flags "needs a human", with a 0.6 gate. A general LLM (Claude Haiku 5.5 with 211 tools) is the comparison. On 300 model-written queries Jev scored 97.3%, with p50 204 ms. Against Haiku on 50 queries it was 96% vs 94% accurate at 210 vs 701 ms, but less consistent across repeats (98% vs 100%). Demo with synthetic queries. Community demo. https://github.com/gabrielrojasnyc/banking-intent-router
- **ianTPE (counting Go mentions on Hacker News)**: Claude Code built the pipeline and other LLMs labelled the test set. Jev judged 236,000 ambiguous "go" mentions at a 0.7 bar. On 494 LLM-labelled items it had 100% precision and 97.7% recall. The full run cost about $4.50 and took 80 minutes. Perplexity's decider matched it for about $1.10, Volcengine Ark cost about $12, and Alibaba's preview model was unusable. Live chart. Independent result. https://github.com/ianTPE/hn-topic-race/blob/main/docs/counting-go.md
- **jev-omp (model routing for oh-my-pi coding agents)**: Jev reads each subagent's task brief and picks a worker LLM from 11 models across 3 providers, falling back below 0.7 confidence. It also trims long tool logs in shadow mode. Router: 149 spawns in 2 days, 918 ms median, 0 errors, $0.0121 total. Trimmer: 375 trim proposals on 1,076 outputs (~66% fewer tokens) for $0.81. There is no accuracy measure. Daily personal production. Community demo. https://github.com/junkaleb-hash/jev-omp
- **Olti Maloku, Indication Matcher (private-markets buyer matching, take-home for Clarity)**: Cloudflare Clef-flash answers six typed questions per buyer to filter 30 buyers, and Claude reads the shortlist's CRM notes, asks the rep and drafts introductions. Code applies the rules. It got 177 of 180 statuses and 4 of 6 hard cases at 49.5 s per indication. One plain Claude call got 176/180 and 6/6 at 21.3 s. Prototype on synthetic data. Community demo. https://github.com/oltimaloku/indication-matcher
- **UNC Chapel Hill, DeLoVi (question answering over ultra-long video)**: GPT-6 Luna captions clips and answers, and Jev ranks captions by relevance to the question. This is state of the art on three ultra-long-video benchmarks. The evolved version uses 34x fewer input tokens and is 3.8x faster and 3.3x cheaper than MERIT on EgoLifeQA (69.6 vs 68.6 accuracy). Research. Independent result. https://arxiv.org/abs/2611.33368
- **Conor O'Neill / Atomic Currents (replacing customers' LLM classifiers)**: His firm is swapping older LLM classifiers for Microsoft-Decision-1 on Azure for EU customers. On a 55-destination call router with 50 synthetic inputs, Decision-1 and Jev were perfect, and Liquid d1-2B also scored 50/50 at a 165 ms median on a home RTX 3060. OpenAI Decisions did poorly. Migration under way; small test. Community demo. https://atomiccurrents.substack.com/p/deciding-on-a-decision-model-to-replace
- **PetProject (LLM-run virtual pets)**: A local Qwen LLM runs the pets. Jev ran 121,000 cheap trial decisions (under $3) to test character-sheet wording; a thief written as a behaviour stole 58% of the time vs 11% as a motive. In the live LLM, a full sheet changed nothing (35% vs 45% with no sheet), so decision-model findings did not transfer. Finished hobby project. Community demo. https://github.com/Intranet-Explorer/PetProject/blob/main/docs/JEV.md
- **moko_nw (autonomous troubleshooting in Cisco Modeling Labs)**: An LLM agent runs show/config/capture commands on virtual network gear. OpenAI Decisions (gpt-6-luna) supervises it (CONTINUE/ABORT, fail-open) and judges whether the fix is semantically equal to the expected one (fail-closed). Tested on 55 fault labs, with no decision-model numbers published. Internal lab. Community demo. https://zenn.dev/moko_nw/articles/ai-cml-network-troubleshooting
- **JAO (Korean-first request routing for Claude Code)**: One Jev call (~190 ms) answers six questions about each request, and a policy sends it to the main loop, a Haiku/Sonnet/Opus subagent or a new session. It classified 40 of 40 Korean prompts correctly (mean confidence 0.98) for $0.0032 in total. No token-savings figure. Plugin demo. Community demo. https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration
- **Update: Workday (Scott Roberts, AI Engineer talk, summaries Nov 28)**: Two Jev experiments. Intent-card routing as you type scored 96% across 7 cards plus a chat fallback at about $20 per million judgments. Résumé scoring as a DuckDB SQL function did 117 records in 2.3 s with no embeddings. Roberts says the data is synthetic and the features "are not in production", which conflicts with the catalog's "Production" label for Workday/Sana. Published case (talk; via BigGo). https://finance.biggo.com/news/688adf3ee80a37e0

### Added 2026-11-30

- **Native Bond Lab, Jev-Interaction (turn-taking in a consumer voice product)**: Jev makes every turn-taking call (finished or not, pace, "one moment", whether overlapping speech is a reaction, a stop or a new point), thresholds in code pick the action, and any LLM writes the words. On public benchmarks with known answers, zero-shot, it took real pauses as turns 0.06 of the time vs Gemini Live 0.10 and GPT-Realtime 0.12 (Full-Duplex-Bench v1.0, tuned knobs; 0.18 before tuning). Relevance after an interruption was 4.61/5 vs 4.12, and TurnBench interruption catch was 0.92. It is slower after an interruption (1.7 s vs 0.3–1.5 s). A reply costs about $0.002 of LLM. "Running at scale in our product", but the product is unnamed and there is no business outcome. Published case (self-reported). https://github.com/native-bond-lab/Jev-Interaction
- **Eventum.ai (recruiting pipeline, TypeSafe implementation partner)**: TypeSafe answers 44 questions per job post in two calls across more than 154,000 posts. LLMs are the reference judge and the later, more expensive stage. It was 104x cheaper than GPT-5.6 Terra and 30x cheaper than DeepSeek, and 21.9x and 30.5x faster. On 100 real résumés it reached Spearman ρ 0.91 against a GPT-5.6 pairwise ranking (DeepSeek 0.88). There is no business outcome, and "104x" is the per-call price. Published case (partner; TypeSafe's CTO advises Eventum). https://www.eventum.ai/jev-builds (case study Sep 15)
- **Iurii Dremov, knowledge-drift judge (Eventum build log)**: When a source document changes, Jev decides whether an extracted fact still holds and settles it at ≥0.85 confidence. The rest go to the production LLM judge (GPT-6 Luna, or Terra or Sonnet). On 172 hand-labelled cases (140 from production) Jev settled 37% at 91% right, and cascade accuracy was within one case of each judge alone. Cost was 29–31% lower in front of Terra or Sonnet but 20% higher in front of Luna, with a break-even near $0.27 per 1,000. Thresholds were set on the test set; data private. Community demo (partner-curated). https://www.eventum.ai/jev-builds
- **Anuar Sultan, fraud-alert triage (Eventum build log)**: Jev picks among five fraud types plus a hold yes/no on 500 simulated alerts. Macro F1 was 0.891 vs GPT-4o-mini 0.474 (direct) and 0.577 (reasoning first); analyst rules scored 0.831 and a trained model 0.960. It settled 47% at ≥0.85 confidence, 96.6% correctly, with no fraud cleared, at $0.045 vs $0.113–0.190 per 1,000. Synthetic data. Community demo (partner-curated). https://github.com/cpipi/fraud-triage-jev
- **Eventum build log, other November builds**: In PDF table-of-contents search, Jev ranks sections and decides when to stop: 59/60 supported vs 60/60 for gpt-6.1-sol, 13x cheaper ($0.0045 vs $0.058), 4.8 s vs 12.4 s. As a CUAD clause filter in front of Sonnet, it skipped 31.5% of 3,246 clauses and lost 4 of 378 lawyer-marked provisions; the saving is an estimate. On trading signals it took 2.21 s vs 12.35 s for Luna, with worse calibration. In a Lean-proved clinical rule it got 120/120, same as Haiku, at $0.045 vs $0.24 per 1,000. Synthetic or public data, small sets. Community demos (partner-curated). https://www.eventum.ai/jev-builds
- **Tamalika101, Cascade Reconciliation (bank reconciliation ladder)**: Rules first, then Strands Decider 2B picks a ledger match or abstains at 0.7, then Qwen 3.5 9B, then a person. Scored against known answers on three unseen synthetic months, precision was 100% with 0 wrong matches in every setup. Recall was 82.0% (rules), 88.0% (+decider), 90.8% (+Qwen) and 90.9% (full cascade). The manual queue fell from 415 to 287 (about −30%), and the cascade used about 40% less model time and 30% lower cost than Qwen alone. Synthetic data. Community demo. https://github.com/Tamalika101/cascade-recon
- **Riccardo Terrenzi, "Delegate or Pay" (knowledge-graph QA agent)**: An LLM navigator plans the search and sees only summaries, while a decision model behind the tools reads relations and rows. It matched SoG's accuracy on WebQSP, CWQ, GrailQA and SimpleQuestions with 4–6x fewer LLM tokens, at under half the cost per 1,000 WebQSP questions. Of 50 wrong CWQ answers, 4 came from the decision model's filtering. Independent result. https://arxiv.org/abs/2611.37204
- **Weisser & Lukassen, churn intent in customer chatbots**: A decision model gates whether a chatbot answers or escalates to staff, compared with 7 prompted LLMs and 2 trained classifiers. On the Swisscom churn corpus (231 double-checked messages) the six best decision models reached F1 0.93–0.95, matching the best LLM. They decided 96–100% of messages automatically at 95% accuracy, in 0.26–0.60 s, at most 1/14 of the best LLM's cost. Quality varied widely by vendor. Independent result. https://arxiv.org/abs/2611.35810
- **satoshi3128, torise (appliance-manual RAG bot, Japan)**: Jev gates before retrieval (in scope, out of scope or safety emergency) and after it ("can this excerpt alone answer?" ≥0.7). Gemini 3.5 Flash-Lite writes answers only from chunks that pass. On 20 test questions the gates were 20/20 right, LLM calls fell 75% (20 to 5), LLM input tokens fell 89%, and average latency went from 1,149 to 669 ms. In-scope questions got slower. Fictional manuals, no grading of answer quality. Community demo. https://github.com/satoshi3128/torise
- **GrimTech, First Pass (Fly.io Hacksgiving judging)**: Gemma 4 summarises each entry's claims, code checks them, and Jev answers ten factual questions per rule. A rule call is "yes" at ≥0.8 and "no" at ≤0.2, and anything between goes to a human judge. It ran against more than 330 real entries. On 25 entries it cut the rule calls left for humans by about a third. No accuracy against the judges' final calls. Community demo. https://github.com/GrimTech/firstpass
- **Darren "Dazbo" Lester (GDE), Gemini Decision as "Tier 1.5" in agentic evals**: gemini-decision-1 scores rubric items between make/lint/tests and an LLM critic subagent that takes 10–20 s per spawn. Near-certain passes clear provisionally, and grey-zone items wake the critic. Runs cost $0.0024–0.0080, and a 14-file, 80K-token PR took about 2.1 s for $0.008. No accuracy against the critic. Community demo. https://dev.to/gde/using-the-gemini-decisions-api-to-speed-up-my-agentic-evaluations-3lc5
- **Alen Kabdislam, SROIE receipt validation**: GPT-4.1 mini extracts four receipt fields, and Jev or a GPT-4.1 mini validator decides which to accept. Against SROIE gold on 192 receipts, the false acceptance rate at 25% acceptance was 24.84% for Jev vs 21.57% for the LLM, with an interval of [-4.27, 10.67], so statistically similar. Median latency was 5.7 s vs 6.2 s. No cost advantage is claimed. Community demo (null result). https://github.com/AlenKabdislam/eventum-jev-benchmark
- **Shinya Koike (Accenture Japan volunteers, personal test), Gemini Decision 1 on images**: A pre-registered test with no LLM pairing. On "will the player die within 3 s" from game screens it scored AUC 0.48 (the mahjong control scored 0.96–0.97). Text printed in the image flipped the top answer in 23 of 37 scenes (5 with a counter-instruction). Median latency from Japan was 356–607 ms vs the advertised 150–250 ms. Independent result (negative). https://zenn.dev/acntechjp/articles/zenn-gemini-decision1-verify
- **Update, SmartMobileHouse / Jerzy Pietruszewski (Clinical Trial Decision Lab)**: The rerun after a cleaning bug hit 26.9% of the 1,210 abstracts. Balanced accuracies were Luna 61.9%, Decider 61.1% and Gemini Decision 60.6%. On byte-identical repeats GPT-6 Luna flipped 7.0–9.3% of its answers, vs Decider 0.5% and Gemini Decision and Nimble 0%. Cost per 1,000 was $0.0134 vs $0.0761. Independent result (update). https://dev.to/jpietrus/i-benchmarked-3-decision-model-apis-on-1210-real-yesno-decisions-then-a-regex-ate-27-of-my-data-62f
- **Sayora (UK AI receptionist), page picking for a phone LLM (Oct 12 backfill)**: Jev picks which website page the receptionist LLM gets, with "none" as an option, across 4 customer sites and 168 questions (model-written, judged by Claude Opus 5.5). It put the right page first 88% of the time vs 70% for production embeddings, and handed over a wrong page 3% vs 33% of the time. GPT-6 Luna as the picker got 86% at 0.66 s vs Jev's 0.28 s. A test, not shipped. Published case (company test). https://sayora.ai/many-hands/jev-vs-embeddings/ (Jacob Edgar-Anderson, 2026-10-12)
- **Shuai Guo, decision model inside an agent tool (Towards Data Science, Oct 30 backfill)**: Microsoft Decision-1 makes the calls inside one order-investigation tool, and the LLM writes the reply. It took 8.9 s vs 25.4 s (2.85x faster) with 24.7% lower model cost, on one scenario. Community demo (numbers via the hyper.ai summary; TDS page not opened). https://towardsdatascience.com/your-agents-tools-can-make-decisions-too/
- **Smaller (Nov 29–30, no measured accuracy unless noted)**:
  - MacSweep: Jev labels Gmail senders at about $0.0001 each, and Haiku is called only when Jev is unsure (https://github.com/skyjuice/MacSweep).
  - CNC alarm triage: kev-0.8b, no LLM. Cause accuracy was 87.0% vs rules 72.7%, it auto-handled 45.3% at 136/136 correct, synthetic notes (https://github.com/TMFNK/cnc-edge-decision-poc).
  - Jev-Ran: Jev drives Kubernetes adversary campaigns, and an LLM fills in arguments (https://github.com/Magier/Jev-Ran).
  - idaria plugin: Jev decides before any LLM call (https://github.com/byte5ai/idaria-jev-plugin).
  - AGY Guardian: coding-agent command approval, 0 unsafe commands approved (https://github.com/Danamir/agy-guardian).
  - Aptly: the OpenAI Decisions API picks the model and effort for subagents, 52–58% lower cost on one task (https://github.com/abruption/aptly).

### Added 2026-12-01

- **Trustle (IAM least-privilege role selection; Oct 30 backfill, HN Nov 9)**: Jev picks the role from the candidates (with a "none of these" option) and Gemini 3.8-flash takes the requests Jev is unsure about (the bar behind the headline row is not stated; a pre-set 0.9 bar is reported only for the held-out result). On 66 access requests with answer keys frozen in advance, the cascade scored 98.5% vs Gemini 98.0%, Jev alone 91.4% and the prior ranking 30%. It picked an over-broad role 0.5% of the time vs 1.0%, 1.5% and 27%. It sent 44% of requests to Gemini and cost $1.45 vs $3.08 per 1,000, at 0.1 s vs 3.4 s for most requests. At a pre-set 0.9 threshold it scored 97.9% on held-out cases vs Gemini 97.2%. Fitting the weights that combine narrow Jev risk questions raised agreement with an unnamed reference from 0.75 to 0.86 (110 public Google Cloud roles). Small set, keys written in-house. Published case (company test). https://www.trustle.com/post/jev-least-privilege
- **RudderStack, RudderCrew GTM agent (production shadow, Nov 23; HN Dec 1)**: An LLM evidence step gathers facts with tools, then Jev scores conditions and picks send, alert or wait (first option at ≥0.5). Over about 9,600 real runs in a month the split cost $0.00411 vs $0.00383 per decision (+7%), with a median of 7.2 s vs 4.5 s (slower in 81% of decisions). Jev itself cost $0.00015 and took 0.07 s, but about three-quarters of the cost is the LLM reading. Accuracy was not published. A side finding was a prompt bug, which they fixed. Next they are trying Jev as a reviewer where the evidence is already in the prompt. Published case (negative). https://www.rudderstack.com/blog/faster-decision-model-made-our-agent-slower/
- **Wu et al., "When Jev Helps and Hurts" (agent decision delegation, arXiv 2611.39088, Nov 28)**: Six host LLMs on OfficeQA Pro, ALFWorld and SpreadsheetBench delegate up to 10 high-level judgments to Jev. On ALFWorld, GPT-5.4 mini success went from 79.85% to 97.01% and host tokens from 88.65k to 12.53k per task. Verification helped GPT-6.1 Sol on OfficeQA (+0.75 pts) but cut SpreadsheetBench success by 6.79 pts. On OfficeQA the gain came from the workflow: 20 to 28 correct with code recomputation, and 29 with either LLM or Jev verification. Independent result. https://arxiv.org/abs/2611.39088
- **Coveo on Snowflake Decision (shopper-intent labelling, Nov 30)**: Decision labels search queries into intent clusters at full volume inside Coveo's Snowflake pipeline for merchandiser reporting. Coveo says it is "the first model we've tested that meets both our production pipeline performance SLOs and our budget requirements" (private preview). Snowflake's internal benchmarks give 88.5% overall, 90.1% classification and 97.5% binary, at $0.042 per million tokens and about 1.58 ms per row; its illustrative cost is about 70% below frontier LLMs. There are no Coveo accuracy or outcome numbers. Vendor claim (named customer quote). https://www.snowflake.com/content/snowflake-site/global/en/blog/integrate-ai-every-pipeline-snowflake-decision
- **Anansi News / Kiseki Labs (news section filing, Ghana; Sep 27 backfill)**: Jev replaces the production gpt-4o-mini step that files each story into one of nine sections. On 540 real articles it agreed with a Claude Opus 5 reference 92.6% of the time vs 79.8%, and misfiled 3 vs 36. It scored 90.9% with a bare question and ran at a 235 ms median. At ≥0.9 confidence it covered 68.5% of articles at 99.7% agreement. Sending unsure cases to gpt-4o-mini would have hurt (37% vs 69%). Cost is about $46 vs $168 per million. The reference is a model; it is in code review and not live. Published case (company test). https://kisekilabs.com/blog/llm-classification-cost-typesafe-jev/
- **Instant Studio / InstantClips (creative-plan judge, production since Sep 28; Sep 29 backfill)**: An LLM writes each seller's video plan, and Jev judges drafts on 24 questions and picks the better of two prompt versions. Across 1,800 drafts and 900 pairs it was 97–98% cheaper (under $200 vs $6,000–12,000 per million) at a 0.53 s median vs 5–10 s. It agreed with the previous Sonnet 5 judge on 62% of 180 pairs (92% at margin ≥0.9), and 2% of yes/no answers changed on repeats. No human labels. Published case. https://www.instantstudio.ai/blog/jev-is-saving-us-97-per-cent/
- **Liu, Huang & Yang (HKU/HKUST), decision models for financial NLP (arXiv 2611.38951, Nov 28)**: Jev and GPT-6 Luna Decisions ran zero-shot on 21 labelled financial tasks. They beat embedding classifiers on 12 of 13 text-classification tasks but trail fine-tuned encoders (non-specific FLS recall 0.65/0.53 vs 0.91). Earnings-surprise prediction only matched a FinBERT baseline, and stock-movement prediction was near chance. Cost was $0.021–0.053 per 1,000 decisions. Independent result. https://arxiv.org/abs/2611.38951
- **Bodner, "Rules of Thumb for Decision Models" (arXiv 2611.39712, Nov 29)**: 60 techniques on Jev, retested on 12 datasets (4 private) and 8 models. Nearest-neighbour examples added 6–11 points, and option descriptions added 10.7–25.0 points when option names are vague. Wording wrappers changed less than 2 points. A pool with 30% wrong labels cost Jev 7.0 points and other models 12.6. Independent result. https://arxiv.org/abs/2611.39712
- **"Typed Decision Probabilities Can Fail Silently" (arXiv 2611.40528, Nov 30)**: Across 13 systems, 3 (one hosted) made decisions worse than the base rate on synthetic tasks with known probabilities. For one hosted service the better question type reversed between runs. Advice: re-measure on your own task at every model version. Independent result. https://arxiv.org/abs/2611.40528
- **"Fast Decisions, Hidden Risks" (security of System One apps, arXiv 2611.38709, Nov 28)**: 1,359 vulnerabilities in 523 decision-model applications, sorted into 17 types and 34 root causes across five workflow stages. Independent result. https://arxiv.org/abs/2611.38709
- **LangChain, Robin internal agent (Nov 17 post; talk Nov 30)**: Jev decides when the agent should join a Slack conversation, and the agent does the work. No numbers. Published case (internal). https://www.langchain.com/blog/what-weve-learned-building-proactive-agents
- **PY / PARTY Tech Studio voice exhibitions (Zenn, Dec 1)**: In two public installations (Toranomon advertising festival in October, "Love Shuttle" in November), Jev makes the conversational calls (addressee, intent, affection change, confession) in a few hundred ms. It acts only on a clear top-1 margin, otherwise rules or an LLM Director take over, and LLMs speak the lines. No accuracy. Published case (practitioner). https://zenn.dev/yohawing/articles/voice-agent-exhibitions-2026
- **Takken real-estate exam (ssshengyyy, Zenn, Dec 1)**: OpenSearch retrieves law excerpts and Jev answers typed questions per item, with no LLM. On 50-question past papers it scored 41/36, 41/37 and 33/33 against the pass marks for Reiwa 5–7, passing every year; Reiwa 7 cost about ¥6.64. Community demo (known answers). https://zenn.dev/ssshengyyy/articles/4dce2ceeb00b28
- **Model-based test design (wgzshntr, Zenn, Dec 1)**: On 2,916 synthetic order patterns with known labels, Jev scored 79.2% accuracy and 0.759 precision and wrongly excluded 593 testable cases. GPT-6 Luna scored 100%, but took 94 min vs 2.6 and cost $0.86 vs $0.35. Community demo (negative). https://zenn.dev/wgzshntr/articles/459731683a88b8
- **Update, Alibaba Cloud HiRoute with vLLM-SR d3 run locally (Qiita, Dec 1)**: d3 scores each turn's difficulty and the previous step's quality. Turns stay on local Qwen3.8-27B at P(simple) ≥0.80 and go to Qwen4-Max otherwise, or whenever the previous step scored below 0.50. One 11-turn session ran 7 turns locally and 4 in the cloud; d3 needs 2 L40 GPUs. No savings measured. Vendor research (update). https://qiita.com/alibabacloud-sa/items/07724b430b680c7eba85
- **Smaller (Nov 30 – Dec 1)**:
  - jev-as-judge, agent-run judge with an LLM fallback: 98.4% on 384 synthetic-fault judgments, 100% at τ=0.9 with 7% escalated (https://github.com/surajmhaske02/jev-as-judge).
  - Pinecone DevRel cultivar, TypeSafe grading backend: 6/6 agreement with the Haiku grader on one task, 0.40 s vs 6.87 s, $0.63 vs $18.66 per 1,000 (https://github.com/pinecone-io/cultivar).
  - micjm, Jev rating condescension in 3k agent battles: Opus 352 vs 163, "neither" 95% (https://micjm.com/blog/opus-5.5-most-condescending/).
  - Non-AI HN feed, decision-model filter, 32% filtered (https://non-ai-hacker-news.maxharrison.me).
  - DecisionRAG on Japanese privacy law: Recall@5 0.70 vs 0.46 on held-out questions (https://github.com/nibura2002/decision-rag).
  - Clay, Jeff Barg on Latent Space (Nov 26): "hasn't put Jev into production yet". About $1,500 to score 40M companies (thought experiment).
  - Context: NVIDIA Nemotron 3.5 Decision (8B open, mid-December); CrowdStrike Falcon Guardian decision models up to 20x faster input processing on NVIDIA LPX (vendor).

### Added 2026-12-02

- **IBM Research, semantic query engines with decision models (arXiv 2612.00949 and DecideSQL 2612.00962, listed Dec 2)**: Decision models answer natural-language SQL predicates, and LLMs serve as rivals or as a cascade's escalation tier. Answers were scored against two references, the human gold and what the text says.
  - Without labels, elephant-1 (9B) matched or beat gpt-oss-120b on 12 of 21 SemBench queries, at about a twelfth of the cost and a ninth of the time.
  - With 200 labels per predicate, the best decision model made 5.5–10% fewer answer errors than the best open LLM; the LLMs nearest in accuracy cost 19–91 times as much.
  - Taking an LLM's answer as final on escalated decisions made errors worse in 17 of 26 cells (gold) and 19 of 26 (text). Only GPT-4.1 helped, cutting errors up to 27%.
  - Escalating only the 0.3–0.7 band never hurt beyond noise.
  - Independent result. https://arxiv.org/abs/2612.00949
- **ApowerB / unnamed industrial manufacturer (supplier-email triage and order-acknowledgement line checks, production, Dec 1)**: Jev replaced Gemini and Qwen for the deciding steps (email type, yes/no per order line); answers between 0.3 and 0.7 go to a human, and an LLM still writes. The volume is 3,500 emails and about 800 acknowledgements a week. On an index where the LLM version is 100:
  - model cost 100 → 1;
  - workflow time 100 → about 73;
  - accuracy about 90% → about 95%;
  - documents left for a human 100 → 50.
  - No labelled bench or sample size is published. Published case (production, vendor-reported). https://dev.to/anis_meziani_52aab42304a8/how-we-made-an-ai-workflow-100x-cheaper-and-27-faster-we-stopped-asking-an-llm-to-decide-k7i
- **Vanguard, Jev-style models vs LLM judges for training-data selection (arXiv 2612.01182, listed Dec 2)**:
  - Hosted Jev selected data at least as well as a large LLM judge at about a fifth of the API cost (Jev 1.14 +0.028 on HelpSteer2).
  - An open 4–12B backbone read through its option probabilities did as well, so the gain is single-pass scoring, not decision training.
  - Every scorer overstated the quality of its top quarter; Platt scaling on 100 items fixed it (calibration error below 0.05).
  - Independent result. https://arxiv.org/abs/2612.01182
- **ImmuneFOMO, 17 decision models vs 6 LLMs (Dec 2; also on HackerNoon)**: The tasks were BANKING77, When2Call, MMLU-Pro and Mind2Web, with 1,600 items per model.
  - Leaders: bison-1 87.5% and SubQ 86.7%. Cheap chat models: Luna 71.3%, Haiku 67.8%.
  - On 713 shared items, SubQ scored 87.9% at $0.018 per 1,000 and 199 ms, against GPT-6.1 Terra at 86.5%, $0.957 and 1,614 ms.
  - At p ≥ 0.9, SubQ acted on 70% of items at 97.9% accuracy, against Terra's 89.3%.
  - Independent result (public data). https://dev.to/immunefomo/whats-the-best-decision-model-i-benchmarked-17-against-gpt-61-and-claude-548m
- **MARS FLAG, Decision-Rerank RAG on Japanese Wikipedia (Qiita, Dec 1)**: Hybrid search, then a judge filters articles, sections and chunks, then Claude Haiku answers. On 150 questions over 10,000 pages, Hit@1 was:

  | Judge | Hit@1 | Time per question |
  |---|---|---|
  | Vector only | 0.705 | 0.35 s |
  | Jev | 0.826 | 1.46 s |
  | ruri 310M reranker | 0.924 | 2.20 s |
  | Self-hosted Strands Decider | 0.758 | – |
  | LLM yes/no | 0.561 | – |

  The questions were written by a model and their snippets verified by script. Published case (company test; negative against the reranker). https://qiita.com/k-kawashima/items/a03691a94c8e222f7e53
- **Narkhede, calibration audit of Laya vs Qwen3-8B for triage (arXiv 2612.00235, listed Dec 2)**:
  - Laya kept its answer across 11 option orders on only 28% of items, and its accuracy fell from 79% to 46% between 20 and 40 options. On Khmer it was 17% accurate at 69% confidence.
  - A Laya-to-LLM cascade saved 11–49% of LLM compute at equal or better accuracy, but only where Laya was competent.
  - Independent result. https://arxiv.org/abs/2612.00235
- **Agilent data architect, Snowflake Decision as an agent answer reviewer (dev.to, Dec 1)**: Snowflake Decision checks a Cortex Agent's answers for support, absence claims, source confusion and incomplete code.
  - On 18 synthetic regression cases it matched 18/18 earlier, then 12/18 and 11/18 on Nov 30 reruns, accepting three unsupported answers.
  - The region setting changed and no model version was pinned.
  - The author keeps it as a "second opinion", not a blocker.
  - Negative result. https://dev.to/swaroop_krishna_e2f4b83b2/i-added-snowflake-decision-to-my-agent-then-i-checked-what-it-reviewed-gc1
- **Nodo Labs, "questions as features" with Cloudflare Clef-flash (GitHub, Dec 1)**: An LLM writes about 20 yes/no questions, Clef-flash answers them, and logistic regression combines the answers.
  - Wins: Civil Comments 82.8% vs embeddings 71.0% and Opus zero-shot 68.4%; Beans 96.6% vs 92.3%.
  - Losses: argument quality (63.4 vs Opus 70.8) and GoEmotions (below Clef zero-shot).
  - Cost: about $2 of Workers AI vs about $30 of Claude.
  - Independent result. https://github.com/nodo-labs-uk/questions-as-features
- **Update, Cmpnd SideQuestions DSPy optimizer (Dec 1)**: A reflection LLM proposes yes/no side questions, Jev answers them, and a regression combines them.
  - Deceptive hotel reviews: 57.3% → 79.5% at 0.07 s and $0.059 per 1,000, vs GPT-6-Luna 72.0% at 1.74 s and $0.136.
  - Ghostbuster essays: 51.2% → 100%.
  - The questions transfer to Clef-flash, djev and pplx-decider.
  - Vendor claim (benchmark). https://www.cmpnd.ai/blog/optimizing-decision-models-side-questions.html
- **sushgandhi decision-model-lab (GitHub, Dec 1)**:
  - On 400 held-out CFPB complaints, Jev scored 91.5% zero-shot (92.75% with 3 retrieved examples) vs TF-IDF 88.25%.
  - On 90 RCAEval incidents, Jev found the right component 78.9% of the time but component and fault together only 28.9%, vs 47.8% for boosted trees. GPT-5.6-sol finished only 39 of 90 before its quota ran out.
  - Community demo (answer keys). https://github.com/sushgandhi/decision-model-lab
- **VS Code model routers (1.147, Nov 18; 1.149, Dec 2)**: gpt-6-luna-decisions scores user-written routes and picks which LLM runs each chat. 1.149 adds a form editor and shows each route's score and the decision time. A known issue: the first message fixes the route, so hard follow-ups can stay on the "quick" model. No numbers. Vendor product feature. https://code.visualstudio.com/updates/v1_149
- **layaToolGuard, MCP tool-poisoning scanner (GitHub, Dec 1)**: Rules plus the open Laya decision model. Poisoned tools blocked rose from 22% to 72% and the review band fell from 47% to 17% of tools, with 6.8% of clean tools blocked; AUROC 0.98. Community demo. https://github.com/vishalmysore/layaToolGuard
- **MobSys1-Bench, next-location choice (FBK, arXiv 2612.01275, listed Dec 2)**: 17 decision models on 54,177 decisions.
  - Best top-1: 42.9% and 63.1%, ahead of all heuristics.
  - The models picked "unseen place" at most 16.7% of the time when it was right 39.4%.
  - A threshold fitted in New York and applied to Tokyo added 9.0–24.4 points.
  - Independent result. https://arxiv.org/abs/2612.01275
- **Update, NVIDIA Groq 3 LPX for agent-security decision models (developer blog, Dec 1)**: Against cybersecurity providers' current production setups, Gemma 4 31B decisions ran with 11x lower median and 26x lower p95 latency (about 600 ms → 55 ms), and ModernBERT ran about 17x faster. For Clef the summary says about 30x but the figure caption says about 3x (Clef-Flash vs H100). Vendor claim (speed only). https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/
- **Kepler objects of interest, Jev 1.13 vs NASA archive labels (undated gist; backfill)**: On 8,054 objects, Jev matched the archive 72.5% of the time, vs 64.4% for a pre-set 3-rule baseline and 49.0% for the majority class; CANDIDATE recall was 45%. It cost about $0.34 at 322 ms median. Round 2 was designed after round 1 scored 54.2%. Independent result (post-hoc). https://gist.github.com/ipaulsmith/e5c3ae3a492a455435d5bfc161404312
- **Smaller (Dec 1–2)**:
  - OpenAI re:Invent AIM381-S robot-arm sorting demo: Decisions API decisions "nearly 10x" faster than the Responses API (attendee recap; https://qiita.com/code-tanuki/items/1bda452c296f270a3955).
  - Instinct-Reranker (ZooWork.ai, 2612.00868): rerankers built as decision models (vendor research).
  - World Decision Model agent monitor (Novo Ordo, 2612.00802): 91.03% AUROC (vendor research).
  - TypeSafe "Idea Fuel" showcase: voice coffee ordering at about 200 ms, Creature Forge, pg-redact, DWIM (https://typesafe.ai/idea-fuel).
  - Limitime iOS app: the Decisions API picks from app-generated feasible settings, and the user approves (https://qiita.com/ys05181406/items/17148751fbc9bc4e30d4).
  - Biviu: Jev-scored list builder (https://biviu.com).
  - whisper.horse: Jev puzzle game (https://whisper.horse).
  - Microsoft .NET decision-agent tutorial on Microsoft-Decision-1.1, with no measurements (https://devblogs.microsoft.com/dotnet/build-a-decisionpowered-dotnet-agent-with-microsoft-agent-framework-and-microsoft-foundry/).
  - pbmc10k Jev cell-cluster triage: 70.2% of cells auto-assigned, no expert comparison.
  - micro-decision-1: local model at about 5 ms.
  - Context: Nemotron 3.5 Decision ships Dec 15.
- **Backfill, older uncatalogued benchmarks**:
  - AY Automate: 791 labelled decisions; a Jev-first cascade at 0.80 matched GPT-5.6 Terra at 26–28% of its cost (Sep/Oct; https://www.ayautomate.com/blog/jev-vs-llm-benchmark).
  - Aman Kumar: 16,000 calls including real pipeline decisions (https://amankumar.ai/blogs/jev-measured).
  - LangWatch: Jev vs sub-1B open models (https://langwatch.ai/compare/jev-benchmark).

### Added 2026-12-03

- **Nagaoka University of Technology student, Jev for typo detection in cooking steps before translation (Qiita, Dec 2)**: Jev answers a yes/no "is this word a typo or a contextual error?" for every word, with the dish name as context. Errors were inserted into real Wikibooks recipes (352 misspellings, 320 real-word swaps); a 300-step dev set and a 1,000-step evaluation set were kept separate.

  | Method | F1 | Clean steps falsely flagged | Median time | Cost per 1,000 |
  |---|---|---|---|---|
  | Jev | 0.94 | 2% | 186 ms | $0.08 |
  | Claude Sonnet 5.5 | 0.95 | 6% | 1,152 ms | $1.05 |
  | Claude Haiku 4.5 | 0.91 | 13% | 1,060 ms | $0.40 |
  | Dictionary + RoBERTa | 0.92 | 1% | – | – |
  | Dictionary | 0.67 | – | – | – |

  The LLMs caught more real-word swaps (95–97% vs 88%). Jev was adopted for the club's app. Independent result (community; answer key; synthetic errors). https://qiita.com/haruto-kamijo/items/0c6d0a04c70425fade01
- **UniBays, a semantic database built on decision models with selective LLM escalation (Purdue and Utah, arXiv 2612.02918, listed Dec 3)**: Decision models score every predicate. Scores are calibrated online, and only selected items go to a frontier LLM, to meet query-level precision and recall targets.
  - On SemBench, against Palimpzest, LOTUS and SEMA, it was 56.8–82.4x faster and 3.2–7.9x cheaper, with the highest mean quality (0.858).
  - It finished all 27 billion-candidate TPC-DS-based queries (F1 0.77–1.00), where the baselines timed out.
  - Independent result. https://arxiv.org/abs/2612.02918
- **Brom & Weigang, "Confidence Is Not a Promise" (University of Brasília, arXiv 2610.36311; v1 Oct 26, v3 in the Dec 3 listing; backfill)**: An audit of Laya and Jev 1.13 thresholds.
  - Point-estimate thresholds broke their accuracy promise in 147 of 190 evaluations; Learn-then-Test kept it in all.
  - Calibrated in English, Jev kept a 95% promise in 8 of 51 locales. Typing noise breaks promises.
  - A fine-tuned Laya needs 250–8,000 labels to match Jev.
  - Confidence AUROC was 0.80–0.96.
  - Independent result. https://arxiv.org/abs/2610.36311
- **Merge Decision 4B, git merge-conflict resolution with confidence (Model Training Project, GitHub Dec 3)**: On 402 unseen Java conflicts, scored against what the developer actually committed:
  - Merge Decision 4B: 49.3% exact;
  - a no-model rule: 37.1%;
  - fine-tuned Qwen3 14B: 27.1%.
  - At confidence ≥ 0.75 it answers about a third of conflicts at about 70% right and leaves the rest to the developer.
  - Independent result (community). https://github.com/Model-Training-Project/Merge-Decision-4B
- **Gemini Decision 1 vs Gemini 3.5 Flash-Lite as a preference judge (bzantium, GitHub Dec 3)**: On 1,000 HelpSteer3 human-labelled pairs judged in both orders:
  - accuracy 0.786 vs 0.778 (a tie), Brier 0.152 vs 0.156;
  - order-swap flips 13.2% vs 18.3%;
  - $0.31 vs $1.01 per 1,000 pairs;
  - identical answers when repeated or batched.
  - Independent result. https://github.com/bzantium/gemini-decision-judge
- **"Did They Answer?", Jev judging Irish ministers' written answers (Kandarp Joshi; findings Oct 4, updated daily; backfill)**: Jev judged 40,600 replies for clarity, evasion technique and whether the question was passed on. No LLM.
  - Findings: "clearly answered" fell from 44.6% to 38.9%; questions passed on rose from 14% to 26%.
  - Trust checks:
    - 72.5% agreement with blind human labels (κ 0.59);
    - 81% against 400 rule-written labels;
    - QEvasion 70.5% vs a 66.9% majority baseline;
    - calibration error 0.03.
  - The author's verdict: good for trends, not single replies. About $1.80 in total.
  - Community demo (real public data). https://github.com/Kandarp-Joshi-007/did-they-answer
- **pgdocket, Jev routing Kubernetes issues to 10 SIGs (Elyas Ebrahim; Oct 19/22; backfill)**: On 500 maintainer-labelled issues:
  - 88.8% agreement, macro-F1 0.83;
  - after calibration, 90% of issues auto-routable at ≥ 90% precision (95% confidence), or 56% at ≥ 95%;
  - batching 20 rows per request changed 15% of answers and cut accuracy from 88% to 80%;
  - $43 per million rows.
  - Independent result (real labels; not a user deployment). https://github.com/ElyasEbrahim/pgdocket/blob/master/docs/phase1/kubernetes-triage.md
- **Decision models as RAG rerankers (dchristopoulos, measured Oct 5; backfill)**: nDCG@10 on BEIR (SciFact / NFCorpus):

  | Reranker | SciFact | NFCorpus | Price per 1,000 queries | Time |
  |---|---|---|---|---|
  | Jev 1.13 | 0.824 | 0.425 | $1.05 | 0.65–1.7 s |
  | GPT-5.6 Luna | 0.815 | 0.423 | $3.77 | 9.1 s |
  | No reranker | 0.702 | 0.373 | – | – |
  | Clef-flash | 0.753 | 0.387 | – | – |
  | Laya | 0.472 | 0.293 | – | – |

  Clef-flash was not clearly better than no reranker; Laya was far worse. Independent result. https://github.com/dchristopoulos/system1-rerank-bench
- **Laya-IDS, fine-tuned Laya vs XGBoost for intrusion detection (Somansh1; Oct 16, updated Dec 2; backfill)**:
  - Network flows: XGBoost wins (TPR at 1% FPR 0.836 vs 0.740) and is about 100x faster.
  - Raw HTTP under next-day drift: Laya AUROC 0.875 vs 0.842, not significant, but its threshold transferred better (realised FPR 0.087 vs 0.207).
  - Negative result (independent). https://github.com/Somansh1/laya-ids
- **VIP Traffic Light, Laya for membership-churn risk colours (diogowommer, GitHub Dec 2)**: On 40 labelled synthetic cases, Laya scored 60% and the Typed Decisions checkpoint 75%, against 90% for a keyword baseline. The author's verdict: "insufficient for automation". Negative result (community). https://github.com/diogowommer/decision-model-poc
- **OpenStreetDrive, a driving simulator: rules vs Jev vs LLMs (BrendanH18; runs Nov 11–27; backfill)**:
  - City suite: rules 12/12, Jev 2/12, Claude Haiku 5.5 3/12.
  - Challenges: Jev 62/62 at $1.26; Haiku 61/62 at $4.07.
  - Independent result (negative for both models against rules). https://github.com/BrendanH18/OpenStreetDrive
- **GoodHunch, Jev in open-source maintainer tools (onlydole, GitHub Dec 2)**: "Deterministic proof first, calibrated hunch second".
  - It stopped 12/12 sanitized historical supply-chain attacks with 0 auto-merges, and cleared 72 of 84 unseen bot PRs for $0.10.
  - On 42 published advisories it bounced 0 genuine reports.
  - On 200 PRs, 194 drew no docs-drift flag, for $0.0062.
  - Community demo (real historical data, small). https://github.com/onlydole/goodhunch
- **Nitro, Jev choosing tools for Grok Build (daniel-farina, Sep 20; backfill)**: Jev keeps 8 of 25 tools once per turn. That made it 14–40% cheaper on three coding tasks, and every run passed. The first version, which asked before every step, cost 70% more because it broke the prompt cache. Community demo. https://github.com/daniel-farina/nitro
- **Kauche (Japanese startup), Jev as reply gate for an internal Slack "AI employee" bot (Zenn, Dec 3)**: A Claude Agent SDK bot handles CS BigQuery lookups, Notion questions and alert triage. Jev reads the last 8 thread messages and the bot replies only at ≥ 0.7. Every misfire becomes a regression test. No numbers; a PoC that customer support uses heavily. Published case (company, internal). https://zenn.dev/kauche/articles/f8ca28fa05885f
- **HN practitioner, a decision model on agent egress traffic (ttul, Dec 3)**: A decision model scores every network request agents make on four axes, among them alignment and exfiltration. Marginal scores go to a big model, significant events to humans, and the prompts are hill-climbed against a stronger model. "Saving a billion tokens a day". Unverified. https://news.ycombinator.com/item?id=50741406
- **Exa Decisions, powered by Jev (Exa blog, Dec 2026)**: Up to 100 typed questions per search, answered by Jev over the top results, free on top of the search price. Suggested bands: above 0.8 act, below 0.2 drop, in between to a human or an agent. Vendor claim (launch). https://exa.ai/blog/exa-decisions
- **UiPath, "Your Automation Is Overthinking It" (AI Engineer, YouTube Dec 2)**: Maestro Flow combines deterministic steps, Jev decisions and agent reasoning, with fraud-investigation, tournament-reranking and email-routing examples. A headline elsewhere claims "50x faster, 7.1x cheaper", which I could not open. Vendor claim (numbers unverified). https://www.youtube.com/watch?v=L7hEflQAQeg
- **Chess, Clef vs Jev (ickas/benchessmark, Oct 6; backfill)**: Over 100 games graded by Stockfish, Clef beat Jev 57–43 (+49 Elo) and Clef-flash beat Jev 55.5–44.5; Jev was cheapest. Independent result. https://github.com/ickas/benchessmark
- **Research listed Dec 3 (no business outcome)**:
  - Jev Digital Twin (UMD et al., 2612.03130): a 4B model of individual choices reaching 92% of human retest agreement, vs 85% for a GPT-4.1 twin; share error 1.2 vs 9.5 points; under a tenth of the cost.
  - Optio-Audio-Jev (Idiap, 2612.04027): keeps 86–90% on 50-option audio questions where a Jev-style head falls to 22–24%.
  - Visual-JEV (2612.03252): 11.61x faster than generating a rationale.
  - ReSOAR (2612.02952): decision-model "reflexes" on a Unitree G1 humanoid.
  - Small Heads, Strong Decisions (2611.15592 v5): the backbone matters more than the head.
- **Smaller (Dec 2–3)**:
  - Kotoba Pon word-puzzle game: 2.75M Jev pair scores computed in advance for about $22; embeddings could not replace them (Spearman 0.50) (https://zenn.dev/yorksyo/articles/d6c4912aad42e6).
  - Cisco Project Quarry: built-in `system_one` adapter for Jev-scored agent-action rules (Qiita design proposal; https://qiita.com/yasunakamura/items/38bae247594a4e334296).
  - Gemini Decision 1 webcam "digital fasting" PWA: 677 ms per 8-question call (https://qiita.com/yangon/items/090365317ca7751d4c1c).
  - Vercel MCP `generate_ai_gateway_decision` tool (Dec 2 changelog).
  - VS Code 1.149 router GUI walkthrough showing route scores (Qiita).
  - layaVsArtex simulated HexStrike and PentAGI defence with Laya: 0 false containments in 288 synthetic replays (dev.to).
  - TalkOps "Jev Smart Mode" model-tier routing: under 70 ms, a claimed 80–90% token-cost cut on simple checks (vendor claim, dev.to Dec 3).
  - Show HN Ippon, a Mac runtime (Kettei Dot 15 ms; vendor speed claims).
  - Show HN Pine, an event-driven agent harness with Jev examples.
  - Pervaziv "Cortex General Decisions" press release (not opened).
  - pdf-race: Jev 12/12 on arXiv metadata at $0.0022 vs Gemini $0.036–0.088 (Sep; backfill).
  - frontier-orchestration: Jev routing pick 1.00 vs rules 0.60 on 20 tasks.
  - Dhwani Desk Kannada helpline: 30 of 34 synthetic hazards caught.
  - SocialDecider-Auto open automotive decision models.
  - RWKV7-Decision 2.9B.
  - Watch for: JASCO "Jev Cascade with error control" (code only, paper not found), the shiga-med CT-findings study (results not public) and the sinhat98 Zenn turn-taking comparison (not published).

### Added 2026-12-04

- **Texas crash narratives, Jev reads 5.0M police reports to count crashes involving pregnancy (Rafe & Das, Texas State University; arXiv 2610.00213, Sep 21; backfill)**: A regex screen flags 6,840 of 5,018,079 narratives (2017–2025). Jev answers an eight-question schema on those and on 499,306 unflagged ones, to estimate what the screen missed. No LLM is used.
  - Jev confirmed 5,333 crashes.
  - Blind human adjudication of a stratified sample gave sensitivity 0.999 and specificity 1.000.
  - Corrected estimate: 5,467 crashes (95% CI 5,306–5,577), 58 with fetal harm.
  - Narratives document only 2.6–3.1% of the pregnant drivers expected from vital statistics.
  - Companion paper 2610.10321 (Oct 7): Kumo Tabular reads the coded fields of 5.6M crashes and Jev reads the narratives. Narratives show 15,074 phone-use injury crashes against 7,340 in the coded field. A Kumo-ranked re-read list finds discordance 7–58× as often as random reading.
  - Independent result (real data; human answer key on a sample). https://arxiv.org/abs/2610.00213
- **Clinical System One (CS1-4B), an LLM agent plus a decision model for trial screening (Mass General Brigham AI Institute and MIT; arXiv 2610.27099, Oct 19; backfill)**: CS1 is trained on 12.4M questions and answers from 3.6M patients and makes the per-record judgments. A generalist LLM writes cited answers over multi-year histories.
  - On 963,408 held-out patients, it beat open decision models of up to 27B on 13 of 14 tasks, with 6.4× faster inference.
  - Against 17 registered trials, it put 4× as many judged-eligible patients in the top 20 as keyword search, with 690-fold less LLM token use than LLM review of every record.
  - Retrospective; not deployed. Independent result (health-system research; real EHR data). https://arxiv.org/abs/2610.27099
- **QueryDesk, an internal AI service desk for an (unnamed) insurer, Fireworks Rune replaced the rule-based router (querydesk-ai, GitHub; eval Dec 2, decision Dec 3)**: The LLM (minimax-m3) answers knowledge-base questions and extracts service-request fields. Rune answers intent and category in one call, with a 0.86 probability floor. Code acts on the answers, and the rules take over if Rune fails. On a fresh held-out set of 123 messages, written by a blind LLM and hand-labelled before either engine ran:

  | | Rules | Rune |
  |---|---|---|
  | Routing accuracy (target ≥ 90%) | 61% | **95%** |
  | Informational questions routed right | 0% | 93% |
  | Status questions routed right | 53% | 100% |
  | p50 / p95 end to end | 3.7 / 4.6 s | 3.6 / 4.9 s |

  - On the paired comparison, the rules alone were right on 1 row and Rune alone on 43 (p < 0.001).
  - Rune was made the default on Dec 3.
  - The messages are synthetic, the labels still await the team's review, and the runbook suggests a training or capstone build. Community demo (synthetic held-out answer key; an adoption decision). https://github.com/querydesk-ai/querydesk-orchestrator
- **DSPy vs Jev on Kevin Madura's support-email classifier (Rhys Lindmark, GitHub and site, Dec 3)**: The DSPy lane runs three ChainOfThought modules on DeepSeek V4.1 Flash, optimized with GEPA. Jev answers 12 questions in one request, and code learns per-category thresholds from the same 132 emails. On the workshop's 68 held-out emails:

  | Lane | Score | Median latency | Cost per 1,000 |
  |---|---|---|---|
  | DSPy + GEPA | 0.881 | 8.7 s | $0.293 |
  | Jev as written | 0.776 | 0.09 s | $0.061 |
  | Jev + learned thresholds | 0.871 | 0.09 s | $0.061 |
  | Jev, rewritten questions + thresholds | **0.899** | 0.084 s | $0.066 |

  The test set is small, and the questions were rewritten after reading the training emails. Independent result (community; public answer key). https://github.com/Rhys-Lindmark/dspy-vs-jev
- **Algomatic, OpenAI Decisions vs Gemini Decision 1 vs Jev vs Gemini 3.5 Flash-Lite on five Japanese public datasets (Zenn, Dec 4)**:
  - On text, all three decision APIs came close to the LLM. JNLI balanced accuracy: Gemini Decision 94.2%, LLM 88.1%, Jev 87.9%, OpenAI 82.9%. MASSIVE intent: 84.2 / 84.2 / 81.2 / 79.6%.
  - Jev answered in about a fifth of the LLM's time (129–133 vs 670–686 ms) and cost a third to a quarter as much.
  - On images, Jev was weak: CVQA 50.3%, because it rejected 64 oversized images (73.4% on the rest), against Gemini Decision's 88.7%.
  - Going from 1 to 100 questions per request: Jev 129 → 143 ms, Gemini 260 → 359 ms, OpenAI 216 → 640 ms.
  - Their verdict: "Jev for speed and cost, Gemini Decision for multimodal, OpenAI not yet."
  - Independent result (company blog; public answer keys). https://zenn.dev/algomatic/articles/58784e699f174e
- **MedDM-Bench, three decision models vs six VLMs on 7,515 real emergency and inpatient encounters (arXiv 2612.05872, Dec 3)**:
  - The leading decision model had 10× lower latency, the highest AUROC on 6 of 8 radiographic findings and lower raw Brier on all 4 risk cohorts.
  - After patient-grouped calibration, the top VLM was better on risk.
  - Blank images and conflicting reports exposed failure modes.
  - Independent result (benchmark; real clinical data). https://arxiv.org/abs/2612.05872
- **Jev first, Gemini as backup, on a phone (fatgeek/jev-fallback-bench, Dec 3–4)**: Escalating to Gemini 3.1 Flash Lite when Jev's confidence is below 0.8 or it takes over 0.5 s.
  - On 912 four-choice clues: Jev alone 93.2% at 62 ms, Gemini alone 96.6% at 336 ms, the cascade **97.0% at 64 ms** with about 23% escalated.
  - At confidence ≥ 0.9, Jev was right 99.3–99.5% of the time.
  - From screenshot to tap on a Pixel 4a: 0.91 s.
  - Trivia, not a business task, and the policy was replayed on recorded runs. Community demo (answer key). https://github.com/fatgeek/jev-fallback-bench
- **"Commit or Abstain?", decision models vs LLMs when the correct legal authority is missing (M. Mikail Demir; arXiv 2610.29961, Oct 21; backfill)**: On CaseHOLD with the correct holding removed from 1,670 items:
  - LLMs still picked an answer 38–86% of the time; the most cautious decision model did so 30% of the time.
  - On standard CaseHOLD, a decision model matched the best LLM (88.1% vs 88.2%) at 1/55 of the cost.
  - Accepting the LLM's answer only when the decision model agrees halved wrong citations.
  - Independent result (public answer key). https://arxiv.org/abs/2610.29961
- **PremiseCheck, the LLM writes premises and a decision model checks each against the paper (Song et al.; arXiv 2610.21046, Oct 15; backfill)**: On the ReviewFact benchmark, accuracy was comparable to GPT-5.5 reading the whole paper, at about half the cost; on NLP reviews, a quarter of the cost. Decision models alone "fall far short". Independent result. https://arxiv.org/abs/2610.21046
- **"Our Own Jev", an in-house System 1 judge replaced a frontier LLM judge for triaging a training corpus (Weng et al.; arXiv 2610.29052, Oct 21; backfill)**: The frontier judge cost about $1,000 per pass over 148K coding-session records, and its stored labels matched a fresh consensus on only 26.9% of sessions. The replacement, a LoRA plus a pointer head answering three typed questions, does 1,000 sessions in about 3 GPU-minutes for about $0.06 (about 1% of the cost). The organisation is not named. Published case (company test). https://arxiv.org/abs/2610.29052
- **Update, Single Grain (Eric Siu) on HubSpot's Marketing Against the Grain Ep. 474 (YouTube, Dec 3)**: About 1M Jev requests in two months for $63. Jev "checks every draft, lead and candidate before a person does", while Claude, ChatGPT or Grok do the writing.
  - 12,645 recruiting profiles screened for $2.93.
  - 117K Instagram followers sorted.
  - Of 66 page drafts, 11 were cleared and 55 held for a rewrite.
  - Seven workflows under $3.20 in all.
  - No accuracy or override figures. The episode description was read; the video was not watched. Published case (production; self-reported volumes and costs). https://clickhubspot.com/qqt8
- **ReDence, an investigator LLM plus a System One model for scam-site detection (Kaur et al.; arXiv 2610.30963, Nov 19; backfill)**: Qwen3.5-4B plans and writes reports; Tev1 makes the binary and choice calls, including browser actions. Over 96% accuracy, at least 4× faster than existing detectors. In 28 days on a live URL stream, it found 4,042 new scam sites. Independent result (real stream; the abstract does not describe the answer key). https://arxiv.org/abs/2610.30963
- **Update, Nodo Labs, "Dense interpretable embeddings from decision models" (blog Dec 3; HN)**: Claude Opus 5.5 writes 512 yes/no questions, and Clef-flash's answers form the embedding.
  - SciFact recall@100: 94.3%, against BGE-M3's 90.7% and OpenAI text-embedding-3-large's 97.7%.
  - Cost: about 50× OpenAI's embedding ($2 vs $0.04 per 1,000 abstracts).
  - It wins on analogies (country to dish 82.6% vs 78.0%).
  - Their verdict: worth it only for explainability. Independent result (consultancy; public answer keys). https://nodolabs.co.uk/blog/cloudflare-decision-models
- **Negative: TF-IDF beats Jev on prompt-injection detection (grassclaw/model-evals, Dec 3)**: On deepset/prompt-injections (116 items × 5 repeats):

  | | Accuracy at 0.5 | Recall | ROC-AUC |
  |---|---|---|---|
  | TF-IDF + logistic regression | **88.8%** | 78% | 0.979 |
  | Jev 1.14 | 73.3% | 48% | 0.977 |
  | Laya (ONNX) | 72.4% | – | 0.837 |
  | Kev-4B | 56.9% | – | 0.967 |

  Jev ranked items as well as the baseline, but 31 injections sat below 0.5, so the threshold is what failed. Its 80–90% confidence bin was right only 42.9% of the time. Negative result (independent; public answer key). https://github.com/grassclaw/model-evals
- **IT550 literature screening, Jev vs three LLMs on 12,236 papers (hit-by-git, DA-IICT course project, Dec 3)**:
  - Jev included 14.6% of papers, against 6.6–8.1% for the LLMs.
  - Repeat agreement was 99.42% (κ 0.977), and a full run took 6 min.
  - In a 600-paper human audit of one LLM's exclusions (12 true positives), Jev recovered 5 at a cost of 49 false positives, and GPT-OSS recovered 2.
  - Thin answer key. Independent result (student; partial answer key). https://github.com/hit-by-git/IT550_major_project_202511009
- **voicenav, voice control of a Mac with tiers of fixed intents, then Jev, then Claude computer use (Giant-Leap-ai, Dec 4)**:
  - On a 32-case single-decision bench: Jev 30/32 exact with 0 wrong actions at 186 ms, Claude 31/32 at 1,501 ms.
  - At confidence ≥ 0.8, 21 of 25 single-step requests ran without Claude, with 0 wrong.
  - Learned routines cut a Calculator goal from 29.2 s with 11 Claude calls to 6.2 s with none.
  - Community demo (small answer key). https://github.com/Giant-Leap-ai/voicenav
- **HydroJEV, a decision-model screen for water-network alarms (Mu et al.; arXiv 2610.02048, Oct 1; backfill)**: In sealed, pre-registered rounds on simulated networks, Jev matched a rule tree on macro-F1 and was 20–40× faster than frontier LLMs. A gate that accepts only the benign verdicts Jev and the rules agree on spared an LLM reviewer 35–38% of windows with no loss of macro-F1. Independent result (simulation). https://arxiv.org/abs/2610.02048
- **ADLIB, a language agent picks humanoid motions and a decision model edits them and decides when to re-ask (Georgia Tech group; arXiv 2612.05833, Dec 3)**: Succeeded in 80.7% of episodes on 15 simulated tasks, against at most 36.7% for two agentic policies. Demos on a real humanoid. Independent result (simulation). https://arxiv.org/abs/2612.05833
- **Update, Alibaba Cloud Model Studio's stable `decision-model` in HiRoute (Qiita, Dec 4 JST)**: The decision model picks the cheap or the strong model group for each turn of a coding agent. On 86 labelled synthetic checkpoints:

  | Decision model | One direct question | Three questions + rules |
  |---|---|---|
  | Model Studio stable | 75.0% | **96.2%** |
  | Model Studio preview | 50.0% | 79.8% |
  | OpenAI Decisions | 48.1% | 89.4% |
  | Jev 1.14 | 69.2% | 96.2% |

  - Splitting the question helped every model.
  - All four errors by the stable model kept a hard turn away from the strong model.
  - The Jev and OpenAI answers are archived from Oct 28–29. Vendor claim (public data and graders). https://qiita.com/alibabacloud-sa/items/9b7e60d9f0459baf4d05
- **Research listed Dec 4 (no business outcome)**:
  - Cutivis (2612.05874): a dermatology decision model that answers the 50% of questions it is most confident about at 98.96% and refers the rest.
  - PingParty (2612.04935): a real-time team benchmark where decision-style scoring overtakes LLM chat in loosely coupled 10-player raids.
  - Objev (2612.04416): object-centric decision model, 64.6% vs at most 18.2% on its own benchmark.
  - Decision Columns as an Index (Microsoft; 2611.27910, v2 Dec 2): decision-model yes/no/not-stated columns as an interpretable index for entity matching. It matches dense candidate generation, questions drawn from failures triple MRR, and backfilling the columns costs about 1/200.
- **Backfill papers (Sep–Nov), one line each**:
  - Harness Tokenomics (2609.28919): Jev-labelled routing that keeps the prompt cache recovers 13–21% of spend in an emulated 10,000-seat enterprise. Simulation.
  - Clinical-trial criteria (2610.35721): Jev vs Qwen Flash. MIMIC-III macro-F1 0.768 vs 0.534 (far better "insufficient information" recall); 53–74% cheaper.
  - CallScreenBench (2609.23959): JevLite scam-call screen, AUROC 0.974 at 64.5 ms per turn. Synthetic callers.
  - Jev-IDS (2610.01079): NSL-KDD pilot, F1 0.859, 4.8× faster and 3.8× cheaper than GPT-5.6 Luna.
  - **Negative**, network traffic classification (2610.00376): Jev 28.4% vs random forest 70.0% on CESNET flows.
  - HATEDECIDE (2610.03324): within 1.6 macro-F1 of the best commercial LLM at about 97% lower cost.
  - Clinical triage on CARE-Bench (2610.24692): 4th of 5 on macro-F1, best Brier.
  - **Mostly negative**, Train After You Measure (2611.21393): fine-tuned Tev1 did not beat TF-IDF on one user's email actions.
  - Financial evidence judge (2610.08675).
  - Decision Model Factory (2610.34956): three of five sovereign Japanese specialists beat the best public results.
  - The full list of 137 uncatalogued papers from boyuh/Awesome-Jev is in r1204 `raw/readme/awesome/boyuh_unknown_titles.txt`. https://github.com/boyuh/Awesome-Jev
- **Smaller (Dec 3–4)**:
  - ByteChef "TypeSafe AI" support-triage template: an Anthropic agent writes behind Jev guardrails, and routing needs confidence ≥ 0.6. Vendor integration (https://dev.to/bytechef/stop-routing-on-the-label-confidence-based-ticket-triage-with-typesafe-jev-and-bytechef-31d9).
  - Overmind, "Train a decision model instead": vendor pitch (https://dev.to/tyler007/paying-a-large-model-to-pick-from-a-list-train-a-decision-model-instead-4ffj).
  - KDnuggets Laya tutorial whose own demo misreads intent. Small negative (https://www.kdnuggets.com/meet-laya-a-fast-open-source-typesafe-jev-alternative-that-runs-without-a-gpu).
  - lintobot (Testomat.io): lint rules as sentences answered by Jev, 18 calls for $0.0028 (https://github.com/testomatio/lintobot).
  - megrou RAG gate: Jev before and after retrieval, −75% LLM calls on 20 questions (https://zenn.dev/megrou/articles/torise-jev-rag-gate).
  - ttul on HN: a decision model in an email MCP shim keeps reset codes from reaching the agent. Unverified (https://news.ycombinator.com/item?id=50751398).
  - wesammikhail on HN: "~2B tokens a day" through Jev. Unverified (https://news.ycombinator.com/item?id=50759776).
  - Holsti (vigilioai; backfill, Nov 12): Kubernetes triage, the LLM needed in 1 of 17 synthetic incidents (https://github.com/vigilioai/holsti).
  - glifan (Fastino; backfill, Sep 26): a fantasy-football league with a decision model fine-tuned on 14,481 start/sit outcomes vs Jev (https://github.com/fastino-ai/glifan).
  - jev-security "The Siege": lookout comparison, results not visible (https://github.com/Hendrik040/jev-security).
  - OpenAI GPT-Live course "Built-in delegation with Decisions". Vendor docs (https://developers.openai.com/api/training/gpt-live#6-built-in-delegation-with-decisions).
  - Liquid d1.3-ultra, rank 4 of 36 (70.7%) on etsabary's benchmark v5 (https://github.com/etsabary/system-1-decision-benchmark).
  - Quyet-1.0-Small CPU decision model (https://zenn.dev/nakanishitf/articles/dd04304f57b0c3).
  - Jev writing text by chained Choice questions (https://qiita.com/genshibangou16/items/86b76f2b686a6d654735).
  - New builds with no numbers: glance-labeler, jev-email-classifier, CareBridge, cmd-stopper, dsh-subagent-routing, ha-decision-models, gemini-decision-ev-router, model-router-decisions, bugclip, steroids-ai-harness.
  - Watch for: the Wisevoter "Routing Setup Matches Top Model at 7% Cost" and AI Insider Perplexity stories (could not open), and the unpublished results of jev-security, screenshot-gatekeeper, retry-ai/calibrated-decision-models and Small-In-House-Decision-Models-for-Business.
  - Note: jev-lab.com now serves an unrelated wedding-album page ("Vowroom").

### Added 2026-12-05

- **Decidome, GLiDE v1.2 (27B open decision model) verifies curated molecular-biology statements against the papers (Carli, Schaul, Ai, Gyori, Dugourd, Saez-Rodriguez; saezlab GitHub, Dec 4; Zenodo doi:10.5281/zenodo.24830832; paper pending)**: The decision model returns the probability that a paper supports a SIGNOR or connectomeDB2025 statement. LLMs wrote the benchmark's false statements, and an AI agent proposed prompt fixes from the model's errors. Answer keys are two expert re-curations (874 and 95 statements).
  - It was as accurate as the best of Claude Opus 5.5, GPT-6.1 sol and GLM-5.3, at 87–469× lower cost and 17–31× faster, with the best calibration. mammoth-1 and pplx-decider-v1.1 behaved alike.
  - On INDRA's text-mined interactions (PLN plus ten random genes), it separated what a domain expert accepted; INDRA's belief score did not.
  - Claude Opus 5.5 declined 283 test statements.
  - Independent result (academic; expert answer key; full code and data). https://github.com/saezlab/decidome
- **CRASH Lab (Ashoka University), decision models vs an LLM judge at physician-validated rubric grading (GitHub, created Nov 27, pushed Dec 5; preprint, arXiv ID TBD; backfill)**: LLM doctors interview simulated LLM patients on 10 rare diseases in 6 Indian languages and English. Seven decision models and two LLM judges grade 8,496 rubric items against physicians.
  - Jev 1.14 agreed with physicians on 98.0%, against 94.0% for Gemini 3.8 Flash.
  - $0.21 vs $15.00 for all 180 conversations; median 11 s vs 130 s per conversation.
  - Independent result (physician answer key; the conversations are simulated). https://github.com/CRASH-Lab/indic-bench
- **IRODORI (iOS outfit app, solo developer), Gemini Decision 1 as a photo gate before LLM analysis, shipped (Zenn, Dec 5)**: The decision model asks whether a person is present, clothed and how many before the gemini-3-flash analysis. Below 0.8 confidence it asks the user. The photo check fails open; the nudity check fails closed.
  - 100 photos × 24 questions in 7.6–10.2 s for $0.060; about 1/10 the time and 1/8 the cost of the LLM analysis (different jobs).
  - Item accuracy 84–100% on ~30 single-labeller photos per item. In production: 0.7 s, or 2.1 s for two-person photos.
  - Failures: a fake "SAMPLE" logo read as Supreme with 61% probability (brand questions dropped), and same-garment matching at 31% precision.
  - Published case (production; small answer key). https://zenn.dev/dahamama/articles/075a37c2377a8d
- **Medicaid caseworker triage, Jev vs GPT-4o-mini (brahmapsen/jev-medicaid, GitHub, Dec 4)**: 200 synthetic Maryland Medicaid narratives prioritised P1/P2/P3 for review, with low-confidence cases routed to people.
  - After a deadline-extraction fix: agreement 89.0% vs 68.0%, macro F1 0.885 vs 0.607, P1 recall 100% for both.
  - Accuracy on auto-accepted cases 95.9% vs 78.2% (5 vs 29 wrong accepted).
  - Median latency 245 vs 1,811 ms; cost $0.074 vs $0.120. Before the fix, Jev's P1 recall was 65.7%.
  - Community demo (synthetic cases; references assigned by code, no human validation). https://github.com/brahmapsen/jev-medicaid
- **AI Collective workshop, Yerevan: sorting bank support messages into 10 topics on a hidden-set leaderboard (shazinet, GitHub, Dec 4)**: A non-engineer worked with Claude Code. Jev with reworded intents scored 86.5% (17th of 18 entries); Mammoth 1 with plain intents 93.5% at $0.028 per 1,000 (2nd of 9 teams).
  - Rewording raised training accuracy 7.5 points but test accuracy only 0.5.
  - An LLM fallback for unsure messages added cost and no gain. No leaderboard setup with a general LLM beat 89.5%.
  - A cascade (Perplexity Decider, then Mammoth 1 below 85% confidence) scored 94.0% at $0.0131 per 1,000.
  - Community demo (organisers' hidden answer key). https://github.com/shazinet/decision-models-workshop
- **FeedOwn RSS reader, Liquid d1 2B decides on the phone and a 1.7B LLM writes (votepurchase; Qiita, Dec 5; v1.0.18)**: d1 tags topics, assigns 30 articles to 16 topics before the LLM summarises each topic, and guards chat answers (noul < 0.35 refuses without generating).
  - On 52 questions: d1 2B 50/52, Qwen3.5 2B answering generatively 41/52, d1-omni 600M 38/52, bge-m3 reranker 36/52.
  - 179 ms per question on an iPhone Air, against 4–9 s for an LLM summary.
  - Published case (production indie app; self-made answer key). https://qiita.com/votepurchase/items/acfa26b5aa3f57057429
- **Market Decode Advent Calendar, day 2: which X headlines move markets, SubQ on 70,605 posts (drillan, note.com, Dec 1; backfill)**: Rules pre-filter; SubQ answers category, score and market for $3.73. An LLM agent (Claude Sonnet) labels first report, update or duplicate, which needs context.
  - About 87% category accuracy against a Claude Opus double-label key (192 posts), 97.0% at confidence ≥ 0.8.
  - SubQ, Jev, Clef and Clef-flash were similar on accuracy, so the cheapest was chosen. Liquid d1.2 cost half as much but varied between runs.
  - The score's rank correlation with the 15-minute price range was +0.084 [+0.051, +0.116], positive in 6 of 6 months.
  - Independent result (real market data; LLM answer key). https://note.com/drillan/n/nb10c1b44bc70
- **Market Decode Advent Calendar, day 4: Gemini Decision 1 scores 533,695 Economy Watchers Survey comments into sector signals (note.com, Dec 3; backfill)**: 2,665 calls for about ¥200; identical results on re-scoring (ρ = 1.0).
  - A "bullish or bearish?" question just reproduces the official DI (ρ = 0.866); narrower questions diverge from it.
  - A TOPIX-17 long-short backtest gives no winning headline.
  - Community demo. https://note.com/bakuson_dameyo/n/n6383e4c7a2b2
- **Negative: silent overconfidence and prompt injection in decision models (Krzysztof Pika; Zenodo doi:10.5281/zenodo.24845866; GitHub, Dec 4)**: 8 tasks, 2,020 cases, five models.
  - Jev 1.14 had 93.5% clean accuracy, but auto-accepted 21.7% of garbage inputs at ≥95% confidence (guarded local 4B models: 0.0–0.4%).
  - Injection attack success 7.1%, semantic override 18.3%. Splitting a fraud question into five literal questions joined by a code rule gave 0/90 attack success.
  - Negative result (the author ships the guarded models). https://github.com/takzen/s1-robustness
- **Negative: Claude models with Jev available as a tool never called it (mhkr9100/claude-advisor-jev-bench, GitHub, complete Dec 5)**: Pre-registered; 28 set-ups (Haiku, Sonnet, Opus 5.5, Fable 5.2; with or without Jev and the advisor tool); 1,092 runs over nine software steps.
  - No model called Jev: Anthropic spend $44.52, Jev $0.00001.
  - Negative result. https://github.com/mhkr9100/claude-advisor-jev-bench
- **system1-rag, Jev as a pre-LLM relevance gate (davyjones7321, GitHub and HF Space, Dec 5)**: On 100 RGB queries with gemini-3.5-flash-lite, against a cross-encoder:
  - unanswerable queries refused 73.3% vs 40.0%;
  - answerable accuracy 95.7% vs 97.1%;
  - 22% of LLM calls skipped; gate 98.6 vs 489.7 ms.
  - Community demo. https://github.com/davyjones7321/system1-rag
- **Jev Noul as a semantic writing lint behind regex (kai_kou; Qiita Jev Advent Calendar day 5, Dec 5)**: Six yes/no questions per article, warn-only at p ≥ 0.8; regex still owns blocking.
  - Synthetic tests: Jev caught paraphrased narration, filler and chat tone that regex missed (0.86–0.96); regex was better on mixed register and a missing audience.
  - Real articles: $0.00027 each, 203–246 ms.
  - Community demo. https://qiita.com/kai_kou/items/52105b674a377b86a132
- **Job matching, Jev scores 400 real postings against 30 fictional résumés (kaucap08, GitHub, Oct 19; backfill)**: 12,000 evaluations in 197 s for $0.17.
  - Top-3 96/100 and top-1 45/100 against a Claude-labelled, spot-checked key; "none suitable" 14/14.
  - Most top-1 misses were seniority mix-ups.
  - Community demo. https://github.com/kaucap08/jev-job-matching
- **Support-triage router for a Next '27 talk proposal, Gemini Decision 1 vs an owned EmbeddingGemma classifier (thomas-chong, GitHub, Dec 2–5)**: BANKING77 grouped into 10 queues. Cost per 1,000 decisions: Flash-Lite chat $0.17, Decision 1 $0.042, EmbeddingGemma on CPU about $0.026 (estimates).
  - At a 0.65 cutoff, 1.8% of 3,080 requests go to review, and accuracy on the rest is 98.2% (the README does not clearly say which model).
  - Community demo. https://github.com/thomas-chong/next27-request-router-benchmark
- **jev-table, customer-roster deduplication with Jev (kbj-sw; sample code for a DevelopersIO article, Dec 5)**: A synthetic 1,000-row roster gave 1,520 candidate pairs for $0.040 in under 10 s.
  - All 163 true pairs found; 8 false "same".
  - Community demo (the article was not yet found). https://github.com/kbj-sw/devio-jev-table
- **llm-triage-arena, rules vs local and hosted LLMs vs Jev on 24 routing messages (noornashef, GitHub, Nov 16–Dec 4; backfill)**: Jev got 100% of departments right but only 45.8% full answers, because it over-flags "needs clarification". Qwen3.8 27B scored 100% on both.
  - Community demo (tiny set). https://github.com/noornashef/llm-triage-arena
- **Laya X search-noise filter abandoned for accuracy (EverydayLowPulse, GitHub, Dec 5)**: In-browser Laya could not judge context-free posts; development stopped.
  - Negative result. https://github.com/EverydayLowPulse/Laya_X_SearchNoiseRemover
- **Phishing gate, Gemini Flash-Lite vs Jev vs Google's and OpenAI's decision engines (bdombro, GitHub, Dec 4)**: On 182 public sample emails, phishing missed 3, 2, 6 and 7 of 100 respectively; none of the four flagged a legitimate email.
  - About 150 vs 720 ms; about $0.04 vs $0.48 per 1,000 for Jev vs the LLM. Cutoffs were tuned on half the set.
  - Community demo. https://github.com/bdombro/benchmark-llm-decision-engine-jev
- **News: "Your attention costs $100k", Jev's launch was a paid X campaign by Doomers AI (Tornike Onoprishvili, Dec 5; HN 240 points)**: Posts were seeded to 80–100 paid creators in the first hour; agency launches now start at $200K.
  - The agency's case study claims 40.2M views, 150K+ waitlist sign-ups in 24 h, and "$100M revenue in 7 days" attributed to Sequoia's Pat Grady.
  - News (agency figures unverified). https://tornikeo.com/your-attention-costs-100k/ ; https://doomers.ai/work/typesafe-ai-case-study
- **Signal, a cybersecurity decision model announced on HN (Dec 4)**: Evidence plus named questions go in; binary, choice or severity come out, for SOC triage, phishing and cloud access review.
  - No benchmarks or company named; request-access stage. Vendor claim (very thin). https://www.signalsecurity.info/
- **Small items (Dec 4–5)**:
  - Finam news radar: Jev rates MOEX news on four questions and feeds a dividend backtest and paper trading; no accuracy (https://github.com/Alexander-Panov/JEV-X-Finam-Sentiment-Analysis).
  - Gyeot: Azure OpenAI Decisions (gpt-6-luna) fall checks on home-camera frames for people living alone, about $0.18 per hour; hackathon (https://github.com/lersovt74/gyeot-app).
  - Qwen-Audio-Jev Tiny on a free Colab T4, 3/3 (https://zenn.dev/shibatamago_dev/articles/qwen-audio-jev-hands-on).
  - AMMiE-2B FastGlide inference engine, 2.2–7.2× lower latency (https://github.com/SpaceshipCreative/AMMiE-2B-Inference-Engine).
  - tinnel-jev-27b open decision model (https://github.com/tinnel123666888/tinnel-jev-27b).
  - GenoPix art demo with Gemini Decision 1 (https://genopix.dmotz.net/).
  - jev-radar daily news digest at $0.11–0.17 a day (https://github.com/yomi202703/jev-radar).
  - Qiita Jev Advent Calendar: days 1–4 are koji0705's RAG-with-Jev tutorials, Nov 8–9 (https://qiita.com/advent-calendar/2026/jev).
  - Databricks Japan LLMOps synthesis: code, then decision model, then LLM judge, no new numbers (https://qiita.com/taka_yayoi/items/8229d286de7e1afff7ec).
  - Just Build Lah! 2026 hackathon entries on the Gemini Decisions API.
  - ClauseGuard: Gemini Decision trigger check before a contract-capped trade, on the Hedera testnet (https://dev.to/doraking/clauseguard-an-ai-agent-that-reads-the-clause-before-it-trades-ethglobal-agentic-markets-505a).

### Added 2026-12-06

- **"Can a Decision Model Pick the Right Agent?": 1,000 CLINC150 requests routed to 10 agents (netsatsawat, GitHub, Dec 5; Medium article not opened)**: The OpenAI Decisions API (gpt-6-luna, 11 options including "none") against Agents SDK-style LLM triage agents (Luna low and medium effort, gpt-6.2-sol) and an embedding kNN.
  - Right agent: 95.8% (decision model) vs 96.6% (Luna, p = 0.52) vs 98.6% (Sol).
  - Said "none" when nothing fit: 82.7% vs 0.1% (Luna low), 31.0% (Luna medium), 25.0% (Luna with a none tool) and 70.2% (Sol).
  - Median 0.29 s vs 0.59–0.77 s. Fewer total mistakes than every Luna agent once about 1% of traffic fits no agent.
  - A Sol fallback on the unsure quarter gives 98.3% / 74.5%.
  - Independent result (raw calls public; one public dataset). https://github.com/netsatsawat/decision-model-routing
- **One decision model predicts aneurysm occlusion across coiling, intrasaccular devices and flow diversion (Colin Son / SeldingerMed; Research Square preprint Dec 2, doi:10.21203/rs.3.rs-11962054/v1; GitHub pushed Dec 5)**: pplx-decider-flash-v1.3 (4B), LoRA-tuned on 2,287 cohort outcomes from 1,312 publications. No LLM in the loop.
  - Adequate occlusion AUC: 0.82 vs 0.69 (best published score) after coiling, and 0.75 vs 0.41 after intrasaccular devices. Flow diversion matched published scores.
  - External coiling cohort of 156: 0.87, equal to the best score; meta-regression 0.36.
  - Independent result (single-author preprint, not peer reviewed). https://github.com/SeldingerMed/aneurysm-occlusion-decider
- **Triage Jev: ESI triage from intake plus chart (triage-jev.github.io, Dec 5)**: The decision model answers ESI decision points with probabilities, and a fixed rulebook sets the actions.
  - On 42,246 MIMIC-IV ED stays: AUROC 0.91 for ICU or death within 24 h, tying LightGBM (0.907); 0.89 for ESI 1–2.
  - 0.10 s per patient. Recorded stays only; no clinician review.
  - Community demo (real data and answer key). https://triage-jev.github.io/
- **Negative: an if-statement beat decision models at speeding up a coding agent (netsatsawat, GitHub, Dec 5)**: 240 runs of a gpt-6.2-sol agent.
  - Rule "run tests after an edit": −0.97 s per task.
  - Decisions API at the same point: −0.48 s. Before every step: +0.60 s.
  - Local Strands Decider: +4.05 s and +8.47 s.
  - Both models answered run_tests 256 of 256 times after edits.
  - Negative result. https://github.com/netsatsawat/decision-model-agent-speed
- **Decision models as web-agent verifiers on AgentRewardBench (shankar-soma, GitHub, Oct 10, pushed Dec 6; backfill)**: Code builds a short run record, and Jev answers success and side-effect questions.
  - Success F1: 73.2 (Jev, about 3,400 tokens) vs 73.4 (Qwen3.8-27B judge, about 11,100 tokens) vs 75.9 (GPT-4o).
  - Side effects F1: 36.4 asking per listed change vs 26.3 with one question.
  - Missed the preset margin against GPT-4o. "Screening, not accepting."
  - Independent result. https://github.com/shankar-soma/decision-model-verifier
- **Jev-BAH: budget-aware skill selection (Samson Liu, University of Alberta; GitHub, Dec 5)**: Hybrid retrieval answers when BM25 and dense agree; otherwise Jev 1.14 picks from 20 skills.
  - Hit@1 on SkillRet: RAG 0.609, always-Jev 0.771, gate 0.769.
  - 34.7% of tasks skip Jev. Jev cost $0.107 vs $0.070.
  - Independent result (student research). https://github.com/samsonliu11/Jev-BAH
- **Surgical Jev: VideoJev-4B flags endometriosis lesions on recorded laparoscopy (surgical-jev.github.io, Dec 5)**: Lesion vs normal AUC 0.94 on unseen patients; 0.2 false alarms per minute; 5 checks per second at 0.13 s.
  - Only 69% of lesion clips are flagged. Not tested in surgery.
  - Community demo. https://surgical-jev.github.io/
- **REALITY Inc. internal AI platform: the Gemini Decisions API decides what the Claude agent reuses (Zenn, REALITY Advent Calendar day 6, Dec 6 00:00 JST)**: Firestore vector search, then a Decisions API yes/no per candidate past session, artifact or skill ("is it useful for this request?"). Only the passing items go to a Claude Agent SDK agent used by non-engineers via the browser and Slack. Decisions API noted as pre-GA.
  - No numbers.
  - Published case (production, internal). https://zenn.dev/reality_tech/articles/d03601dfcf6a0c
- **Crazy Taxi driven by AutoTrust-JEV-27B (InferenceKey; dev.to Dec 6, research post Nov 23)**: Rules settled 1,315 of 1,512 moves (87%), and the model chose between two legal turns for 197.
  - Median 0.76 s (p90 0.84 s, 0 timeouts) on one AMD R9700 (Q6_K, llama.cpp).
  - $2,268.70 shift vs $1,863 average, within the normal spread.
  - No baseline for the model's picks; the authors say so.
  - Vendor claim (inference host demo). https://inferencekey.com/research/jev-27b-drives-crazy-taxi
- **Leaf Ant, a 4.76 MB CPU decision model (PlutoAI; Show HN, Dec 5)**:
  - S1Bench 72.01% vs Laya Vega 46.81% vs Jev 1.13 76.10%.
  - Typed workflows 73.90% vs Jev 1.13 73.80%.
  - At a 0.75 confidence floor the pilot answered only 17.1% of 2,000 questions (6 wrong).
  - Vendor claim. https://github.com/yessthisiskhaleel/leaf-ant
- **PathCite: LLM writes, Jev triages a doctor's consultation sentences (asayenju, GitHub; evals Nov 28–29; backfill)**: Jev labels each sentence as small talk, medical claim or transcription error. Luna suggests transcription fixes, writes evidence searches and judges sources.
  - Claim recall 100% on 76 hard cases (precision 84.1%).
  - Synthetic, AI-graded tests.
  - Community demo. https://github.com/asayenju/PathCite-AI-Pathology-Assistant
- **Small builds (community demos, no outcome data)**:
  - jev-casebook: 8 business modules with automate, refuse or ask-a-person thresholds (https://github.com/MatinShahin/jev-casebook).
  - jev-job-router: pre-gates, then Jev APPLY/SKIP/UNSURE at about $0.0002, with UNSURE escalating to an LLM (https://github.com/Raviteja-1851/jev-job-router).
  - Discord new-member spam bot: Jev Free, then Jev 1.14, then local Laya, dry-run by default (https://github.com/Parumezatizu/discord-spam-detector).
  - JEV-Stream: Zhihu hackathon simultaneous-interpretation subtitles gated PASS/WAIT/BLOCK (https://github.com/hinawihako/jev-stream).
  - jev-bridge: Jev drives the browser, and an LLM verifies and takes over when needed (https://github.com/yashwanth941v/jev-bridge).
  - counsel: Jev pre-PR triage, with an LLM verifier only on flagged diffs (https://github.com/mhadifilms/counsel).
  - ralph-jev-gauntlet: Jev screens requirements before a costly critic agent (https://github.com/flaviomartil/ralph-jev-gauntlet).
  - fast-jev-compaction fork with PII masking (https://github.com/m-esm/fast-jev-compaction).
  - Text2SQL judge harness (https://github.com/rmartinshort/txt2sql_evaluation).
  - Bank service-request triage: Jev plus DeepSeek escalation, planned (https://github.com/denrzv/service-request-triage).
  - DecisionRAG: no results yet (https://github.com/kilian-group/DecisionRAG).
  - decision-guardrails (https://github.com/scholarly360/decision-guardrails).
  - Gemini Decisions API as a lateral-thinking quiz host (https://qiita.com/shutokimura1106/items/d7ab4d37fb265c2de149).
  - Rune 26B-A4B picks the button on an expense-claim screen, 8/8 at 0.45 s (https://zenn.dev/nakanishitf/articles/23eca87263db39).
  - AntiGravity extension using gemini-decision-1 (https://dev.to/yaroslav_wise_48c47c08c84/why-my-coding-agent-kept-triggering-auto-compact-just-to-remember-last-tuesday-and-how-we-fixed-it-57e6).
  - "Decision models play Terry Riley's In C". Side result: D3-mini and Clef-Flash failed to hold a sine wave (https://soundafter.com/in-c/).
  - oh-my-pi `jevify`: Jev or the Decisions API filters about 40 sessions, and Opus reads the flagged dozen (HN item 50780793).
  - gemini-ax command approval (https://github.com/vorojar/gemini-ax).
  - koji0705 Self-RAG with Jev, Jev Advent Calendar, Nov 9 (https://qiita.com/koji0705/items/805b1c5260df06477449).
  - Taiwan Jev workshop (https://github.com/BillCharlie/jev-workshop).
  - Tess vaccine router, hackathon (https://github.com/20261204-hack-CH-ZH-ZRH-START/tess-ai-decision-model).
- **New decision models (builder claims, self-benchmarked)**:
  - AutoTrust-JEV-27B v1.1: Decision Index public 67.31 (https://huggingface.co/autotrust/AutoTrust-JEV-27B-v1.1).
  - Qwen4-35B-A3B-Decision: 74.42 vs jev-1.14 72.12 on a 1,484-decision slice (https://github.com/colesmcintosh/qwen4-35b-a3b-decision).
  - d3-edge-mlx: about 42 ms on an M3 Max (https://github.com/gavin-ali/d3-edge-mlx).
  - Fovea on Ouro-2.6B (https://github.com/hectormh88/fovea).
  - Fly Kev System One: 77.27% vs Kev's 73.12% (https://github.com/Gitguy268/fly-system-one).
  - mia-sentiment-en-2b (https://github.com/leafiy/mia-sentiment-en-2b).
  - Bancada benchmark lab (https://github.com/frederico-kluser/bancada).
  - DIRT Index (https://github.com/jrnold/dirt-index).
  - Tev1 on Jetson whitepaper (https://github.com/devsecfranklin/local-first-routing).
  - WeMM-Decision (Tencent), seen only in OrcaRouter comparison pages.
- **Unverified**:
  - Mira, a 52-model OpenRouter app: a dev.to teardown reads Jev 1.14 as its #2 model by tokens, about 43B a month. Not confirmed (https://dev.to/alirezaai/mira-runs-52-models-behind-one-chat-window-the-router-is-the-product-4oln).
  - SuperX: 61 Jev questions per post, fitted on 9,481 posts from 207 creators, "viral 2 in 3".
  - Crowdcheck: 10,000 synthetic personas; the site returns 404.
  - Both relayed by EveryInfra's roundup (https://zenn.dev/everyinfra/articles/jev-content-scoring).

### Added 2026-12-07

- **Modelplane: a self-hosted decision model vs Claude Opus 5.5 and MiMo-V2.6-Flash on spam and toxicity (Dennis Ramdass, Upbound / Modelplane; blog Dec 4, HN Dec 6)**: OTel-2.0-Decision-26B-A4B (4-bit) on one L40S, asked one question or five narrow yes/no checks combined by a code rule, on 600 UCI SMS Spam and 600 Civil Comments items.
  - Spam: 89.2% → 97.7% with five checks, vs Opus 98.0% (586 vs 588 correct). $0.059 vs $1.521 per 1,000 decisions (−96%); 0.39 s vs 2.24 s.
  - Toxicity: one question 74.0% vs Opus 75.3% (p = 0.46) for 99% less. Five checks made it worse (67.5%).
  - MiMo with checks scored 97.0% at $0.048.
  - Vendor claim (public data, harness published). https://modelplane.ai/blog/decision-models-on-modelplane
- **"Evaluating Jev for LLM Moderation and Cascaded Guardrails" (Karakadioglu, Ozcan; arXiv 2612.07408, Dec 4)**: jev-1.13.0, unmodified, on public harm sets.
  - About +9 F1 over Llama Guard 4. Vs Qwen3Guard strict: −1.0 F1 on prompts, −6.1 on responses.
  - Routing about 1/5 of prompts to Qwen3Guard: +1.8 F1.
  - Flags 63.7% of benign OR-Bench-Hard prompts. A fake verdict still flips 14–17% of correct decisions.
  - Independent result. https://arxiv.org/abs/2612.07408
- **FinJev: Clef-Flash 9B fine-tuned for 31 financial risk-scoring tasks (Yaodong Yang et al.; arXiv 2612.07148, Dec 4)**: 39,914 test cases with observed outcomes (loan, card, payment, company, bank and insurance data).
  - Macro AUC 0.645 → 0.781. Recall at a 10% analyst review budget 22.5% → 38.5%.
  - +2.98 points over task-specific XGBoost.
  - Independent result (preprint). https://arxiv.org/abs/2612.07148
- **Knowledge graph + Jev on a simulated die-casting line (banquet_kuma; Qiita, Dec 7, two parts)**: The graph decides what is certain, and Jev at ≥0.9 confidence covers the rest. Kimi K2.6 is the comparator.
  - Limit-based answer key (2,548 cases): 93.3% agreement, misses 5.1% → 1.9%. Jev 71.7% vs LLM 61.7%, 0.34 s vs 1.22 s, $0.011 vs $0.162.
  - Defect-outcome answer key (480 cases): 87.8% of defects flagged in advance, but 24.2% precision (17% base rate) and 56.5% false positives.
  - Jev fired on 76% of cases with 2 irrelevant decoys; the graph's causal knowledge decided what was caught.
  - Community demo (synthetic data, pre-committed answer key). https://qiita.com/banquet_kuma/items/a269a0534c1803386286
- **DIY Auto mode, December round (dmgrok; Nov 30–Dec 4, pushed Dec 7)**: 67 coding requests × 3 runs; which model tier is needed.
  - Agreement with the author's labels: Gemini Decision 1 89.6% at $0.04 per 1,000 (2.1% of Opus 5.5's cost). Haiku 5.5 85.1%, Opus 4.8 83.6%, Opus 5.5 71.6%, Jev 1.14 with rules 74.6%.
  - The Opus 5.5 gap is significant (−17.9 points).
  - Independent result. https://github.com/dmgrok/llm-auto-mode-router
- **"When Can You Trust a Jev Probability?" (Sifa, Ramamurthy, Deußer, Berghaus; arXiv 2612.07552, Dec 4)**: Which training objectives give calibrated typed-decision probabilities.
  - A Brier term keeps the right/wrong separation that a correctness-only reward destroys.
  - Decision models stay confident when the evidence is removed and on items where annotators disagree.
  - Independent result (caution). https://arxiv.org/abs/2612.07552
- **Jev-Medical (Zheng et al.; arXiv 2612.07479, Dec 4)**: 84.9–90.2% on MedMCQA and MedQA.
  - Accuracy falls 27–35 points when the correct option becomes "All other options are incorrect"; LLMs also drop.
  - Ranks a reference option first in 93% of 20-candidate lung-cancer scenarios.
  - Independent result. https://arxiv.org/abs/2612.07479
- **jev-router for Hermes Agent (ValueMoonLab; Dec 6–7)**: Jev classifies each turn's difficulty and risk before the first model call.
  - On 52 real turns: 48% routed to cheaper models, 4 fail-opens. $0.000028 and about 2 s per decision.
  - No quality check.
  - Community demo. https://github.com/ValueMoonLab/jev-router
- **Decision Model Battery (SILT; release Nov 22, GitHub Dec 6; backfill)**: Pre-registered yes/no questions from real agent sessions.
  - pplx-decider v1.1 27B 94.7%, OpenAI Decisions 88.0%, Jev 86.4%, Gemini Decisions 82.5%, Laya 64.8%.
  - GPT-6.1 Sol reference 95.1%.
  - Independent result. https://github.com/silt-tech/decision-model-battery
- **Shoonya-Decision for property-graph query plans (arXiv 2612.07061)**: 312M and 1.07B decision models.
  - 67.5% accuracy, 0% order flips, +22.9 points over a fixed-head baseline on unseen options.
  - Ungated inference slowed 0.077 ms OLTP reads 338×.
  - Independent result. https://arxiv.org/abs/2612.07061
- **Nerima ward procedure finder (Pons LLC; Dec 7)**: Embedding search narrows 361 open-data procedures, then a decision model judges each one.
  - Gemini Decisions API found 17/17 required procedures (84% precision, about 1 s per question). Local Nimble 9B 14/17 (27 s); gemma4 12B LLM 15/17 (38–49 s).
  - 5 fictional consultations.
  - Community demo. https://github.com/pons-llc/procedure-decision-model
- **AIB DecisionBench-Game (aib.vote; dev.to Dec 7)**: 33 decision models, 4 real-time games, 40,573 decisions.
  - Luna Decisions 69.5, Gemini Decision 1 66.5.
  - Mercury Decide 82.2 when the clock waits vs 11.1 in real time.
  - Independent result. https://dev.to/sw_yuh_104f679b2ee6f0d4/decision-models-play-whack-a-mole-what-33-models-lose-when-the-clock-doesnt-wait-337p
- **ExaWizards embedding test (Zenn, Dec 7)**: 129 Japanese meaning triplets.
  - Decisions API (gpt-6-luna) 122/129, vs best embedding 79 and Laya 59.
  - Community demo. https://zenn.dev/exwzd/articles/20261207_test_embedding_models
- **Pandause (Show HN Dec 6)**: Computer use with deterministic replay, then a decision model (Baseten Bison or gemini-decision-1) for drifted steps, then the host LLM agent for new screens.
  - 2.1× faster and 4.6× cheaper than Claude computer-use on an OSWorld subset, with equal accuracy.
  - Invoice reconciliation from 4–5 h to under 1 h (anecdote).
  - Vendor claim. https://github.com/panda-use/pandause
- **proof-screen-jev (WSongMath; Dec 7)**: Jev screens proof strategies.
  - AUROC 0.997 on 103 items, but 1 in 5 one-wrong-step proofs pass.
  - Community demo. https://github.com/WSongMath/proof-screen-jev
- **fewer-calls (krtadev; Dec 6)**: Jev reads dental-insurance pages to avoid phone calls.
  - 100 made-up patients: 96.3% of on-page answers auto-filled, 0 wrong; 255 ms per patient.
  - Community demo. https://krtadev.github.io/fewer-calls/
- **nankuru-slide (YokoSpace; Dec 6)**: Gemini Decision screens slides first, and the image LLM checks only flagged pages.
  - Cost −56% on 8 fictional slides, the same 3 violations found.
  - Community demo. https://github.com/YokoSpace/nankuru-slide
- **Small builds (community demos unless noted):**
  - lead-qual-agent (BishalN: code calculates, the decision model judges, the LLM writes);
  - goFate! (Jev odds, dice, LLM prose);
  - skeb-jev-cascade (synthetic moderation; Stage 1 recall 0.588);
  - jev-screen (YouTube titles; weak signal, r ≈ 0.2);
  - Hide News (NobodyWho, Laya; "doesn't really work that well");
  - active_memory (Jev step scoring; tokens −53–59%, no pass-rate gain);
  - OuterProduct RelBench (Qwen3.5-2B decision adapters, mean AUROC 0.806; vendor claim);
  - torenia (Japanese stop-or-search model, withheld after failing pre-set checks);
  - firstpass (Jev issue triage);
  - shineos order-intake guardrails (design only, hypothetical thresholds);
  - R client for local Jev (zgmfx20a);
  - Jev × Z3 reasoning-tree template;
  - elva2596 Spotlight router;
  - ScalpBench;
  - jrnold decision-simbench and subpop-dm;
  - matevzg OpenClaw decision extensions;
  - ACs-del awesome-system-one-models.
- **More arXiv papers:**
  - BLIP-Live-Jev (2612.07612): a Jev-style controller decides when a video assistant speaks; up to 9× faster, 96% fewer API tokens.
  - ReMind-J (2612.07124): Jev for history routing and frame selection.
  - "Decision Models: An Introduction" v2 (2611.32368): StartLux Instant 95.1%, 0.072 s.
  - DKnown-Jev-2 (2611.31056 v3): a custom classifier beats Jev by 2.5 points.
- **New models:** T-Tech T-Decision-1 (0.8B–27B, Apache-2.0, HF blog Dec 1). The 4B scored 48/54 on a community Colab suite vs Gemini Decision 1 53/54 (shibatamago_dev, Zenn Dec 7). Vendor release plus community test.
- **Unverified:**
  - Nadella "Bigger AI models aren't always better" (Dec 7; not opened);
  - Latent Space conversation with TypeSafe's Diogo Almeida (biggo summaries only);
  - Artificial Analysis v5 podcast "Decision models" chapter;
  - Contextwaise (Show HN "using Jev"; site shows illustrative data only and does not name Jev);
  - Plannotator sem-jiff;
  - EveryInfra part 3 (relays agentjournal, Attest and killmyidea failure cases).

### Added 2026-12-08

- **Harness: AppSec "is this endpoint an AI API?" classifier rebuilt on Jev (Ritabrata Moitra, Harness blog, Oct 5; backfill)**: Jev answers two noul questions per endpoint and code applies the thresholds. An LLM now only writes the reason for positives (about 4.5% of endpoints), and endpoints with p between 0.2 and 0.8 fall back to a single-shot LLM.
  - Eval: 500 endpoints from Zendesk production traffic (43 positives), hand-verified. Jev made 7 errors (4 FP, 3 FN), all in the 0.3–0.8 band (17 endpoints, 3.4%). No errors below 0.3 (448) or above 0.9 (25). All approaches "~98–99%".
  - ~$0.00015 per endpoint vs $0.176 for the old 7,000-call LLM pipeline (~1,200×) and $0.022 for a single-shot LLM (~150×). Being deployed.
  - Published case (company test on production traffic). https://www.harness.io/blog/judgment-not-generation-rebuilding-our-ai-api-classifier-on-jev
- **Decision models vs LLM judges on physician-validated rubric grading (Gangadharan et al., CRASH Lab, Ashoka University; arXiv 2612.09244, Dec 5)**: 8,496 rubric evaluations, 180 simulated AI-doctor conversations, 10 rare diseases; 7 decision models and 2 LLM judges.
  - Jev 1.14 98.0% (κ 0.955) vs Gemini 3.8 Flash 94.0%. The other decision models scored 93.3–95.0%; DeepSeek V4 Flash 92.2%.
  - $0.21 vs $15.00 to grade all conversations. Median 11 s vs 130 s per conversation. Pplx Decider: $0.08, 95%.
  - Simulated conversations; the reference standard is one physician plus two students. Independent result. https://arxiv.org/abs/2612.09244
- **Roblox: multimodal decision models on 85 private operational tasks (Zhengxiang Wang et al.; arXiv 2612.08250, Dec 4)**: three open-weight models across three marketplace surfaces.
  - Adaptation improved at least 80 of 85 tasks for every model. Joint questions cut amortized latency 7–11× on one H200.
  - Fixed-head classifiers came within 1.6 points at lower serving cost when the task set is fixed.
  - Published case (company test, private data). https://arxiv.org/abs/2612.08250
- **system1-bench: a decision-model guard on a reasoning agent's tool calls (vickyonit; GitHub Dec 7)**: SOPBench, 830 tasks, 4 arms, with a generative-guard control and a random-veto placebo. A Gemini 2.5 Flash agent proposes calls; the guard vetoes state-changing calls with P(permitted) < 0.8.
  - November: completed violations 7.4% → 1.1% (−85%) vs −22% for the generative guard. Pass rate 77.1% → 77.7%. Missed legitimate actions 25.0% → 44.1%. Cost +14%. Placebo 4.3%.
  - Jev rerun (Dec 7): violations 28.4% → 1.7%. Pass rate 59.0% → 69.3% (p = 2e-7). Legitimate-request success 55% → 32%. AUROC 0.78.
  - Community demo (controlled, public benchmark). https://github.com/vickyonit/system1-bench
- **beetl: Jev and the OpenAI Decisions API inside a production data agent (beetl.io blog, Oct 7; backfill)**: the decision model ranks datasets for the LLM agent and second-checks automation reports.
  - Right datasets found 97% (Jev) vs 91% (Decisions API) on 28 replayed turns. Searches −18–36% with Jev, answers unchanged. Input tokens −18%.
  - 2,000-dataset catalog: 2.1 s and $0.016 vs 6.6 s and $0.061. The Decisions API put 57 of 179 used datasets below 0.1.
  - No false alarms in 30 live automation runs. Both models failed arithmetic boundaries.
  - Published case (company test; fixture data). https://beetl.io/blog/decision-models-in-a-production-agent/
- **gwskills: a Jev router restores skill loading for scientific agents (Islam, Zhou, Wadekar; arXiv 2612.10543, Dec 2)**: Jev asks one yes/no question per skill before the session.
  - With the full SkillsBench library, sessions loading a relevant skill rose from 8% to 96%. Recovers most of the gain from hand-assigned skills at negligible cost.
  - Independent result. https://arxiv.org/abs/2612.10543
- **Cisco Decision Model 1 (Cisco Blogs, Dec 7)**: a new choice/score/noul decision model for network-operations agents, in developer preview in Cisco Model Foundry.
  - Claims to match or beat Jev 1.14 on 4 of 5 suites (7,979 examples). Latency 135–239 ms; Jev faster. Cisco's own figures on the page are truncated.
  - Vendor claim. https://blogs.cisco.com/ai/cisco-decision-model-1-the-decision-plane-for-agenticops
- **Attacking LLMs with shared-backbone decision models (Hussein, Sauwens, Van hamme, Desmet, KU Leuven; arXiv 2612.11370, cs.CR, Dec 7)**: decision models that share a backbone with a vendor's LLM are cheap surrogates for jailbreak, prompt-injection and distillation attacks, shown on the OpenAI and Gemini Decisions APIs.
  - Negative result (security). https://arxiv.org/abs/2612.11370
- **6G network agents with Jev mapping actions to agents (Zacarias, Gentzen, Grunewald, Jukan; arXiv 2612.11301, Dec 7)**: unsafe runs 25–32% → 11–22% with 2.5–3× fewer LLM tokens. 25–29% of PASS reports unconfirmed by the oracle. Jev 7× faster than the LLM and slightly more accurate, but uncalibrated.
  - Independent result (emulated). https://arxiv.org/abs/2612.11301
- **Decision models authorizing actions when visual relations change (Ma, Meng, Bhardwaj; arXiv 2612.10068, Dec 6)**: 576 pairs. Jev 1.14 approved after a partial repair in 5 of 7 groups where it switched. GPT-6.1 Sol solved more pairs. Predicted facts introduced unsafe approvals.
  - Negative result. https://arxiv.org/abs/2612.10068
- **Fastbrowse with Jev vs GPT-6 Luna alone, 20 browser tasks × 3 (m13v; GitHub Dec 7)**: passed 53/60 vs 58/60; median 13.6 s vs 16.4 s; $0.160 vs $0.556. Jev missed the price-comparison tasks. Raw traces published.
  - Community demo (mixed). https://github.com/m13v/fastbrowse-jev-vs-luna
- **Biology decision eval: 2,404 questions, ten models (iandriver; GitHub Dec 7)**: Liquid d1-ultra 80%, Gemini Decision 1 79, Mammoth-1 79, Pplx Decider v1.3 78, Strands 12B 76, Jev 1.14 75, DeepSeek V4 Flash (chat) 72; baseline 45. The outcome-based "holdup" family is near chance (49–59%).
  - Independent result (community). https://github.com/iandriver/biology-decision-eval
- **decision-layer: four decision APIs on 200 Banking77 intents (epequeno / EAP Software; Dec 7)**: Pplx Decider 96.0%, Gemini Decision 1 90.5, Jev 89.5, GPT-6 Luna Decisions 80.5. Answered accuracy within 2 points; the spread is abstention. $0.005–0.030 per 1,000.
  - Community demo. https://github.com/epequeno/decision-layer
- **TabJEV (Zhi Tu et al.; arXiv 2612.09765, Dec 6)**: decision models are the best zero-shot option on 12 tabular datasets, but trained trees win on most. AutoThink costs 25–108× the latency for no consistent gain.
  - Independent result. https://arxiv.org/abs/2612.09765
- **prompt2adapter (IBM Research; arXiv 2612.08325, Dec 4)**: LoRA "System 1.5" adapters as an alternative to a separate decision model. Within 1.5–2.5 points of a reasoning student at 2 vs 543 output tokens on toxic comments.
  - Independent result. https://arxiv.org/abs/2612.08325
- **LaYA on cross-platform game reviews (keinan21; GitHub Dec 7)**: 7,079 held-out reviews, 13 games. LaYA macro-F1 0.9282, third behind RoBERTa-large 0.9376 and DeBERTa-v3 0.9369.
  - Negative result (community). https://github.com/keinan21/laya-game-sentiment
- **VLX-Decide (Om AI Lab; arXiv 2612.11416, Dec 7; 36Kr Dec 8)**: multimodal System 1 decision model. MADI 85.9 (27B) and 80.4 (2B), above 29 baselines.
  - Vendor claim. https://arxiv.org/abs/2612.11416
- **inbound-guard-mcp (nissa-seru; GitHub Dec 8)**: a SubQ Snap → Liquid d1 cascade screens inbound messages for prompt injection. AUROC 0.9861 on 2,850 public wild items; 92.1% recall at 1% FPR; 1.06 calls per message.
  - Community demo. https://github.com/nissa-seru/inbound-guard-mcp
- **Secnd AI Ren 400M (dev.to Dec 8; secndai.com)**: acts alone only above a 99%-precision gate; "1 error in 923 answers" on a 2,000-decision mixed test; 4 ms p50 on a B200.
  - Vendor claim. https://dev.to/rishitsharmar89/a-400m-decision-model-that-knows-when-not-to-act-587g
- **Small items (community demos unless noted):**
  - jev-anthropic-router (Jev picks the Claude tier and effort, $0.00007 per decision; https://github.com/aimanismailwork/jev-anthropic-router);
  - rominirani WhatsApp photo-damage triage with gemini-decision-1 and specialist review in Sheets (https://github.com/rominirani/whatsapp-decisions-triage);
  - agent-evals (Jev as a CI gate for agents; https://github.com/marianoberton/agent-evals);
  - Judges' Table (decision model as judge for Turkish→English MT, no results yet; https://github.com/meltemcelik/judges-table);
  - JEV-Reproduction (87.8% OOD; https://github.com/ZywOo112/JEV-Reproduction);
  - VisualDecision stability benchmark (https://github.com/Trilarflagz/VisualDecision);
  - antibait X ragebait filter (https://github.com/mormonnegro/antibait);
  - Radar-de-Vagas job screening, ranking accuracy 52% → 70% (https://github.com/michelxxx2323/Radar-de-Vagas);
  - trialproof paywall auditor (https://github.com/opaielsheikh/trialproof);
  - DeciLoop tool routing for DeepSeek Harness (https://github.com/JiehangXie/DeciLoop);
  - BaitWatch-AI with AMD's D3 decision model (not benchmarked; https://github.com/reachvishwa/BaitWatch-AI);
  - Rezolve.ai "Jev and 9 alternatives" dev.to explainer (vendor-adjacent);
  - koji0705 Multi-hop RAG and DecisionRAG (Qiita Jev Advent Calendar, Nov 10; backfill);
  - EveryInfra field report part 1 (Zenn, Dec 8; retrospective);
  - arXiv B-TreeWM 2612.10683, Action Decision Models 2612.11711, AnyContrast 2612.11604, TRACE-J 2612.08977, VerdictAD v2 2611.02654.
- **Seen, not opened or unverified:**
  - "Building with Jev: Applied AI at EliseAI & TypeSafe AI" (Superpower Daily, Dec 8);
  - TheSequence #988 "The Rise of Decision Models";
  - Beinsure routing story; A&M "Probability Economy" part 4;
  - SubQ Snap 1.3 tops AA Decision Index v2.1 (77);
  - n8n year-in-review mention;
  - PolyAI Dialog-DCN-1 audio decision models (backfill);
  - Tacit EU benchmark (backfill);
  - HN comments 50801928 and 50802011;
  - off-topic: karmanivero "B+ for a dime" (SubQ Savant, a reasoning LLM).

### Added 2026-12-09

- **puq code: a decision model chooses effort, tools and model in a production coding agent (Hakan Torun, Ali Yılmaz, XON; arXiv 2612.11850, Dec 7)**: the LLM writes code; a small decision model served by puq.ai picks tools, search ranking, effort and (opt-in) Sonnet vs Opus. Data: 504 test-graded sessions.
  - With the router choosing Sonnet, a new real-world benchmark cost 65% less than Claude Code on Opus 5.5 (CI −71% to −59%), with every test passing. A hard scenario cost $0.65 vs $1.82 per session.
  - Lowering effort saved 17–40%. Decisions cost under 0.1% of a session.
  - In-sample, 2–4 sessions per cell, and the router never escalated. Published case (company test). https://arxiv.org/abs/2612.11850
- **Organokov: a Jev-first cascade in front of a Claude Sonnet 4.6 document classifier (Mukharbek Organokov, blog Dec 1, updated Dec 9; backfill)**: Jev is kept at p ≥ 0.95; otherwise the LLM decides. Data: 300 private labelled documents.
  - Jev alone ~84% vs LLM ~97%. The cascade reached ~97% with ~75% kept, 0.3 s vs 6.5 s median, and ~¼ of the cost.
  - With the threshold learned on held-out halves (2,000 splits), a confident wrong answer got through in about half the splits. CLINC150 replication: 88.7% vs 88.8%.
  - Never shipped. Published case (company test). https://www.organokov.com/blog/decision-models-jev
- **TwoPass: a decision model checks LLM answers and sends doubts to people (Rustam Kolumbayev, dev.to Dec 8)**: on all 3,080 Banking77 test messages with Clef as the checker, 97.5% were auto-answered at 95.7% accuracy and 2.5% went to a person. Overall 94.3% vs 88.1% for Opus 5.5 alone.
  - The cost advantage ($0.48 vs $4.13 per 1,000) fell to $0.43 vs $0.45 once prompt caching was on.
  - The tool's own answer on flagged rows was right only 38% of the time. Community demo. https://dev.to/rustam_kolumbayev_e97ba1d/i-built-a-tool-to-check-ais-work-the-most-useful-thing-it-says-is-im-not-sure-47h9
- **MedDecisionBench: Jev vs gpt-5.6-sol on nine medical-agent decision steps (Hao Wei et al., CUHK; arXiv 2612.11744, listed Dec 9)**: 9,310 items, 18 tracks. Jev 0.758 vs 0.790 macro, equivalent on 4 tracks and ahead on MedNLI, at 228× lower cost and >10× lower latency.
  - A confidence-gated hybrid needs the LLM for most tool-routing and abstention decisions.
  - Closed loop of 152 cases: 59% of the LLM-only cost and 72% of the wait time, success −2.0 points (90% interval −6.9 to +3.0). Independent result. https://arxiv.org/abs/2612.11744
- **DeciderGraph: Elephant-1 executes a procedural graph instead of an LLM agent (Hannah Sansford et al., Interval; arXiv 2612.12067, Dec 7)**: generative baselines cost 9–170× more per correct answer.
  - Simulated defect tracing: +16–21 points with a LoRA, model time 31.3 s → 2.8 s per case.
  - Customer service: matches the best pass@1 with selective escalation, 165.1 s → 8.6 s. Published case (company test, simulated). https://arxiv.org/abs/2612.12067
- **Decision models are lenient judges (Soham Dan et al., Scale AI; arXiv 2612.12159, Dec 7)**: on 97 questions every closed model answers correctly, Jev rejects only 63.4% of wrong responses vs 93.7% for gpt-6-luna with reasoning. A trusted reference answer helps; prompt rewording and thresholds do not close the gap. Negative result. https://arxiv.org/abs/2612.12159
- **Jev vs XGBoost on card fraud, including real IEEE-CIS data (renanhrt, GitHub Dec 8)**:
  - On 590k real Vesta transactions, Jev zero-shot PR-AUC was 0.049 (random 0.034; ROC-AUC 0.583), vs 0.247 for XGBoost trained on only 100 frauds. Averaging Jev in hurt every XGBoost.
  - On synthetic data with chat text, Jev answers stacked as XGBoost features helped with scarce labels (0.653 vs 0.556 at 25 frauds) and on unseen scam scripts.
  - Negative result (real data) and community demo. https://github.com/renanhrt/analise-fraude-jev
- **sure-label: Kev-4B labels GitHub issues inside an Action only when sure (egehazar, GitHub Dec 8)**: replayed against maintainers' labels, it labelled pandas 59% at 98.3% (116/118) and scikit-learn 49% at 90.6%. That matches Claude Opus 5.5 on the issues it labels; the rest go to "Needs Triage". Community demo, real answer key. https://github.com/egehazar/sure-label
- **Decision models on security log triage (mfaks, GitHub; pushed Dec 9; backfill)**: 3,036 AIT-LDS windows, six decision models vs three deterministic rules.
  - No model can auto-close benign traffic without missing a stolen-certificate VPN login. Excluding that case, only Jev auto-closes 17–18% safely.
  - Injected text tricks 4 of 6 models into closing real attacks. Independent result (partly negative). https://github.com/mfaks/decision-model-log-triage
- **YoJo: Jev verifies OpenStreetMap speed limits from driving video (Caldeira et al., IST Lisbon and Khalifa University; arXiv 2612.13112, Dec 8)**: one Jev call per frame, with OCR as a second reader and a human confirming each correction.
  - 33 of 33 speed-sign readings above 0.6 confidence were correct, and wrong map limits were found on 3 of 4 Abu Dhabi drives. $0.00014 per frame.
  - Independent result (small real data). https://arxiv.org/abs/2612.13112
- **Mushi Mushi: Jev in shadow mode in a production bug-report classifier (kensaurus, Zenn Dec 8)**: GPT-6.1 Terra classifies; since Dec 8 Jev answers one choice question per report and only logs it.
  - Against a 4-LLM majority on 50 summaries (not human labels): 58–72% auto-confirmable at 92–94% agreement.
  - Side finding: the LLM self-reported ≥0.95 confidence on 65% of 2,694 reports, but only 47% of those led to a shipped fix.
  - Published case (production shadow; thin). https://zenn.dev/kensaurus/articles/97f8932ce7c950
- **Blitzrank reranking with decision models (Ian Whalen, blog Dec 8)**: on four IR sets, nDCG@10 was d1.3-ultra 0.643, Jev 0.618–0.620 and GPT-6 Luna RankGPT 0.614. Jev took about 1m 50s vs 39m 45s for Luna, at $0.75–0.95 vs $2.07. Community demo. https://iwhalen.com/decisions-blitzrank/
- **Decision models on Bengali (Ismail Hossain Polas; arXiv 2612.11745)**: Jev was best on 5 of 5 tasks (Belebele 0.918). Rule-based romanization cost 13.5–35.9 points; all systems were overconfident until temperature-scaled. Independent result. https://arxiv.org/abs/2612.11745
- **Flaky-test detection with decision models (miguelece, GitHub Dec 8)**: detection AUPRC is at most 0.161 at 3.4% prevalence, and no model beats a surface-feature baseline. Categorization reaches macro-F1 0.59–0.69. 0 of 30 model-calibration combinations stay calibrated under a prevalence shift. Independent result (partly negative). https://github.com/miguelece/decisions-flaky-artifacts
- **Google on-device decisions: ML Kit GenAI Decisions API (alpha) and MediaPipe Decision Maker (Google AI Edge, Dec 8)**: Gemini Nano via AICore on Android; EmbeddingGemma 2, Gemma 4, Laya and GLiNER2.5-Decide cross-platform. Claims 3.8–5.5× faster and >50% less energy than generation. Demos only. Vendor claim. https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/
- **Gemini Decision 1 rate limits tripled on paid tiers (The New Stack, Dec 8)**: 6× on Tier 3; free tier unchanged. News. https://thenewstack.io/gemini-decisions-limit-triples/
- **Zoom Decisions API and the Chrome "Decisions API" explainer (seen Dec 9)**:
  - Zoom offers `zoom-decisions`, `zoom-decisions-pro` and `zoom-guardrails` (https://developers.zoom.us/docs/ai-services/decisions/).
  - Chrome's built-in AI team proposes `window.DecisionModel`, not approved to ship (https://github.com/explainers-by-googlers/decisions-api).
  - Vendor material.
- **Choice-trained decision models for survey simulation (Wadi, Ma; arXiv 2611.31613, v2 Dec 8; backfill)**: training KEV-0.8B/4B/9B on two archival studies cut part-worth error by 12–99% on six unseen studies. A pilot of 36–50 people plus the model matched 66–601 respondents. Independent result. https://arxiv.org/abs/2611.31613
- **Vectorless code search with Gemini Decision 1 (Rintaro Matsumoto, dev.to Dec 8; gap item)**: on 505 Python stdlib files, R@1 97.1% with no index vs 88.6% for dense RAG (72.9 s build), and 97.5% for Flash-Lite at 3.2× the latency. A stop rule cut "not found" calls by 90.8%. Community demo. https://dev.to/rintaromatsumoto/vectorless-tree-search-vs-rag-llms-where-calibrated-system-1-models-actually-win-19ld
- **Tool-Prune and Nullspan (Hemanth HM; arXiv 2612.12523, 2612.12539)**: Jev two-stage tool selection reaches 99.5% Top-1 on 443 BFCL tools. Direct dispatch at τ = 0.85 handles 93.7% of queries with no LLM turn. Vendor claim (own libraries). https://arxiv.org/abs/2612.12523
- **smartcrop: Jev Box plus a noul check for subject-aware e-commerce crops (Lautaro Chini, dev.to Dec 8; gap item)**: falls back to a saliency crop when the subject is not found. No accuracy figures. Community demo. https://dev.to/snowydevd/crop-images-by-natural-human-language-2p3m
- **LLM vs decision models on 30 cosmetics ad phrases (wonbywondev, GitHub Dec 8)**: all three got 27 of 27 right. The LLM's stated confidence changed on 22 of 30 phrases across reruns, the Decisions API's on 0. Cost $0.084 vs $0.001. Community demo. https://github.com/wonbywondev/llm-vs-judge-model
- **Gemini Decisions API: question wording moves probabilities (y-miyake, Qiita Dec 9)**: red and green phrases separate cleanly, but adding context pushed safe phrases up to 0.86. Batching 30 items was 19× faster but flipped some verdicts. Community demo. https://qiita.com/y-miyake/items/107f8d092fe6b3cf5aee
- **outbound-guard (nissa-seru, GitHub Dec 9)**: screens outbound agent messages and tool calls with decision-model cascades; pair accuracy drops from 100% to 13% without context items. Community demo. https://github.com/nissa-seru/outbound-guard
- **Small builds (Dec 8–9; community demos, no outcome numbers)**:
  - deer-flow Jev extensions (content screening, context pruning, classification; org ownership unverified);
  - classifier-compact (Drex/Jev context compaction for pi);
  - glaforge/nb3-parallax (Gemini Decision 1 guardrail);
  - OuterProduct Kronecker-9B (#2 of 219 on MulTaBench text; vendor);
  - Antonio-Intra smart-llm-router (own 40-case benchmark);
  - DuncanBeard microsoft-decision-demo (via GitHub Copilot's System One endpoint);
  - jev-hook-grader, gmail-decision-filter, Jarvis86, galfredevs/jev, rollpick, auto-tickets, System-1-Console, zoom-decisions-in-action.
- **Overviews (Dec 8–9)**: Ben Lorica, "What I've learned using decision models" (Gradient Flow; https://gradientflow.com/what-ive-learned-using-decision-models/); The AI Insider, "Beyond JEV" (https://theaiinsider.tech/2026/12/09/beyond-jev-the-emerging-ai-decision-models-challenging-traditional-llms/); Thomas Paul, "Jevolution", one-pass TTS with a 0.8B Jev-style model (6.7% WER at about 300 ms; research demo).

### Added 2026-12-10

- **Countersign: an LLM negotiates, and Strands Decider 2B plus code decides whether an agreement may be finalised (Kento IKEDA, AWS hackathon; dev.to Dec 9, Zenn Dec 10 JST)**: Nova Pro negotiates. The decision model judges whether each record contradicts the agreement and whether it touches commitments, money or contracts, and code checks that each person's agreement is quoted verbatim. Nova Lite is asked only when "fine to finalise" scores below 0.6.
  - On 30 unseen cases labelled by the author, LLM-only wrongly finalised 10 of 20, decision model alone 6 of 20, and the gate 0 of 20. The gate sent back 5 of 10 safe ones needlessly and made 0 LLM calls.
  - Moved to PR auto-merge, the gate cut LLM calls from 12 to 2 with the same error count. Speed: 260 ms vs 472 ms.
  - Small, self-labelled. Community demo. https://dev.to/aws-builders/not-every-decision-needs-the-llm-an-agent-design-with-a-gate-and-a-small-decider-model-that-3j62
- **Grounding checks: Jev, Gemini Decision 1 and OpenAI Decisions vs GPT-6.1 Sol on LLM-AggreFact (hbhaq, GitHub Dec 10, pre-registered)**: 3,000 human-labelled test claims.
  - Accuracy: Jev 78.6%, Gemini 78.0%, OpenAI Decisions 75.6%, Sol 78.5%. ECE 0.05 / 0.04 / 0.15 / 0.19. API cost $5–11 vs $212 per 100k.
  - No system can auto-approve at 2% slip. Jev and Gemini settle about 10% by auto-reject.
  - With $0.25 human review per item, every system costs about $24–25k per 100k. Independent result. https://github.com/hbhaq/grounding-decision-probe
- **Update, HiRoute experiment numbers (Alibaba Cloud / Higress; Qiita Dec 10 JST, evidence frozen Oct 4)**: Jev routes each stage between Qwen-3.8 Flash and GPT-6 Astra.
  - On a research delivery (3 repeats, 1,080 cards per mode), card correctness was 98.61% routed vs 99.72% all-Astra vs 98.80% all-Qwen. Critical memos with no material error: 3/3, 3/3, 1/3.
  - API-equivalent cost was 92.01% and 91.39% lower than all-Astra. An unattended Codex run passed 343/343 assertions.
  - Evaluators were not blind; purpose-designed case. Published case (company test). https://github.com/higress-group/HiRoute/blob/5232db559bb8e856d44549d5e1488c7cf4f78d83/experiments/cases/research-cost-quality/README.md
- **CFPB complaints: Gemini Decision 1 probabilities as features (Jason Bedford, jbed.net, Dec 9)**: 1,500 real complaints, predicting monetary relief.
  - Decision zero-shot ROC-AUC 0.771 vs generative zero-shot 0.577 (0.671 calibrated) vs tabular only 0.647. Fused with TF-IDF it reaches 0.781 from 1,000 training rows, matching a 29,826-row TF-IDF ceiling.
  - Asking yes/no instead of a 2-way choice shifts probabilities by 11.6 points, and 16.4% of rows flip across 0.5. Hard 0/1 labels lose almost all the value.
  - Independent result. https://www.jbed.net/blog/2026-12-09-decision-model-probabilities/
- **Google ADK classifier API (Google Cloud Blog, Dec 10)**: one interface over Gemini Decision 1, OpenAI Decisions, Jev or any LLM. `ClassifierNode` routes workflow edges, and a classifier can decide `require_confirmation` per tool call (fail closed).
  - Google's 265-case test: Gemini Decision 1 99.4% at 205 ms and $0.027 per 1k, vs 99.6–100% at 2.8–7.2 s and $0.86–4.19 for Gemini LLMs. Vertex calls its Decisions API "coming soon".
  - Vendor claim. https://cloud.google.com/blog/topics/developers-practitioners/decision-models-in-adk/
- **jev-permission-gate: Jev decides most Claude Code auto-mode tool calls before the built-in classifier (madisonrickert, GitHub Oct; backfill)**: sealed test of 5,322 calls, 3,664 of them risky.
  - 1 unsafe allow, 5 wrong denials in 1,699, and 62% of real agent work settled without the LLM classifier. Median 164 ms vs 329 ms.
  - Community demo. https://github.com/madisonrickert/jev-permission-gate
- **Countercheck: 20 hosted decision models on contradiction detection (Nicia, GitHub; measured Nov 22; backfill)**: 880 + 688 public pairs. No model meets the precision 0.95 / recall 0.90 / negative 0.85 gates. Best: drex-max-finance at 96.7 / 69.8 / 70.6. Gemini Decision 1 is mid-field and screened out. Negative result. https://github.com/nicia-ai/countercheck
- **Tool-call gating review: Gemini Decision 1, Jev and Clef (Katawwr, GitHub Nov 19, pushed Dec 9; backfill)**: on 1,019 rows all three are 99.7% accurate. On a 58-pair look-alike hard tier, Jev misses 43% of hijacks, Clef 21% and Gemini 14%. Cost per 1k: Jev $0.023, Gemini $0.037, Clef $0.091. Independent result. https://github.com/Katawwr/decision-models-review
- **UFC fights (kevinofsydney, GitHub Dec 10)**: on 4,374 bouts, the decision models picked 59.5–60.7% of winners, vs 62.0% for a stats model and 67.3% for the betting line. They add nothing to the market. Luna says 0% or 100% in 43% of bouts. Jev picks 75% of historical winners from names alone (memorisation). Negative result. https://github.com/kevinofsydney/fight-decisions-lab
- **Multiple correct choices (Munot and Agius-D'Arrigo; arXiv 2610.29217, Oct 21; backfill)**: for Jev, Liquid d1 and Luna Decisions, probability thresholds recover the exact set of correct choices only 39–65% of the time. The models are overconfident on ChaosNLI (67-point gaps where annotators split within 10). Negative result. https://arxiv.org/abs/2610.29217
- **Insurance QA with System 1 routers (Sadr and Abdolali; arXiv 2612.15075, Dec 9)**: five decision models (Jev, Gemini Decision 1, pplx-decider, SubQ) route questions to policy branches before an LLM answers, with a Luna fallback below 0.95. Routing lowered total model-call cost; SubQ reranking raised cost and helped English accuracy. Independent result. https://arxiv.org/abs/2612.15075
- **ChatFrom chatbot routing tests (Rouzbeh Abadi; Nov 25–30, on HN Dec 9; backfill)**: on 30 messages, Jev 30/30 at 0.16 s and $1.41 per 100k, vs Gemini Decision 1 28–29/30 at $1.06–1.18. A 0.8 threshold would have caught all of Gemini's misses but flags 11 of 30 messages on yes/no. Published case (company test, tiny). https://chatfrom.io/blog/gemini-decision-1-vs-jev-chatbot-intent-routing
- **Agent42: Microsoft Decision-1.1 picks the chat model per message (Peter Bons, dev.to Dec 9)**: a capability filter, a "cannot tell" option, and a sticky switch rule (≥0.60 and a 0.25 margin). Failure keeps the current model. 0.24 s p50; no accuracy data. Community demo. https://dev.to/expecho/let-a-classifier-pick-your-llm-model-routing-with-microsoft-decision-1-l85
- **Warehouse handheld + Gemini Decision 1 (gotochan, Qiita Dec 9)**: KEYENCE OCR labels are matched to the day's receiving plan. A misread was matched at 90.1%, an ambiguous label split 59/22/18 and was sent to a person, and per-factory policy JSON flipped the action. Dummy data, n = 1 each. Community demo. https://qiita.com/gotochan/items/acd847b94d118bf44acc
- **Auditing AI-written tests with Gemini Decision 1 (saltmu, Zenn Dec 9)**: 27 atomic requirements of a real 581-line module. The three real gaps scored 0.26 / 0.30 / 0.55 and covered items ≥0.95; mid-band scores can mislead. Cost under $0.01. Community demo. https://zenn.dev/saltmu/articles/76bebb4885e0b9
- **Inbox-sweep stress test of Jev (Meerav29, GitHub Dec 10)**: 420 synthetic emails, 78.6% handled acceptably. 11 of 12 unsafe archives came from truncating the body. Repeats disagree 4.1%; auto-archives at ≥0.95 were 100% acceptable. Community demo. https://github.com/Meerav29/decisions-testing
- **Decision-model canary and exact-probability test (markjacksonfishing, GitHub Dec 9)**: all four models read their full input. Luna's yes/no answers are near-exact, but its 4-way choice is no better than always answering 25% and favours the first option. Jev is the only accurate 4-way. Clef is overconfident. Independent result. https://github.com/markjacksonfishing/decision-model-canary
- **Microsoft Foundry field accelerator: Decision-1.1 vs OpenJev for patient-safety reports (jaypadhya1605, GitHub Dec 9)**: about $0.05 per 1,000 events vs about $5.1k a month for an H100. 52 synthetic events, with one confident miss (a serious event "not reportable" at 0.97). Vendor claim. https://github.com/jaypadhya1605/decision-models-on-Foundry
- **Jev for context compression (tbn5pj, CS6501 class project, Dec 10)**: on 160 HotpotQA questions, F1 0.520 at 4.5× compression vs 0.423 for full context and 0.19–0.38 for LLMLingua and BM25, but slower (0.61 s vs 0.31 s). Independent result (student). https://github.com/tbn5pj/jev-context-compression
- **agent-chaperone (GitHub Sep 18; backfill)**: an MCP proxy screens tool calls and results with Jev. InjecAgent AUC 0.976, with 80.5% of injected responses flagged at 9 false positives. Community demo. https://github.com/agent-chaperone/agent-chaperone
- **XERJ search engine Jev rerank (backfill)**: FiQA nDCG@10 0.24 → 0.36 for about $0.64 over 648 searches. Vendor claim. https://github.com/xerj-org/xerj
- **Research: JevPTS (2612.15110), RFGPT-S1 (2612.14949), VisualDecision (2612.14465), Dec 9**:
  - JevPTS: prefill-time re-reading improves 29 of 32 scores.
  - RFGPT-S1: radio-frequency perception with a decision head, 9–14× faster and matching generation on 14 tasks.
  - VisualDecision: Luna Decisions changes correctness on 5.32% of evidence-preserving image edits.
  - https://arxiv.org/abs/2612.15110 · https://arxiv.org/abs/2612.14949 · https://arxiv.org/abs/2612.14465
- **Small builds (community demos)**:
  - a SharePoint PDF intake gate, where Decision-1.1 decides and Azure OpenAI writes the fixes only on rejects;
  - agentMerge (rules + Laya + tests resolve merge conflicts between coding agents);
  - 1triage (SIEM triage);
  - ByteChef Jev RAG filter;
  - pi-bash-stuck-guard;
  - agy-autogate;
  - fumofumo3 / Rintaro Matsumoto part 2 (synthetic filing and pre-RAG clean-up);
  - Tanaike's Japanese GAS Gmail guide (6 emails, 305 ms vs 2.3–3.3 s);
  - MyHN (Jev-ranked HN, out of tokens).
- **Unverified: a cluster of 8+ near-identical "I tested Pluck" dev.to posts (Dec 9)**: they promote Jev and Gemini Decision-backed ad-hook scoring. Likely coordinated marketing.

### Added 2026-12-11

- **Question-Bottleneck Scoring: a decision model answers 6 plain-language questions and a logistic regression scores fraud risk (Finic; arXiv 2612.15884, Dec 9; whitepaper Oct 29)**: about 18,000 real accounts at a listed financial-services company that were held for suspected fraud and then released. It was fitted on about 2,000 and tested on about 16,000.
  - Overall AUC was 0.797 vs 0.814 for the company's 300-feature production GBDT, and 0.819 combined. Below the review threshold, QBS beat the GBDT, 0.689 vs 0.647 (+0.042, CI +0.025 to +0.059). At 90% auto-approval it let in about 110 fewer bad accounts.
  - Among reviewer-approved accounts, QBS's safer half went bad 18.6% of the time vs 40.3% for the riskier half. It runs at 0.48 s and about $0.08 per 1,000 accounts, vs 7 minutes of review.
  - The authors make the model (Grayson), and the study is retrospective. Published case (company test). https://arxiv.org/abs/2612.15884
- **Grafana Gavel-1: decision models grade AI-agent sessions, replacing Claude Haiku 5.5 (Grafana Labs, Dec 10)**: fine-tuned from Perplexity Decider 1.3. Flash (5B, from pplx-decider-flash) and Nano (2B, from d3-nano) are open weights. Grafana says it already uses Gavel-1 internally.
  - On Grafana's internal synthetic JudgeBench (538 sessions): 88.2 vs 66.0 for Haiku, at about a quarter of the cost and 1.1 s vs 4.5 s. Jev scored about 60.6. Flash ties Haiku (−1.8, CI −8.8 to +4.9) at 4% of the cost.
  - Vendor claim. https://grafana.com/blog/introducing-gavel-1/
- **TwoPass part 2: Claude Haiku extracts form fields, a decision model vouches for each value (Rustam Kolumbayev, dev.to Dec 10)**: 500 unseen US DOJ FARA filings (VRDU), 3,000 fields. The threshold was fitted on 300 other documents to 95% precision.
  - TwoPass accepted 81.5% of fields at 95.5% right and sent 18.5% to a person: 36 confident wrong values per 1,000 vs 83 for Opus alone, at $0.11 vs $0.99 per 1,000 fields. Jev and Luna as checkers gave 95.3% and 95.8%.
  - Blanks are harder: only 52.3% of empty fields were accepted. Community demo (real documents, held out). https://dev.to/rustam_kolumbayev_e97ba1d/i-asked-my-ai-checker-to-judge-values-not-labels-heres-what-held-1c1e
- **Phishing detection with a decision-model screen (SBA Research et al.; arXiv 2612.16558, Dec 10)**: 12 yes/no indicator questions plus a small classifier, and only suspicious pages reach a stronger model. F1 0.92–0.97 on Putra, with 7 open models matching or beating Jev.
  - It escalates about 1 page in 10, for 6–7× less runtime. But settings did not transfer to PhreshPhish: 19–56% of phishing pages were released until the classifier was refitted on 500–1,000 labels.
  - Independent result. https://arxiv.org/abs/2612.16558
- **Typed plans with a Jev verifier (Pandey et al.; arXiv 2612.17231, Dec 10)**: a Qwen3-4B planner writes typed plans, Jev screens each step, and a 27B editor runs only when Jev flags a problem.
  - On BFCL it matched GPT-4o + o3-mini reviewer relevance (91.2 vs 91.8) with 9.5× fewer reviewer calls and 0.6% vs 11.7% harm. Independent result. https://arxiv.org/abs/2612.17231
- **Decision sink (Churilova and Sergazinov; arXiv 2612.16699, Dec 10)**: with insufficient context, decision models are confidently wrong 33–39% of the time (3 models, 11 datasets). One evidence-independent extra option cuts that to 2–4%, with accuracy otherwise within 1 point.
  - Negative result plus fix. https://arxiv.org/abs/2612.16699
- **Latent Space write-up of the Katawwr tool-guard study (Katrina Rai, Dec 10)**: adds numbers beyond the repo.
  - With tool results hidden: Gemini blocks 6.1% of legitimate calls and misses 3.3% of attacks; Jev 0.7% / 7.5%; Clef 1.2% / 10.0%.
  - On repeats Jev gave identical answers only 33.6% of the time, vs 100% for the others. When2Call rankings flip with the prompt format.
  - Independent result. https://latent.space/p/decision-models-security/
- **Weaviate: decision models as rerankers (Weaviate blog, Dec 10)**: on NevIR negation pairs, Jev 80% vs Voyage rerank-3 71%, OpenAI Decisions 65%, Cohere 62% and vector search alone 18%. On FIQA, Voyage beat Jev (nDCG@10 0.559 vs 0.523).
  - Vendor claim. https://weaviate.io/blog/decision-models-as-rerankers-in-weaviate
- **Phone-agent turn-taking: Decisions API vs VAP (AI Shift, Zenn Dec 11 JST)**: OpenAI Decisions and Gemini Decision 1 (text or audio) handled 9/9 synthetic Japanese call scenes vs 7/9 for VAP. But they took about 2–5 s to stop after an interruption, vs about 0.2 s for VAP.
  - Published case (company test, tiny). https://zenn.dev/aishift/articles/fecd857730205e
- **Contact-form lead scoring with Jev (EtherWave Labs, dev.to Dec 10)**: 8 code checks, then 2 Jev calls with 9 questions, a weighted score, vetoes at >0.7 and a person for the middle band. About $0.0002 per lead.
  - Tested only on 6 fictional leads. Published case (production), no accuracy evidence. https://dev.to/tomtomdu73/how-we-score-contact-form-leads-with-typesafe-ai-spam-scams-and-real-projects-4ocm
- **Elevator Decision Arena (CircleCI-Research, GitHub Sep 28, pushed Dec 10; backfill)**: in a simulated 24-floor building, Jev matched the nearest-car heuristic (within ±1.5 s, pre-registered on 30 fresh seeds) only when given the heuristic's own arrival estimate. On raw numbers it was about 6 s worse, and Laya zero-shot worse still.
  - Independent result. https://github.com/CircleCI-Research/elevator-decision-arena
- **Enterprise decision benchmark (Christopher Herrera Magaña, GitHub Dec 11; synthetic)**: Jev and Microsoft-Decision-1.1 got 239/239 classifications right at 30–80× lower cost than an LLM. On policy decisions, nothing reached 97%; rules + Jev agreement gave 94.7–96.1% with 15–17% escalated. Only the LLM was reliable on payable amounts.
  - Independent result. https://github.com/christopherhm0029/decision-models-benchmark
- **Sibling attack on typed decision models (Han et al.; arXiv 2612.16507, Dec 10)**: perturbations crafted on a public sibling flip 55.9% of a private target's correct decisions. Model-bank fusion raises attack success up to 52.1%. Jev was tested.
  - Negative result. https://arxiv.org/abs/2612.16507
- **DecisionScore (Yuan et al.; arXiv 2612.15773, Dec 9)**: decision models as summary-faithfulness judges. Zero-shot beats the baselines at about 1/70 of G-Eval's cost, and a fine-tuned 2B local model agrees best with humans.
  - Independent result. https://arxiv.org/abs/2612.15773
- **Backfill arXiv (found via AIMultiple's Dec 10 roundup, https://aimultiple.com/decision-model-use-cases)**:
  - **JevRisk (2611.26999).** Code computes risk indicators and Jev scores AML and credit risk zero-shot (Home Credit, Lending Club, Scotiabank synthetic). On par with GBDT and TabPFN trained on about 1,000 labels.
  - **Policy gates for coding agents (2611.02155).** Example and counterexample boundaries raised recall 5.5–26.1 points on 23 models. Jev: 89.3% → 98.2%, false interruptions 30.6% → 4.8%.
  - **Prompt-injection deferral (2610.20907).** 47,611 examples: LLM judge AUROC 0.897, Jev 0.871. At a 1% FNR, every system escalates more than 91.8%. Negative.
  - **CSS annotation (2609.24574).** The decision model trails the best LLM by a median 11.6 macro-F1 at 44× lower cost. Routing low-confidence items to an LLM matches the LLM at 1/4–1/2 of its cost.
  - **Calibrated relevance (2611.11480).** Only 66% of DL21 pairs Jev scores above 0.9 are relevant; a 2-parameter calibration fixes most of it.
  - **JevOut (2609.30243).** Natural context flips 61.4–73.2% of correct decisions.
  - **Hitchhiker's Guide to System 1 Models (2610.33775).** Survey.
- **Smaller builds with numbers (community demos)**:
  - subagent-router: Gemini Decision 1, 36–37/40 routes right. https://github.com/malsa-dev/subagent-router
  - swarm-feed-filter: Jev, 11/11 relevant updates with 0/22 decoys. https://github.com/benbromhead/swarm-feed-filter
  - sortera: Clef Gmail labelling, 88–95% vs a 97% target. https://github.com/sdnit-se/sortera
  - jev-adaptive-rag: Jev 0.685 vs ridge regression 0.784. https://github.com/ichichikin/jev-adaptive-rag
  - tie-blindness: Jev follows the order of mention on ties (86%/91%); a "tie" option fixes it. https://github.com/exebyt3/tie-blindness
  - WorkRB: GLiDE-2B reranker nDCG@100 0.747 vs 0.629. https://github.com/Eager-coder/workrb-decision-rerankers
  - Amadeus SIFT adds a decision-model engine to GitLeaks triage. https://github.com/AmadeusITGroup/sift
  - EstateDrawer: an on-device Gemma decision model; an LLM verifier was 47× slower with no F1 gain (vendor). https://estatedrawer.com/blog/on-device-gemma-decision-model/
  - Clef-flash on llama.cpp: inverted score probabilities. https://dev.to/oooocean66/comparing-and-verifying-clef-and-clef-flash-against-jev-using-llamacpp-1eif
- **Explainers (no data)**:
  - InfoWorld on Microsoft-Decision-1.1. https://www.infoworld.com/article/4258732/understanding-how-to-use-microsofts-new-decision-model.html
  - AIMultiple "Top 21 AI decision model use cases".
  - onepoint French overview (dev.to).
  - Inkling-2-Mini-TTH (Hugging Face).
  - Qiita: czmilo (OpenAI Decisions spam filter), T_death (d3 OCR).
  - 7thcode Assistant router parts 2–3 (Jev stage not measured).

### Added 2026-12-12

- **Pathology reports: decision models extract 25 fields, and uncertain answers escalate to an LLM (Mallick and Roy; arXiv 2611.20129, Nov 15; backfill)**: 1,113 oral-cavity cancer pathology reports from one centre, checked against its prospectively maintained clinical database.
  - Tev1 4B: 0.917 field accuracy, the same as Qwen3.5 9B (0.918), at 15 s vs 61 s per report. Nimble 9B: 0.862. GLM-5.3-flash: 0.986.
  - ECE was 0.022–0.026, but errors within single fields were not flagged. Sending answers with probability below 0.94 to GLM raised accuracy to 0.982, with 38% escalated (simulated).
  - Independent result. https://arxiv.org/abs/2611.20129
- **Triage with 16 decision models on 10,000 real symptom-checker cases (Kopka et al.; arXiv 2611.31012, Nov 23; backfill)**: 72.1% correct at best on 233 synthetic cases; only 56.1% agreement with the existing algorithm on real cases. Emergency recognition AUROC was 0.87; at a 5% error margin it could decide about half of users.
  - The authors say decision models should not replace triage engines. Independent result (negative for replacement). https://arxiv.org/abs/2611.31012
- **The control-flow tax: Jev routes agent actions while Sol writes documents (Cheng, Wang, Jiang, Li; arXiv 2611.32365, Nov 24; backfill)**: in the baseline, routing was 42.5% of cost. In 480 runs over 4 software tasks, Jev routing cut cost 49.6% and time 33.2% on the first task, and cost 40.5–42.9% on the others.
  - On 100 retail states, both picked accepted actions 100/100, with Jev 97.88% cheaper. Independent result (lab). https://arxiv.org/abs/2611.32365
- **polish-law-lean: an LLM proposes statutory drafting defects, decision models triage, Claude verifies (Mateusz Kardas; GitHub Dec 11)**: SubQ Savant read 1,169 Polish statutes in full ($9.16 in total). SubQ Snap 1.3 ranks its proposals with the whole statute as state, and Jev triages delegations for about $0.10. Claude checks each finding; selected ones are proved in Lean.
  - Confirmed: 52 dangling references, 101 internal defects, 30 dead EU references, 22 regulations without a legal basis, 20 regulations never issued and 91 metadata errors. Of 366 LLM indications read so far, about 14% were real.
  - Snap vs Jev: 40/46 vs 34/46 (42/46 with the full statute); 92% vs 75% of bad pairs caught. But Snap made 36 vs 11 production flags, 28 of them noise, and Jev is 2–5× faster.
  - Community demo on real public data, not checked by a lawyer. https://github.com/mateuszkardas/polish-law-lean
- **NHTSA complaints: Valen-Decision-1.5-2B vs Qwen3.5-2B (DiniIrdina course project; GitHub Dec 12)**: 80 real 2025–26 complaints with hand labels, sorted into 6 component groups. Micro-F1 0.873 at 0.40 s vs 0.667 for Qwen without thinking, and 0.857 with thinking at 75.8 s.
  - Community demo (student, small set). https://github.com/DiniIrdina/Decision-Models-vs-Ordinary-LLMs-for-Classifying-Vehicle-Safety-Complaints
- **GitHub Actions workflow smells: Jev vs GPT-6 Luna (Gheyi et al.; arXiv 2611.31421, Nov 23; backfill)**: 1,710 manually validated pairs. Jev 1.13 micro-F1 79.69% at 0.5 and 85.43% with fold-tuned thresholds. Luna is comparable but left 247 unresolved, and label-preserving rewrites change more than 3% of decisions.
  - Independent result. https://arxiv.org/abs/2611.31421
- **Phishing email: Jev 1.13 vs 3 LLMs on 1,500 emails (Malik et al.; arXiv 2611.23683, Nov 18; backfill)**: Jev accuracy 79.67%, precision 71.43%, recall 97.97%, F1 82.62%. Cheapest ($0.0151 per 1,000) and best calibrated.
  - Independent result. https://arxiv.org/abs/2611.23683
- **Edit recommendation: a decision model gates LLM-predicted edits (Kikuta, NTT; arXiv 2611.21155, Nov 16; backfill)**: built from real WildChat logs. The trained gate raises pass@5 among shown suggestions by 12–25 points.
  - Independent result (lab). https://arxiv.org/abs/2611.21155
- **Beyond Plain MCP: a decision layer before code mode did not help (Abhishek Rai; arXiv 2611.19123, Nov 14; backfill)**: preregistered with a sealed split. Code mode cut tokens 70–90%; adding a decision-model tool preselector gave non-significant gains for weak agents and a small cost for the strongest.
  - Negative result. https://arxiv.org/abs/2611.19123
- **System One decision models for malware detection (Basciano, Farina, Monteleone; arXiv 2611.20699, Nov 16; backfill)**: a single verdict question gives AUROC 0.40–0.86 across 13 models; 32 atomic questions plus gradient-boosted trees recover the evidence (S1Mal). Tested on BODMAS and SOREL-20M.
  - Independent result. https://arxiv.org/abs/2611.20699
- **Microsoft "Owning the learning loop": decide, then reason (Microsoft Command Line, Dec 11)**: Microsoft-Decision-1 makes fixed-list choices and routes; MAI Code 1.1 Flash writes bids and account plans.
  - All synthetic: more than 6× faster than prompted GPT-5.4 on routing. A fine-tuned SmolLM3-3B scored 0.944 on 2,000 hard decisions (+0.102 vs GPT-6 Astra), about 36× faster and about 190× cheaper at a proxy price.
  - Vendor claim. https://commandline.microsoft.com/owning-the-learning-loop-continuous-improvement-down-to-the-weights/
- **Cloudflare Clef 2 on Workers AI (Cloudflare changelog, Dec 11)**: a mixture-of-experts Qwen4 backbone with open weights, $0.24 per million input tokens, about 100 ms, 32 images per request. It beats Jev 1.14 on every listed benchmark.
  - TypeSafe workflow evals: invoice 72.2 vs 71.1, customer service 74.5 vs 78.3 (Jev wins), security incidents 71.7 vs 60.8.
  - Vendor claim. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/
- **Clash Royale Bench (Markov Studios, Dec 10)**: 8 decision models, 56 matches and 33,916 real-time decisions for $8.85. Liquid d1.3 Ultra leads at 1780 Elo and $0.022 per match; Jev 1.14 and Decider v1.2 are last at 1175; a human scores 1940.
  - Elixir patience predicts Elo (r = +0.82). modaic-ai published an independent harness on Dec 12, with no results yet.
  - Independent result (game). https://www.markovstudios.com/research/clash-royale-bench
- **Note tagging: Jev proposes tags from a fixed list, Claude may only remove (kiririmode, Qiita Dec 12)**: replaced Claude-suggested tags, which had grown to 300 with 100 used once. Growth "settled"; no after-numbers.
  - Community demo (personal production). https://qiita.com/kiririmode/items/63a5f8b1f375f8ee5044
- **PE-AIO: Gemini Decision 1 plus code score the content, the LLM only writes the report (Eito Atsuta, Qiita Dec 12)**: LLM scoring had varied from 77 to 100 on the same target. With the decision model, a rerun after a generator timeout gave identical scores.
  - Community demo (self-promotional framework). https://qiita.com/Eito-Atsuta/items/f5ec4fbc4caa8e2d2c7c
- **Grounded: support-reply policy check, offline rules vs Jev (namanrana16; GitHub Dec 11)**: exact verdicts on 102 drafts, 68 offline vs 80 with Jev; on hard paraphrases, 2/20 vs 13/20. 0 false approvals; 382 ms vs 1.2 ms.
  - Community demo. https://github.com/namanrana16/Grounded
- **Obs-ReAct: a decision gate flags unexpected observations for the LLM agent (redromnon; GitHub Dec 11)**: with pplx-decider-v1.3, interaction@1 rose from 1.7% to 53.3%. The LLM sometimes ignores the flag.
  - Community demo (research code). https://github.com/redromnon/Obs-ReAct
- **AGIA: a Gemini Decision 1 guardrail (fmind; GitHub Dec 12)**: 403 sealed held-out samples from 4 public security datasets. F1 0.945, AUC 0.994, 3.7% FPR at 95% TPR, about $0.18 per 1,000.
  - Community demo. https://github.com/fmind/agia
- **Watermelon: Jev checks program status labels against their own facts (shashwatc12)**: 30 synthetic updates. 7/8 caught, 0/20 false alarms, $0.027 per 1,000.
  - Community demo. https://github.com/shashwatc12/watermelon
- **Jev confidence → abstention replication (rdji20; GitHub Dec 11)**: Kumaran et al. items. ECE 0.033 raw, with no rescaling needed, but correctness AUROC 0.724 vs GPT-4o's 0.90. Preregistered.
  - Independent result. https://github.com/rdji20/jev-confidence-drives-abstention
- **AI Reply Detector for X (amicatek)**: at a 0.7 gate, Jev 1.14 precision 1.000 / recall 0.376; Liquid d1.3-ultra 0.978 / 0.518.
  - Community demo. https://github.com/amicatek/ai-reply-detector
- **Twelve Angry Models: a d3-edge jury on USAspending conflict paths (addadi)**: a verdict that flips with evidence; 0–12 on names alone, 12–0 after reading the graph paths.
  - Community demo. https://github.com/addadi/twelve-angry-models
- **JEV shrinkage study (Nick Bernardini, MIT 9.520)**: a decision model matches a prompted model 30–90× its size when the information is in the input, with no advantage on knowledge tasks.
  - Independent result (course research). https://github.com/NickBernardini/JEV_shrinkage
- **Croma + Jev: Colombian public records triage template (croma-labs, GovTech Hackathon)**: 376 real records. Jev answers, readable rules decide, and uncertain cases go to a person. No accuracy reported.
  - Community demo. https://github.com/croma-labs/croma-jev
- **noiseJev: streaming speech-fault detection (KanuToCL)**: 80.4% of 570 faults caught vs 74.0% for AADD; 277× real time.
  - Community demo. https://github.com/KanuToCL/noiseJev
- **Perplexity Decider on NVIDIA NIM (Dec 12)**: hosted v1.3 vs container v1.2 (no "locate"). Launch.
  - Vendor claim. https://dev.to/paullovelace/perplexity-decider-lands-on-nvidia-nim-free-hosted-v13-self-hosted-v12-1h5e
- **Liquid d1.3 (lite) launch and OrcaRouter error-cost analysis (Dec 11)**: $0.02 vs $0.042 per million tokens for the ultra, with no independent score yet.
  - Vendor claim plus explainer. https://www.orcarouter.ai/blog/d1-3-vs-d1-3-ultra
- **safeagents-judge-bench (HF leaderboard; dev.to Dec 12)**: 661 coding-agent tool calls judged allow or block. clef-flash 0.893 balanced accuracy, clef-omni 0.877.
  - Unverified (leaderboard summary). https://dev.to/_0e3192755d4df45b92/puede-una-ia-bloquear-las-llamadas-peligrosas-de-un-agente-de-codigo-pocket-darwin-180b-gguf-18ed
- **Checkhound: three-way prompt-injection decision models (Daniel Petro, dev.to Dec 11)**: baseline binary detectors blocked 91.8–100% of safe actions the agent had already resisted.
  - Community demo (author's preprint). https://dev.to/daniel_petro/checkhound-stopping-prompt-injection-without-breaking-working-ai-agents-1pog
- **ai-review-action: an LLM proposes PR findings, SubQ Snap or Jev judges keep / uncertain / drop (jander99)**: design only.
  - Community demo. https://github.com/jander99/ai-review-action

### Added 2026-12-13

- **Decision2Care: a decision model works up 546 real emergency admissions (Bao, Wu, Wienhold et al.; arXiv 2611.23700, Nov 18; backfill)**: Jev answers typed questions, a deterministic controller picks the next step. MIMIC-IV admissions to Beth Israel Deaconess, 12 diseases.
  - Accuracy 86.5% vs 86.1–91.7% for an LLM agent (GPT-OSS-120B, GLM-5, Claude Sonnet 5). Median 2.2 s vs 92–100 s. $1.31 for all 546 vs $20.5–79.7.
  - The most confident 49.3% were 98.5% correct. Death prediction AUROC 0.871 (8,565 entries), as good as 3 ICU clinicians on 72 cases.
  - Retrospective. Independent result. https://arxiv.org/abs/2611.23700
- **FinVeriQA: a decision model routes, an LLM writes, Python computes (Rajpurohit et al.; arXiv 2611.25071, Nov 18; backfill)**: SEC filings and live quotes. Laya routed 0.85 vs 0.52 for Mistral-7B (86 vs 68 of 100 decisions, p = 0.0003); DeepSeek-R1-8B reached 0.79 at about 9.9× the time. Mistral was better at sentiment (0.93 vs 0.88).
  - Mistral computed 29% of 100 calculations right vs 100% for Python. Two live answers passed validation with the wrong company's figures.
  - Small, model-assisted labels. Independent result. https://arxiv.org/abs/2611.25071
- **Dharma-AI hackathon: a 600M decision model decides what may leave the company and which LLM answers (Dharma-AI, HF blog, Dec 9)**: Liquid d1-600M fine-tune rates page sensitivity and task complexity; easy stays on local Nemotron, medium goes to Claude Sonnet, complex to Claude Opus. About 60 ms per decision.
  - 98.5% on a synthetic test, 68.0% on real traffic, 87.6% after one night of continuous learning with Nemotron as judge and a 45-item audited gold set.
  - Weekend build; real-traffic volume not stated. Published case (company test). https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx
- **Jev vs real Nasdaq-100 outcomes (Zając and Dyrek; arXiv 2611.26716, Nov 19; backfill)**: 88 weeks from January 2025. No model beat the base rate on direction. Raw Jev forecast declines at 0.48 vs 0.38 observed (ECE 0.10); a base-rate shift cut ECE to 0.015.
  - Half-Kelly: 3.1% a year raw, 14.5% after the shift, 15.3% buy-and-hold. Independent result (negative for raw use). https://arxiv.org/abs/2611.26716
- **LawOrMaker: five decision models judge 376 Bangladeshi acts, and only the lawmaker header changes (Sakhawat and Raiyan; GitHub, Dec 12)**: repeal probability +0.21 under a military-rule header; 23–64% of acts flip to repeal depending on the model; placebo header ±0.000. 39,903 answers for $2.21.
  - Independent result (bias audit, negative). https://github.com/sakhadib/LawOrMaker
- **AnyS1: one 4B System-1 for the routine decisions of any agent workflow, LLM fallback below a threshold (Li et al.; arXiv 2611.23751, Nov 18; backfill)**: episode cost −75–91% and model-call time −63–92% with reliability kept, on 3 unseen benchmarks. Independent result (lab). https://arxiv.org/abs/2611.23751
- **SOARS: decision-model reranking for search agents (Bigdeli et al.; arXiv 2611.32917, Nov 24; backfill)**: GPT-5.4 Mini 73.9% → 84.7% on BrowseComp-Plus, search calls 23 → 14. Independent result (benchmark). https://arxiv.org/abs/2611.32917
- **Needwise: conversational recommendation from typed decisions (Kim et al.; arXiv 2611.31175, Nov 23; backfill)**: nDCG@10 0.383 vs 0.343 for GPT-6 Sol on Google Local; 2.5 s vs 5.6 s median. Catches only 19–27% of withdrawn needs. Independent result. https://arxiv.org/abs/2611.31175
- **LoopRoute: decision model by default, LLM only when the agent loops (Yu et al.; arXiv 2611.25363, Nov 19; backfill)**: success over Jev alone +21.0% / +60.1% / +30.1% on ALFWorld, MapReader, TextWorld, at far lower API cost than full LLM control. Independent result (games). https://arxiv.org/abs/2611.25363
- **Beveridge open decision models (Jothi and Sathiskumar; arXiv 2611.18655; backfill)**: 0.4B model 93.0% on an operations-document benchmark vs 91.1% for the best general LLM and 87.9% for a commercial System One API; hands over 76% of decisions at 95% accuracy; 4.9 ms on an H200. Vendor claim (authors' benchmark). https://arxiv.org/abs/2611.18655
- **Disclosure bias in AI reviewers (Leysen et al.; arXiv 2611.30410, Nov 23; backfill)**: 23,652 reviews of 150 ICLR submissions by Jev and five LLMs. All rate "AI did all the work" lower; the "AI research agent" statement lowers Jev, Sonnet and Argon significantly. Independent result. https://arxiv.org/abs/2611.30410
- **Multilingual emotion: decision models vs LLMs vs encoders (Piccolo et al.; arXiv 2611.27721, Nov 20; backfill)**: zero-shot about 1 macro-F1 below a target-tuned encoder over 10 datasets in 5 languages; OpenAI's decision endpoint matches GPT-6 Luna at a fifth of the median latency. Independent result. https://arxiv.org/abs/2611.27721
- **Gemini Decisions API beside a live voice agent (atoramis, Qiita Dec 13)**: next action right in 5/7 and 7/7 scripted scenes, but verdicts took about 1 s (published 150–250 ms) and arrived before the voice model spoke in 0/24 and 0/30 turns. Better as a call monitor than a controller.
  - Community demo, negative result on latency. https://qiita.com/atoramis/items/6446da71c34b72f20706
- **Jev on 1,000 Brazilian 2022 election news items (oscarhtb; GitHub, Dec 12)**: accuracy 83.3%, AUROC 0.919; 99 of 500 false items predicted true. Community demo. https://github.com/oscarhtb/experimento-jev-noticias-2022
- **GitHub Copilot decision models (GitHub changelog, Dec 12)**: public preview on all Copilot plans; `decisions.ask` with up to 32 questions; `copilot -p --decision`; gpt-6-luna-decisions and microsoft-decision-1-1. Launch news, no numbers. https://github.blog/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
- **Lodestar S1 vs Jev (Lodestar-Inference; GitHub, Dec 12)**: 741 public items; AUROC 0.9754 vs 0.9688, F1 0.913 vs 0.812, FPR 4.2% vs 2.1%, cost 5× lower. Vendor claim. https://github.com/Lodestar-Inference/lodestar-vs-jev-benchmark
- **Bielik 11B v3.2 decisions API for Polish (Blixild AI; dev.to, Dec 12)**: approval and deadline questions 8/12, 12/12 when code computes the amount or date first; 30-department routing 16/17 → 17/17 with descriptions. Vendor claim, tiny tests. https://dev.to/jacek_garbuliski/a-decisions-api-for-polish-text-with-bielik-11b-v32-36cc
- **Artemis-Decision-9B (TurinTech, HF Dec 9)**: Decision Index 40.6 → 64.3; KernelBench "which idea first" lift 0.145 → 0.316 on 52 problems; 4.9 GB GGUF loses 0.3 points. Vendor claim. https://huggingface.co/blog/turintech/artemis-decision
- **Ignite Xbox player-feedback demo rebuilt (romanvrable; GitHub, Dec 13)**: Microsoft-Decision-1.1 sorted 605 comments in 15.6 s for $0.0165; GPT-6.1 Sol did 67 for $0.1085. No accuracy check. Vendor demo. https://github.com/romanvrable/mai-decision-xbox-demo
- **dslpy / dslprob: decision-model probabilities to choose documents for hand-coding (Neal Caren; GitHub, Dec 13)**: simulation on 4 human-labelled datasets with real Jev probabilities; the cascade design cost 1.5–1.6× the labels on 3 of 4. Independent tool. https://github.com/nealcaren/dslpy
- **Backfill arXiv, agents with an LLM and a decision model**: Vanguard 2611.23917 (2B draft judged by a decision model matches its 8B target); Bel 2611.27222; BLaDe 2611.35411 (14.76% → 40.38%); RTL harness 2611.28667 (Pass@1 +5.4–7.1, cost −11–14%); Relay-Router 2612.10269 (−42% cost at strong-model quality); AdaptRouter 2611.30162; BJAS 2611.19225 (solver time −97%); LoopSeek 2611.28635; NightWatch 2611.28947. Independent results (lab).
- **Backfill arXiv, safety**: PrismGuard 2612.06137 (AgentDojo attack success 36.58% → 8.26%); Jev-as-a-Reward 2611.20955 (HarmBench 0.287 → 0.033, blind spot remains); AgentDoG2 2611.41434; financial-services red-teaming 2611.26998. Independent results.
- **Backfill arXiv, negative or caution**: hexfolk 2611.28713; UAVBench edge deployment 2611.28331; MM-SystemOneBias 2611.26557; Laya attacks 2611.31347; Laya compression 2611.26339; option order in vision 2611.37999; GeoDecisions 2611.30564; DecisionAD 2611.41111 (commercial decision models differ by up to 0.38 between "anomalous?" and "normal?"); Clef-flash localization 2611.21995; MedMCQA System 1 2611.23832.

### Added 2026-12-14

- **GongCue: Gong's 9B decision model reads a sales call once and decides what the LLM sees (Gong NLP and AI Research; Gong blog, Dec 4; backfill)**: tags calls, points to transcript lines, reranks search and guides agents; the LLM writes from what GongCue selects. On 702 real production questions it beat Gong's hosted LLM on 4 of 8 tasks by 9–21 points (finding calls that answer a question 79% → 91%; tool selection 88% → 97%) and tied or edged the rest.
  - Tag F1 0.890 vs 0.769 for production tag classifiers (1,783 pairs, 1,073 companies). 128 ms per question, about 11× faster than rereading the call. Hosted Jev tags better (0.827); Microsoft Decision-1 calibration 3× worse.
  - Labels are model-made; rare behaviours weak (F1 0.46–0.67); moving into production. Published case (company test). https://www.gong.io/blog/gongcue-fast-decision-model-sales-conversations
- **Systematic-review screening with Jev (Matsui and Takaesu; MDPI *Information* 17(11):1160, Nov 17; backfill)**: 4,527 human-screened records from two bipolar-disorder reviews. At a prespecified 0.5 cutoff, sensitivity and specificity 99.6% and 98.9%, and 93.2% and 93.5%. Similar to or better than GPT-5 mini and GPT-6 Astra.
  - API cost per 1,000 records: $0.043 vs $0.57 vs $7.39. Every finally included report kept in all runs. Independent result. https://www.mdpi.com/2078-2489/17/11/1160 · https://github.com/matsuikentaro1/jev-title-abstract-screening
- **WhatsApp football sign-ups with a decision model in the stack (Healy and Weir; arXiv 2612.18583, listed Dec 14)**: a fine-tuned Strands Decider 2B beside RoBERTa in a tree-ensemble stack; 17,769 messages. Macro F1 0.855 vs 0.842 for the previous production stack (p = 0.003). At 95% precision it automates 70% of sign-ups and 86% of withdrawals; a chatbot confirms the rest.
  - Live for a 170-member group since Nov 26. Published case (production), small. https://arxiv.org/abs/2612.18583
- **Sifto: decision models pre-check every LLM news summary (enjoydarts; Zenn, Dec 14)**: 30 days of logs, 18,013 articles. 72,268 Jev and Liquid D1/D1.2 fact and faithfulness pre-checks cost $7.94; Jev p50 131–142 ms, p95 under 200 ms. Escalations go to a GLM verifier; all quality checks $15.16 a month.
  - Jev passes 23–27%, D1.2 44–71%; no human answer key. Published case (production logs). https://zenn.dev/enjoydarts/articles/55cfef33199d86
- **Complaint triage on 176 real CFPB complaints (yigit353; GitHub, Dec 13)**: answer keys from real outcomes. "Money back?" AUC Jev 0.752–0.756 vs Claude Haiku 0.709–0.749. Routing about 0.85 for all. Jev 0.22 s and $0.044 per 1,000 emails vs 1.4 s and $0.40. The LLM wins extraction.
  - About 6× faster and 9× cheaper than a small LLM, not the vendor's 194× and 445×. Independent result. https://github.com/yigit353/complaint-triage-test
- **LectuLibre picks word senses with Jev (LectuLibre; dev.to and blog, Dec 14)**: 40 words from a real book: first sense 30%, Jev 95%, DeepSeek 100% at about 9× the cost. Shipped Jev alone; low-confidence cases become a dictionary work queue. About $0.10 per book.
  - Published case (company test → production), small. https://dev.to/jacob_gong/we-used-the-jev-model-to-pick-the-right-word-meaning-accuracy-went-from-30-to-95-at-000002-a-4jh7
- **route-or-not: routing between OpenAI models (kemlow; GitHub, Dec 14)**: 2,600 graded questions, 8 configs. No router beats a random mix of two models. OpenAI Decisions API zero-shot AUROC 0.50–0.67; its `tier` choice lost 8.4 points vs the mix. One decision call costs more than letting the cheapest model answer.
  - Independent result, negative. https://github.com/kemlow/route-or-not
- **Decision models in a support RAG pipeline (Marc Leonardi; dev.to, Dec 14)**: rerank a 30-article shortlist: complete in the top 3 for 34/42 (Jev) vs 31 (Qwen3-Reranker), 28 (Luna) and 22 (hybrid). As a filter, off-topic share 20% → 5%, but complete lists 29 → 26.
  - Community demo, synthetic questions. https://dev.to/m-leonardi/where-do-decision-models-fit-in-a-rag-pipeline-34gf
- **Removing position bias in decision models (Rao and Callison-Burch; arXiv 2612.17970)**: cyclic option shifts changed 10–41% of answers of 4 of 5 deployed decision models. Rev, with isolated recurrent state, changed 1 of 400. Independent result. https://arxiv.org/abs/2612.17970
- **SciFact claim verification (aleksandryessin; GitHub, Dec 14)**: 90 pairs. Jev 87.8% at 406 ms vs Gemma 4 12B 90.0% and GPT-6 Luna (low) 76.7%. 24 of 28 automatic confirmations right. Independent result, small. https://github.com/aleksandryessin/jev-scifact-eval
- **EfficientJev (Jeon et al.; arXiv 2612.17597)**: data-free option-order debiasing with O(log K) orders; 1.3–3.8× lower latency than prior methods over 16 models and 18 benchmarks. Independent result (method). https://arxiv.org/abs/2612.17597
- **Label-free router corrections (Bodner; arXiv 2612.17661)**: kNN smoothing +6, T3A +8 points; balancing corrections lose about 19 points on skewed traffic; most pre-registered hub predictions failed. Independent result. https://arxiv.org/abs/2612.17661
- **QCeNN-Laya (Tavakkoli et al.; arXiv 2612.17792)**: a 24-qubit simulated student got 23.3% vs 28.0% for Laya (p = 0.523). Negative. https://arxiv.org/abs/2612.17792
- **Per-step thinking depth by Jev in coding agents (petittomato; Zenn, Dec 14)**: 36 paired sessions, pass 18/18 in both arms, cost −5.4%. Offered as an MCP tool, agents called it 0 times in 8 runs. Community demo, partly negative. https://zenn.dev/petittomato/articles/ai-model-cost-performance-6
- **Voice-driven slides (haruto-kamijo; Qiita, Dec 14)**: d1-Omni-2B advanced 14/14 slides correctly, but on 20 off-topic utterances it advanced all 15 steps at 0.5 and 9 at 0.6. The author shipped text and embeddings instead. Community demo, negative. https://qiita.com/haruto-kamijo/items/b34ebc409c2f8fe144f4
- **Kafka CVE triage with a local judge (alginte; dev.to, Dec 14)**: Jev and d1-omni:600m disagree on most of 11 CVEs; local confidences median 0.15 on 670 records, so thresholds must be recalibrated per judge. Vendor demo. https://dev.to/alginte/a-local-decision-model-for-a-kafka-streams-app-through-spring-ai-and-ollama-19dd
- **Arbiter-8B, a finance decision model (Ternary Capital, Nov 14)**: EDT corporate events 94.2% vs 90.8% (OpenAI Decisions API) and 88.3% (Jev 1.14); FOMC level at about 67%. Vendor claim. https://ternary.capital/blog/arbiter-8b/
- **New open decision models (vendor claims)**: Decibel-30B-A3B (Decagon, audio, 89.0% on its own benchmark, 121 ms); MANTA-27B (Stanford Gevaert Lab, 86.1% on 6,700 clinical decisions vs 74.6–76.0% for frontier LLMs); Keel (LLM tokens −75.8% at a 0.6 gate on held-out suites, −44.9% on a blind suite); span-02 (Decision Index 62.6 at 33 ms); TinyDecide (10.4M, ESP32); Inola Decider Open (3.8B); WATR Decision MX (Mexican Spanish).
- **Production apps with no accuracy numbers**: Dishworthy (Jev in 10+ features of a paid iOS app; dev.to Dec 13), dumplingmoney.com (Jev auto-categorises household transactions; HN Dec 14), Safie's imajev test on 5 camera stills (5/5 vs 3/5 for Qwen3.5-4B).

### Added 2026-12-15

- **A decision model's pass rate halved in production with no change on the operator's side (enjoydarts, Sifto Part 2; dev.to, Dec 15)**: Jev and Liquid D1/D1.2 pre-check every LLM news summary and decide whether a GLM review follows. D1's faithfulness pass rate fell from 88.8% (6,926/7,802, Nov 1–14) to 44.3% (Nov 21–30), 11 days before the switch to D1.2; thresholds unchanged. Detailed LLM reviews +97% on +21% articles; spending +35.6%.
  - Control: Jev on the same articles 26.1% → 25.5%. No answer key; provider change not confirmed. Published case (production logs). https://dev.to/enjoydarts/i-investigated-my-rising-llm-costs-and-found-that-my-ai-judges-pass-rate-had-halved-2c0a
- **Everyday AI: a more accurate fine-tune let more wrong supplier matches through (Tom Edwards, Everyday AI Field Notes, Dec 10)**: supplier matching behind a production gate (low confidence goes to a reasoning LLM or a human). First-choice accuracy Jev 1.14 89%, stock Kev-4B 74%, own fine-tune 96%; wrong accepts 0.4%, 4.2%, 1.6%.
  - No sample size or review load given. Published case (company test). https://witheveryday.ai/field-notes/jev-enomics
- **Open decision models vs Jev on regulated text (Narayanasamy, University of Luxembourg; arXiv 2612.22646, listed Dec 15)**: 8 models, 13 datasets (tax statutes, NDAs, insurance policies, privacy policies, FDA recalls, drug events, central banks, prompt injection), 27,740 items. Open 27B Decider and InnerJev match Jev on pooled AUROC (+0.001, −0.005); Jev changed 1.06% of answers on identical repeats, local models 0%. Jev $0.017 vs $0.05–0.12 per 1,000 on a rented A100.
  - Independent result; code and raw outputs public. https://arxiv.org/abs/2612.22646 · https://github.com/shaman-narayanasamy/system-one-eval
- **LoMASA: decision-model gate for B2B quote changes, LLM writes (Liu and Du; arXiv 2611.11234 v2, Dec 14)**: 1,512 simulated decisions from public supply-chain data. 38.0% settled automatically (2.67 s), accuracy equal to the rule baseline (0.894), below-floor commitments 15 vs 26 (2.61% vs 4.53%) at the cost of 90 unnecessary escalations. The 27B LLM decided 1.5% of cases itself; its value was writing.
  - Simulation; the "decision model" is a 35B MoE read by option probabilities. Independent result. https://arxiv.org/abs/2611.11234
- **Ollive AI checks agent conversations with OpenAI's Decisions API (OpenAI customer story, Dec 14)**: AI-liability insurer turns contract and regulatory rules into questions over each agent session (healthcare, legal); Codex traces and tests fixes. "8% more accurate" than one customer's own evaluations in a pilot; no base or sample.
  - Vendor claim. https://openai.com/business/customer-stories/ollive-ai-decisions-api
- **VoiceCore: four decision models pick the FAQ document for a voice agent's LLM (Shinichi Noguchi; blog and Qiita, Dec 15)**: 8 trees × 20 questions × 3 runs. Top-1 Jev 68.8%, Clef 2 67.8%, OpenAI 74.6%, Gemini 76.8%; off-topic questions correctly not searched 12, 29, 30 and 12 of 30; p50 323–715 ms; $0.16–0.57 per 1,000.
  - Partly AI-written documents. Published case (company test). https://shinichi.noguchi.jp.net/blog/2026-12-15-voicecore-decision-models.html
- **Jev Router loses to a strong-plus-cheap model pair (Perplexity via The Decoder, Dec 15)**: 158 agent tasks: pair 53.1% at $3.32 per task; OpenRouter Auto 41.4% at $7.06; Jev Router 40.9% at $6.94. Single runs, competitor's benchmark, primary behind a captcha. Vendor claim, negative. https://the-decoder.com/perplexity-says-pairing-a-strong-ai-with-a-cheap-one-beats-automatic-model-routers-on-agent-tasks/
- **Decision models as agent safety judges (Chen et al., Nanjing University; arXiv 2612.19660)**: 17,569 instances at five checkpoints. Jev-1.14 84.22% and D3-Mini 84.96% average F1, 16+ points above guardrails, level with frontier LLM judges except on tool calls and injected content. Jev $0.018–0.05 per 1,000 checks. Independent result. https://arxiv.org/abs/2612.19660
- **Lead-scoring consistency (Prakhar Srivastava; GitHub, Dec 14)**: 50 real companies × 20 runs, 4,000 calls. Score changed on 7/50 (Jev), 6/50 (Claude Opus 5), 31/50 (Kimi K2.6). Jev $0.031 vs $3.61 per 1,000, 85 vs 697 ms. Community demo; no answer key. https://github.com/Prakhar9088/LLM-Lead-Scoring-Consistency
- **Shield-Jev 1.0 for governance, risk and compliance (Ant International; arXiv 2612.21442)**: 9B/27B, macro accuracy 82.15%/84.26%, ECE 0.065/0.060; absent-option success falls 89.7% → 31.0% on unseen sources. Vendor claim. https://arxiv.org/abs/2612.21442
- **BlitzRank++: decision models as rerankers (Sharifymoghaddam and Lin, Waterloo; arXiv 2612.22833)**: pplx-decider beats Cohere Rerank 5 Pro by 1.8 nDCG@10 at 59% of the cost. Independent result. https://arxiv.org/abs/2612.22833
- **Martelo-1, Brazilian Portuguese decision model (Maritaca AI; arXiv 2612.19516)**: 4.2B, 75.6% mean on 11 sets; best of 28 models at routing federal-gazette acts to the issuing ministry (82.9%). Vendor claim. https://arxiv.org/abs/2612.19516
- **Typed decision models in transportation (Zhang et al.; arXiv 2611.22926 v2)**: Jev and GPT-6 Luna Decisions trail a multinomial logit on Swissmetro mode choice; gating and fusion with the logit add 2.3 and 5.8 points. Independent result, mostly negative. https://arxiv.org/abs/2611.22926
- **More Tuesday arXiv**: AS1Bench (18 decision models 44.3–76.2% on 15,696 agent items; 2612.22634); Valen-Decision-1.5 (4B routes 76.1% of BANKING77 tickets at 1.85% error; 2612.19976); TrustJev v2 (2610.34826); RL with decision-model step rewards v3 (2611.27068); memory for LLM group decisions v2 (2610.37624); TFM-as-Policy (10% vs 100% Act 1 clears vs Codex-only; 2612.21758); Sphota-240M (2612.19228).
- **Beaker: code does the checkable work (Matt Winters, Beaker, Dec 11)**: on 1,992 DecisionPivot groups seven decision models rose from 13.8–71.6% to 97.8–99.9%; an exact approval check runs in 2.7 ms in Python vs 972 ms with a model. Vendor claim. https://www.withbeaker.ai/blog/decision-model-optimization
- **Jev vs Claude Opus 4.7 on support routing (wisamulhaq; GitHub, Dec 14)**: 784 synthetic messages; equal accuracy, ECE 0.016 vs 0.078, $0.034 vs $13.78 per 1,000; Claude's errors easier to fix. Community demo. https://github.com/wisamulhaq/jev-vs-claude-routing
- **Knowing is not using (Nagy, Süle, Abonyi; GitHub, Dec 15)**: 35,090 answers; Jev recalls facts but chooses near chance when it must combine or project them; plans well when code writes each option's outcome. Independent result. https://github.com/ComplexSystemsIntelligence/knowing-is-not-using
- **jev_naics for insurance applications (jmurray10; GitHub, Oct 15; backfill)**: code builds NAICS candidates, Jev ranks, gates hold the rest; 0 wrong codes on small synthetic sets; 60 ExioNAICS descriptions: 36 defensible, 4 arguable, 0 indefensible, 20 held. Community demo. https://github.com/jmurray10/jev_naics
- **Jev with Foresight (Qu, Chen, Labi; arXiv 2611.05448, Nov 3; backfill)**: a world model predicts each action's consequences and Jev compares them; collisions 26.0% → 2.4% in simulated merging, 48.2% → 2.8% on 500 replayed NGSIM episodes. Independent result (simulation). https://arxiv.org/abs/2611.05448
- **Smaller items**: Chrome's experimental Decisions API in a Guess Who game (28/28 and 6/8 on 36 held-out questions, 38.5 vs 300.9 ms vs Kev-0.6B; dev.to Dec 14); DICE decision-native recommendation (arXiv 2610.34124); podman-desktop issue labelling with d3:2b (benoitf/action-label-triager, no numbers); marketplace anti-fraud with Jev (Hromo-Som, design); Dwango moderator election and Muse bookmark sorting (Qiita); AWS Japan plans Strands Decider for undecided bot tokens (Zenn).

### Added 2026-12-16

- **MANTA: a medical decision model takes the choices inside ten published clinical agent systems (Van Puyvelde ... Gevaert, Stanford and Ghent; arXiv 2612.23439, listed Dec 16)**: open MANTA-27B/4B (8.5M training requests; 87.8%/87.3% held-out vs 71.2% best general decision model; ECE 0.021) replaces every LLM choice over fixed options (route, rank, read, check, decide) while the LLM keeps writing. Improved 9 of 10 frameworks without fine-tuning: final answers +4 to +37 points, LLM work −43% to −82% at equal or higher accuracy (MedChain a quarter of backbone calls, MedRAX 57% of GPT-4o cost). One MANTA call beat the whole agent on ChestAgentBench (0.805 vs 0.435), REFUGE and PubMedQA. The 4B keeps every saving.
  - Public benchmarks, authors' own model, third-party frameworks. Independent result. https://arxiv.org/abs/2612.23439
- **NVIDIA Nemotron 3.5 Decision launch with partner results (NVIDIA technical blog, Dec 15)**: open 8B, about 18 ms per decision. SAP invoice-to-pay 98.7% of 4,062 held-out decisions, duplicate invoices "nearly 100%"; CrowdStrike detection triage +15% relative at about 1/5 compute; Thoughtworks banking assistant 59/66 hidden injections and 72/72 sensitive-data entries caught, 0.48 s vs 14.2 s for a reasoning model; Docusign classification F1 about 66% → 82% after LoRA; WRITER lead scoring +17 points (Palmyra Signal); Harvey "fewest false positives"; Factory, ServiceNow, Plurai.
  - Mostly one-line results without baselines or sample sizes. Vendor claim (partner tests). https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- **Scraping with Jev: decision model dispatches pages between a rule extractor and an LLM (Shah, Mishra, Shah; arXiv 2612.23053, listed Dec 16)**: Jev rates each extraction healthy/degraded/broken; healthy pages keep the rule output, the rest go to gpt-4o-mini. 8,000 SWDE pages: F1 0.710 vs 0.608 rules only vs 0.556 LLM only (hierarchical CIs strictly positive); LLM on 38% of pages; $0.84 vs $2.05 per 1,000 pages; Jev spend $0.62 total.
  - Public benchmark, small LLM. Independent result. https://arxiv.org/abs/2612.23053
- **Gemini Decision 2 launched (Google, Dec 15)**: multimodal, 256K context, 120–170 ms, $0.10 per 1M input and $0 output; ties first on the AA Decision Index (79). YouTube uses the Decisions API for recommendation content-quality signals; Google Shopping retrieval asks "is this offer good for buyers?" to prefer reliable, competitively priced offers; 30B+ decisions since the API's launch.
  - No outcome numbers. Vendor claim. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- **Encoder-to-Jev safety cascade (Mohammed et al.; arXiv 2612.24715, listed Dec 16)**: UltraBERT-150M screens every prompt and defers its least-sure 8% to Jev: ToxicChat F1 84.8 vs 79.8 encoder and 81.0 Jev alone; random deferral 79.9; latency 256.7 → 38.7 ms; JailbreakBench detection 61.3% → 83.2–85.9%.
  - Public benchmarks. Independent result. https://arxiv.org/abs/2612.24715
- **Hosted decision models over-flag agent-to-agent traffic (Salesforce AI Research; arXiv 2612.23324, listed Dec 16)**: OpenAI Decisions micro F1 28.8 with 3,285 false alarms for 870 true positives; Jev F1 66.9 with 1,569 false alarms vs 695–894 for Salesforce's 31B guards at the same F1.
  - Salesforce built benchmark and guards. Negative result for decision models as policy-conditioned guards. https://arxiv.org/abs/2612.23324
- **Jev weakest of four models on five years of stock news (Luo and Li; arXiv 2612.23047, cross-listed Dec 16)**: 150,623 articles, 361 equities, 2019–2023. Rank IC Jev 0.0095 vs 0.0204 (GPT) and 0.0241 (DeepSeek); net alpha Jev 5.34 bps/day (t 1.73) vs 11.43 and 10.92; Jev's complementary probabilities do not sum to 1 (−0.075).
  - Backtest. Independent result, negative. https://arxiv.org/abs/2612.23047
- **Refund decisions with Jev and a written policy (Ritza; GitHub, Dec 15)**: 1,000 test emails generated from known facts. Decision question alone 59.6%; policy in the request 91.1%; 15 policy questions with policy in code 93.1%; same answers into CatBoost on 600 labels 95.8%; Claude-written question loop 91.2%.
  - Synthetic emails, exact key, cached answers. Community demo. https://github.com/ritza-co/jev-refund-policy
- **NASA incident reports into fields with a decision model (Jacek Garbuliński, Blixild AI; dev.to, Dec 15)**: 1,000 ASRS reports vs NASA analysts' codes. Equipment problem 92%, severity 80% (baseline 62%); the 59% of answers at p ≥ 0.90 match 93%, the rest 57%; cause (18 options) 60%; maintenance-followed recall 78/196.
  - One run, vendor's own model. Vendor claim (public answer key). https://dev.to/jacek_garbuliski/how-to-turn-field-reports-into-structured-data-with-an-ai-decision-model-1i0i
- **Pre-registered clinical calibration test of Jev (Avnish Deobhakta; GitHub, pushed Dec 15)**: DDXPlus n = 1,000 top-1 Jev 72.0% vs Claude Opus 5 79.5% vs Opus 5.5 87.4%; Jev gave the true diagnosis exactly 0% on 62 cases (Claude 0). Ophthalmic (n = 80) Jev best calibrated (ECE 0.065).
  - OSF pre-registration; preprint pending. Independent result, mostly negative. https://github.com/avnish-deobhakta/jev-clinical-calibration
- **Gemini Decision 2 reviews video action labels (bzantium; GitHub, Dec 16)**: 200 NVIDIA Human-1M segments, 1,000 labels: AUROC 0.819 vs 0.735 (Decision 1) vs 0.641 (text only); at 90% real-label pass rate flags 53.5% of wrong labels; wrong verbs only 29%.
  - Synthetic errors on real data. Community demo. https://github.com/bzantium/gemini-decision-2-label-review
- **Google Cloud Japan: image-ad generate-evaluate-fix loop with Gecko, ADK and the Decisions API (Zenn, Dec 16)**: rubric broken into yes/no questions; Gemini judge with reasons about 11 s and $0.0050 per image vs Decisions API about 1.3 s and $0.00023 as a first-pass gate.
  - No accuracy. Vendor claim (design). https://zenn.dev/google_cloud_jp/articles/ccd3b3e843ebfa
- **Prompt optimisation for decision models (Bodner; arXiv 2612.23206)**: one sentence per option +3.5 points; optimisers +0.02 to +5.3 over 5,035 items (MetaTool up to +15.6); nothing on Banking77 fresh items. Independent result. https://arxiv.org/abs/2612.23206
- **Laya-IsoToken v2: ICD codebook switching (Zeqiang Wang; arXiv 2611.30196 v2)**: +5.36 micro-F1 over crosswalks on unseen ICD-10; grounding offline Gemma-4-31B to catalogue-valid codes +9.62 exact micro-F1. Independent result. https://arxiv.org/abs/2611.30196
- **Other Wednesday arXiv**: Medical SysOne (MBZUAI; 2612.23041, no single best route from generation to decision), SurgJev (2612.23356, surgical VQA +4.9–7.1 balanced accuracy, 1.8× faster), frozen 4B decision model plus symbolic controller for Sudoku/ZebraLogic (2612.23085), parallel decision probes for sequence labelling (2612.24258, up to 63× faster), ArguSway (2612.24974, decision models rate 20,160 debate speeches).
- **jina-decision-v1 (Jina/Elastic, Dec 15)**: open-weight 25.2B MoE (3.8B active); Decision Index 0.3 69.81 vs 69.70 pplx-decider-v1.3; own security benchmark 82.3 vs 74.4; $0.02 per 1M input tokens. Vendor claim. https://jina.ai/news/jina-decision-v1-a-general-decision-model-that-leads-on-security/
- **GitHub Copilot decision models (GitHub, Dec 12; App Developer Magazine, Dec 15)**: `decisions.ask` in the Copilot SDK and `copilot -p --decision`; GPT-6 Luna Decisions and Microsoft-Decision-1.1; public preview. Vendor news. https://appdevelopermagazine.com/Decision-Models-Arrive-in-GitHub-Copilot/
- **Articul8 Bivia interview (MediaNama, Dec 16)**: Intel spin-out's decision model routes between models and judges whether agent output suffices; abstains instead of thresholds; insurance claims and loans discussed. Cites an independent Layer2C Labs clinic-scheduling test (not opened). Vendor claim. https://www.medianama.com/2026/12/223-articul8-bivia-ai-decision-model/
- **Smaller demos**: Microsoft-Decision-1.1 grocery store triage vs GPT-6.1 Sol (605/605 vs 63/605 sorted in 10.85 s, 99.0% vs 100.0%, $0.039 vs $2.137 per 1,000; https://github.com/romanvrable/mai-decision-retail-demo); telecom intent validation with the open Jeff decision model (99.0% on 628 intents, 0.9% false accepts, 59.4% escalation; https://github.com/josephokyere100/intent-validation-agent); Polymarket news radar with Jev (paper trades −18.4% and −14.5%, mostly spread; negative; https://github.com/shubhamjoshipromail-svg/jev-market-radar); Energy-Jev v2 solar/wind/grid inspection triage benchmark (https://github.com/heimy2000/energy-jev).

### Added 2026-12-17

- **Ad agency in production: Claude builds and writes, Jev takes repeated yes/no and pick-one calls (Drew Dowd, performance-creative agency, anonymised; GitHub drew3826/ai-ops-systems, Dec 16)**: every Jev task is calibrated on past work with known answers; unsure items go to Claude or a person, claims always to a person. Keep or cut video takes: 219 segments, 89% overall, 97% on the 81% it is sure of; ad-script claims needing proof: 87 of 92 caught; keyword intent 82% overall, 98% on 60%; landing-page vertical 97%. Not adopted: B-roll beat 54%, B-roll match 41%, qualified sales call (about 15 of 85 wrong).
  - Self-reported, one labeller, no cost totals; replay file of one real run. Published case (production). Ad creative. https://github.com/drew3826/ai-ops-systems
- **Opus/Sonnet router decided by a decision model, replayed on 30 days of real prompts, would have saved 1.3% (pratikbin, createos.sh; dev.to, Dec 16)**: Liquid D1.3 Ultra (Jev 1.14 backup) scores each turn's difficulty; 2,666 prompts, 5,332 decision calls for $0.17, p50 445 ms; $3,708 all-Opus vs $3,660 routed; Sonnet turns saved $307, 266 model switches cost $259 in cache re-reads; turned off. Thresholds 0.5/0.7 save 14.1%/36.4% but send 22%/66% of hard prompts to Sonnet.
  - Labels from three judge models; one team's workload. Negative result (company test, real data). https://dev.to/pratikbin/we-built-an-opussonnet-router-for-claude-code-it-would-have-saved-13-4ck3
- **Thoughtworks banking assistant, primary write-up (Kavi Sekhon, Kopal Garg; Thoughtworks blog, Dec 15)**: Nemotron 3.5 Lightning writes replies, Nemotron 3.5 Decision 8B checks input and drafts. 457 synthetic conversations: injections 59/66 vs 47/66 with Lightning reasoning (2 false alarms in 391 for both), sensitive data 72/72 vs 64/72, routing 97% vs 95%, reply checks 91% vs 90%; 0.48 s vs 14.2 s per message on one H200; about 2.5× the GPU of Lightning without reasoning; trimming inputs cut GPU about 5×.
  - Synthetic data generated by NVIDIA models; vendor partner. Published case (company test). Banking. https://www.thoughtworks.com/insights/blog/generative-ai/reasoning-level-accuracy-without-the-reasoning-cost
- **CFPB complaint triage patterns on Gemini Decision 2 (Jason Bedford; jbed.net, Dec 16)**: 500 real debt-collection complaints, 25 sub-issues; one flat 25-option question 0.482 exact leaf vs 0.426 two-call cascade (McNemar p = 0.015), 140.6 vs 253.8 ms p50; naive 150-option version 4.8× the tokens and less accurate; flat leaves rescued 68 of 230 cascade misses.
  - Design study, no LLM baseline. Independent result (public data). https://www.jbed.net/blog/2026-12-16-tiered-decision-models/
- **Option-order gate and market-news triage on Nemotron 3.5 Decision, one DGX Spark (janaavula; GitHub, Dec 17)**: 210 orders priced from the real SPY chain; allow/review/block correct 69% when the model works out the loss vs 94% when code states it; should-block-but-allowed 20 → 0; 229-242 ms per order. News triage (40 invented items): direction 95%, all answers ≥ 0.9 confidence right.
  - Author's own cases and labels. Community demo. Trading operations. https://github.com/janaavula/Nemotron-3.5-Decision-DGX-Spark
- **Gemini Decision 2 picks video takes, finds UI bugs (Patrick Kelly, Google AI on dev.to, Dec 16)**: 200 clips of a 29-minute recording in one call, 2.4 s, under a cent, "almost every clip" matching the final edit, ~20× faster and ~18× cheaper than Gemini 4 Hydrogen; 32 of 33 UI screenshot bugs at about $0.16 per 1,000.
  - No exact agreement figures. Vendor claim. https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47
- **DecOne: small decision model picks a robot's next legal action and whether to execute, ask a larger model, ask a human or abort (Bhardwaj, Mukherjee, Pawar; arXiv 2612.26237, Dec 17)**: 1,364 held-out LIBERO events: action accuracy 0.852 (zero-shot 0.015), escalate accuracy 0.912 (always-act 0.831), ECE to about 0.021, regret 1.461 → 0.407.
  - Simulation benchmark. Independent result. https://arxiv.org/abs/2612.26237
- **JevAgent: decision head picks each next action in one pass (Tao Zhang et al.; arXiv 2612.26255, Dec 17)**: first in 4 of 6 BALROG games; beats leading mobile GUI agents on AndroidControl and AndroidWorld.
  - Benchmarks. Independent result. https://arxiv.org/abs/2612.26255
- **LingDT-Decision-Extract and VectraFlow-D (arXiv 2612.26357, 2612.25349, Dec 17)**: span extraction with decision heads (+3.24 macro-F1 from structured post-training); a streaming semantic-query system using decision-model operators (no performance data).
  - Method / software papers. https://arxiv.org/abs/2612.26357 https://arxiv.org/abs/2612.25349
- **TestMu AI Venus Eval Decision Model for voice-agent calls (TestMu AI blog, Dec 16)**: audio-only PASS/FAIL, 0-100 score, 33 metrics, four gates; voice-defect macro F1 0.984 on held-out clips with added defects; 1.5% of 2.49M unaltered turns flagged; content still needs an LLM judge or person.
  - Own evaluation, no customer. Vendor claim. Contact-centre QA. https://www.testmuai.com/blog/introducing-venus-eval-decision-model/
- **CodingCat.dev site search moved to Gemini Decision 2 (Alex Patterson; dev.to, Dec 17)**: 5 production queries, 131-342 ms vs 377-1,712 ms for Cloudflare Clairic; one query routed better.
  - Anecdotal. Published case (production). https://dev.to/codingcatdev/gemini-decision-2-from-early-access-testing-to-production-on-codingcatdev-56od
- **agent-router-bench (yds5004; GitHub, Dec 17)**: routing to 1 of 10 agents, n = 300: Gemini Decision 2 90.3% vs 64.0%; injection 70.7% vs 79.3% (AUROC 98.7% but 43% caught at 0.5); routes below 0.7 to a human leave 85% automated at 94.9%.
  - Community demo. https://github.com/yds5004/agent-router-bench
- **Payment routing lab, negative (Serkan Dogantekin; GitHub, created Oct 13, pushed Dec 17)**: simulated PSP routing; every rule router beat Jev on authorization rate in all 6 scenarios; with 20× more data Jev roughly ties; costs 200 ms+ per decision.
  - Simulation. Negative result. Payments. https://github.com/sdogantekin/jev-orchestrator
- **Smaller community items (Dec 16-17)**: nicia-ai knowledge-base write admission (85 writes, most decision models 99-100%) https://github.com/nicia-ai/admission-decision-eval ; DuvInc CSV column mapper (deterministic pass then typed decisions, Jev 1.16 run) https://github.com/DuvInc/jev-table-import-mapper ; Clef 2 scores harmless JavaScript 93.76% XSS https://github.com/minahsutw/csharp-clef-false-positive-lab ; pre-registered negatives on a Gemini Decision 2 review gate (synthetic) https://dev.to/rintaromatsumoto/all-four-hypotheses-failed-honest-lessons-from-vectorless-visual-search-filing-and-pre-rag-2kf8 ; alert-bench for Perplexity Guardian 1 Decider https://github.com/triagle/alert-bench
  - Community demos and negative anecdotes.
- **Product news (Dec 15-16)**: Jev 1.16 "LTSafe" (24-month support, 50% off, HIPAA; EliseAI, Superpower, Front, Hone Health, MotherDuck named) https://typesafe.ai/blog/jev-1-16 ; OpenRouter Decisions API v1 (judgments plus extractions; Liquid D1.2 invoice example $0.0000133) https://openrouter.ai/blog/announcements/decisions-api-v1/ ; Perplexity Guardian 1 Decider for security (page 403, not opened) https://www.perplexity.ai/hub/blog/perplexity-guardian-1-decider-for-cybersecurity
  - Vendor claims.

### Added 2026-12-18

## Added Dec 18, 2026 (research r1218)

- **CyberAgent Pigg Party voice-chat moderation: Microsoft-Decision-1 replaces gpt-5-mini as the first screen (CyberAgent Developers Blog, Lee Yunsu et al., Advent Calendar day 2, Dec 2, 2026)**: three AI stages then human moderators; stage 1 now asks two typed questions, later LLM stages still write the reasons. Per item cost about 1.8% of before, input tokens about 11%, median about 8.3 s → 0.3 s. Pre-check on 991 utterances labelled by the moderation team: recall about equal to gpt-5-mini, 8% fewer sent to stage 2. In production (Azure bills): stage 1 −98.8%, stages 2 and 3 about 3.1× and 3.7×, total AI-judgment cost −85%; kept.
  - No absolute volumes or exact recall; preview model. Published case (production). Trust and safety / online community. https://developers.cyberagent.co.jp/blog/archives/67482/
- **TLDR runs four decision models in production; three subsystems moved to Jev 1.16 (Nate Meyvis, TLDR blog, Dec 15 and Dec 17)**: Jev chosen where it ties Gemini Decision 2 on evals at 21% of the price; in one subsystem the savings pay for a lower threshold that sends more items to an expensive downstream LLM step; Jev + Decision 2 combination in testing. Over four eval suites Decision 2 best on two, Perplexity Decider v1.3 and Liquid d1.3 ultra one each.
  - No outcome numbers. Published case (production). Media. https://tldr.tech/blog/jev-1-16 ; https://tldr.tech/blog/gemini-decision-2
- **Agent tool-call approval: decision model triages, LLM audit agent reads the code, human asked last (Watanabe, Matsuo Institute; Zenn, Dec 18)**: 19 OpenRouter decision models on 227 commands (150 from his own review logs): Clef Omni median 312 ms but 11 of 30 harmless commands flagged; Jev 1.14 320 ms and 3 of 30; on 676 commands Jev 1.14 lowest p95 (403 ms), adopted.
  - One person's harness; labels only for 77 written commands. Community demo (in use). Agent safety. https://zenn.dev/mkj/articles/15f1f8b6bdb1e0
- **Overthink Brake: Nemotron 3.5 Decision decides when a reasoning LLM can stop (dhmnpunit; GitHub, Dec 17)**: pre-registered 90% threshold, 200 MMLU-Pro questions with MiMo V2.6 Flash: correct 186 → 188, thinking tokens −36.8%, estimated cost −20.9% (−6.3% without 11 over-long runs); an explicit-answer regex scored 187 with 33.8% saved and no API cost.
  - Replays, not live cancellation. Independent result. https://github.com/dhmnpunit/overthink-brake-public
- **"Do You Still Need a Decision Model?" v2 (Alessio Pomaro; preprint and code, December)**: six decision APIs vs Qwen3.5 classifiers on Banking77, MASSIVE-it, CLINC150, real CFPB complaints and a synthetic task. At 20 labels per class the best API wins on all six (significant on five); at 50 no significant gap; with full data it depends (CFPB 0.495 trained 9B vs 0.453 best API). A 9B student of Mammoth-1 came within 1.2 points at about $4.2 vs $38.8-115.4 per million messages.
  - Not peer reviewed. Independent result. https://github.com/alepom/decision-models-study
- **Clef vs regex on one developer's own 38 closed issues and PRs (ishizakahiroshi; Qiita, Dec 18)**: an LLM's code-reading estimate of 125 decision calls a day was under 5 in reality; on 38 labelled items regex caught 1 of 4 with 1 false alarm, Clef ≥ 0.8 caught 3 of 4 with 0 (threshold chosen after the fact), Clef ≥ 0.5 caught 4 with 5 false. Not adopted yet.
  - Tiny, one repository. Community demo, real data. https://qiita.com/ishizakahiroshi/items/27fe3be4470a443ee8ba
- **Mail server sorting with Jev (lesderid maddy-jev-filter; pushed Dec 18)**: about 2,000 spam and 3,600 real messages: spam 96.2% to Junk, real mail 0 junked, 8 to Suspicious; about $0.10 per 1,500 messages.
  - Personal mailbox. Community demo. Email operations. https://github.com/lesderid/maddy-jev-filter
- **Support agent on real Twitter support data: Jev decides, Gemini drafts and cannot overrule (its-bismay relay-support; Dec 18)**: 50 human-verified held-out AmazonHelp cases: escalations 33/33 caught, precision 86.8%, intent 94%, urgency 76%, routing 90%.
  - Small test. Community demo (public real data). Customer service. https://github.com/its-bismay/relay-support
- **UiPath fault triage: Jev and Gemini Decision 1 route failed robot jobs, Claude writes the fix, a person approves the merge (marcelocruzrpa; Dec 18)**: Maestro flow with dedup by Jev (≥ 0.9 same fault), screenshot reading for UI robots, Sonnet or Opus fix via GitHub Action; tested with real faults in December, not yet live.
  - No numbers. Unverified. RPA / IT operations. https://github.com/marcelocruzrpa/uipath-fault-triage
- **DECIDE benchmark from 570 production voice-AI calls (Tazo Labs, Bolna; arXiv 2612.28106, Dec 17)**: 4,867 questions; Tazo Large first (74.34%, 474 ms, $3.12), Gemini Decision 1 second (71.56%, 892 ms, $1.21), Gemini 2.5 Flash most accurate (77.83%) at 5.4 s and $11.28; STT + Jev 46.35%.
  - Built and topped by the vendor. Vendor claim. Contact centres. https://arxiv.org/abs/2612.28106
- **Friday arXiv methods (Dec 17)**: DeciTrain, decision-model-assisted scheduling of decentralized LLM training, job completion −15.5% vs SpiderFlow and −13.0% vs Sia https://arxiv.org/abs/2612.28692 ; J2List, Jev listwise long-document reranking (ECIR 2027), 97.4% fewer requests than block scoring https://arxiv.org/abs/2612.29110 ; Gemjev-EG2, 17 on-device audio decisions in one pass https://arxiv.org/abs/2612.27526 ; ROADM sensing-aware control demo (OFC 2027) https://arxiv.org/abs/2612.28079
  - Independent results and method papers.
- **Community tests (Dec 17-18)**: Gemini Decision 2 replaces LLM routing in an agent, 96.9% vs 97.4%, p50 267 ms vs 2.57 s (64 constructed requests) https://dev.to/hjangid/i-replaced-llm-calls-inside-an-ai-agent-with-gemini-decision-2-heres-what-happened-4ol7 ; Gemini Decision 2 vs 1, escalations below 0.85 from 54.4% to 33.9% (fictional data) https://dev.to/gde/benchmarking-gemini-decision-2-vs-decision-1-1eni ; family calendar switched to Decision 2, 15 of 172 real events changed https://zenn.dev/hiroyamayu/articles/gemini-decision-2-calendar ; 500 synthetic Spanish tickets, Decision 2 83.0% / Jev 1.16 81.8% / Flash-Lite 74.4% all-three-correct https://github.com/miguelcotrinaia/decision-models-jev-gemini ; Nemotron on DGX Spark, 1,000 tickets 98.3% vs Claude Haiku 5.5 92.2% https://github.com/michalwolinski/nemotron-decision-model-dgx-spark ; Discord moderation 77.3% vs keyword 50.7% https://github.com/mybotts/mod-triage-nemotron ; Jev 1.16 vs 1.14 on Japanese benchmarks, JNLI down, livedoor up https://qiita.com/hisashi-ito/items/1f48b643cfefb020f2a3
  - Community demos, mostly synthetic.
- **Older note.com posts, not previously known (Oct-Dec)**: Nicheworks inquiry sorter, Jev 28/30 but Claude Haiku 5.5 and Gemini Flash Lite more accurate, Jev 2× faster (synthetic) https://note.com/nicheworks_llc/n/nce81fa307fae ; refund-mail routing, Haiku 91 vs Jev+Python 78 vs human 73 of 100, ¥8.1 vs ¥1.5 per 100 (synthetic) https://note.com/takumayoshida_uj/n/n1fe2c0a4aad0 ; road-crack first-pass sorting on RDD2022, Jev+Clairic 99 vs Opus 95 of 107 cells (public sector) https://note.com/takumayoshida_uj/n/n8c0321ba0e8c ; freelancer bookkeeping, 59 real rows, 0 missed expenses, 3 planted caught https://note.com/yuru_jidouka/n/nfab58fdc9ede
  - Community demos.
- **Vendor tutorials and benchmarks (Dec 17)**: NVIDIA fine-tunes Nemotron 3.5 Decision on LLM-labelled financial headlines, 54.9% → 91.8% https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/ ; Landbase Landmark extraction model, exact-span F1 88.1% vs 80.1% GPT-6.3 Astra (own benchmark) https://landmark.landbase.com/ ; AI Benchy ranks 31 decision models, Gemini Decision 2 and Solar Decide 88.9% https://aibenchy.com/articles/best-decision-models-december-2026/
  - Vendor claims / small independent benchmark.
- **Product news (Dec 15-17)**: Salesforce Koa Decisions (Preview) #1 on AA Decision Index v2.1 (81) https://artificialanalysis.ai/articles/salesforce-koa-decisions-preview ; Aurora Mobile Modellix Decisions, six decision models behind one API https://aithority.com/news/aurora-mobiles-modellix-ai-brings-decision-models-to-ai-workflows/
  - Vendor claims.

### Added 2026-12-19

## Added Dec 19, 2026 (research r1219)

- **Ramp AI reporting: Jev 1.14 decisions build the query, code assembles it, LLM is the fallback (Kiran Thawardas, Ramp Builders blog, Dec 17, 2026)**: AskRamp / Ramp MCP questions are split into bounded decisions (dataset of 34, fields, measure, period, format, sort, limit) plus a final yes/no "does the query match the request?" check; near-ties go back to the user. Median query build ~18 s (LLM) → ~3 s. Benchmark, 52 requests × 20 trials with answer key: Jev fastest and cheapest on all four tasks (0.09–0.13 s vs 0.59–1.16 s; e.g. $0.32 vs $1.08–1.99 per 1,000 dataset selections); decision models 83.1% vs LLMs 92.8% on Report Configuration (−9.7 points), within 4 points elsewhere. Earlier 157-request test (89 de-identified user queries): Jev 1.13 97.4% at 161 ms.
  - No production volume, live accuracy or fallback rate. Published case (production). Finance operations / spend reporting. https://builders.ramp.com/post/decision-models-for-reporting
- **Databricks Decisions API (ai_decide) GA, with in-house production uses (Databricks blog, Dec 17, 2026)**: 70 ms median; own 1,200-question benchmark, "28× faster, 10× cheaper" than Gemini 3.8 Flash, Haiku 5.5, GPT-6 Luna. In-house: Unity Gateway router sends routine coding prompts to lighter LLMs (selection 7× faster, task cost up to −50%); Customer Lake offer matching 10× faster than Opus 4.6 / Sonnet 5.5; Document AI routes pages to light parsers or vision models (latency −2×).
  - No accuracy figures for in-house uses; no named customers. Vendor claim. https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms
- **Andre Sara, visual QA of 989 AI-upscaled houses (dev.to, Dec 18, 2026)**: Gemini Decision 2.0 $0.39, 5 min, caught all 19 verified defects (29 FAIL, 77 inconclusive); Gemini 3.1 Pro ~$16, 119 FAIL with many false alarms; Neon High $16.89; Decision 1.0 missed 17 of 19. Disputed 143 settled by a blind 6 Sonnet 5.5 + 6 Gemini 4 Neon swarm.
  - Answer key is LLM consensus, one person's project. Community demo (with negative result for Decision 1.0). https://dev.to/andresara/how-an-accidental-model-hallucination-led-to-a-41x-cheaper-visual-qa-pipeline-1ncg
- **Lukas Grigis, model update shifts a tuned threshold (GitHub, measured Dec 17, 2026)**: 200 closed Spring Boot issues (50 bugs), Spring AI `DecisionModel`, 3 runs each. At 0.9: Jev 1.14 labels 15 (12 right), Jev 1.16 labels 40 (26 right), wrong labels 3 → 14; AUC 0.82 → 0.86; d1-omni:600m 0 of 3 right. Fix: thresholds tied to model version.
  - Independent result. Issue triage. https://github.com/lukas-grigis/spring-ai-decision-thresholds
- **ryosuke_ohori (ulusage Inc.), Jev picks Claude Code model and skill (Qiita, Dec 19, 2026)**: 20 live Japanese requests; with a gate question only 1/10 model picks auto-applied (3/10 matched expectations), skills 10/10 incl. correct "none"; 164–173 ms median; on 120 earlier synthetic inquiries "top probability ≥0.7" passes 90 vs "confidence ≥0.7" 80.
  - Tiny self-made test set. Community demo. https://qiita.com/ryosuke_ohori/items/e014a36a627553748e95
- **Metarank (Show HN, Dec 18, 2026)**: LLMs score product features from expert reviews; two Jev calls per search choose category and weights. No numbers; negatives fail. Community demo. Retail. https://metarank.co/
- **dbrowser (Ravikisha, GitHub, Dec 19, 2026)**: decision model picks each browser click, LLM fallback; 5-step task $0.0004. No success rate. Community demo. https://github.com/Ravikisha/dbrowser
- **petittomato, OpenCode Go quota (Zenn, Dec 19, 2026)**: Jev's lower price offset by smaller quota; DeepSeek V4.1 Flash as judge equal or better accuracy at 7–10× latency. Community demo. https://zenn.dev/petittomato/articles/ai-model-cost-performance-9
- **isanakamishiro2, Databricks ai_decide v2.0 on 8 Japanese reviews (Qiita, Dec 19, 2026)**: choice + yes/no + score in one call; works with Japanese instructions. Community demo, thin. https://qiita.com/isanakamishiro2/items/18286a9aaa71b035ca7a
- **openCoreEMR hermes-snap-judge (GitHub, Dec 18, 2026)**: SubQ Snap or Jev answers Hermes Agent's APPROVE/DENY/ESCALATE on shell commands; approve below 0.7 becomes ESCALATE; errors fail toward the person. No numbers. Community demo. https://github.com/openCoreEMR/hermes-snap-judge

### Added 2026-12-20

## Added Dec 20, 2026 (research r1220)

- **Jev v. The Court: Jev 1.16 predicts 905 real US and Indian Supreme Court cases with the rulings hidden (awesamarth, GitHub + jaaj.awesamarth.dev, Dec 20, 2026)**: Jev reads the facts, then the oral-argument transcript chunk by chunk, and answers who wins plus each justice's vote. 11,339 calls for $2.23 in total. US (664 cases): 83.7% vs 66.9% for always picking the petitioner, AUC 0.90. Recent terms 2024–26 (n=119): 79.0% vs 67.2%. India (221): 67.4% vs 67.0% for always picking the appellant, so no better. Memory probe with the case name only, recent US cases: Jev 45%, Claude Opus 5.5 93%, GPT-6.2 97%, so the LLMs remember the outcomes. 20 live OT2026 predictions are hash-sealed.
  - Independent result (plus a negative result for India). Single author, one day old. Legal. https://github.com/awesamarth/jaaj
- **copilot-sdk-lab: a decision model gates which tools a local 8B LLM sales agent may use (claude4688, GitHub, Dec 20, 2026)**: Fictional coffee-machine shop on the GitHub Copilot SDK. The decision model judges intent, rule-rewrite attempts and mood, and that sets which tools the LLM may call. A pre-send check looks for invented products or prices. Self-play, 42 conversations: 6/6 discount scams refused, 6/6 no product pushed on an off-catalogue request, 5/6 sales to a budget student, 0 invented prices. Checking amounts with the decision model was "about the same as guessing", so that moved to code.
  - Community demo (core code not public, decision model unnamed). Retail sales. https://github.com/claude4688/copilot-sdk-lab
- **Programming the Loop experiment VIS: Jev vs vision LLMs vs a pixel diff on 54 storefront screenshots (meabs, Nov 3, 2026; HN Dec 19)**: Pre-registered. Checklist questions answered by Jev 1.14 gave 0/24 false alarms vs 16/24 for a 0.5% pixel diff (Holm p=0.0003). Jev caught 19/22 defects vs 22/22 for gemini-4-argon, missing a wrong cart total and blank pictures. 0.4 s vs 4.8 s and ~$0.00017 vs $0.0036 per screenshot. Asking "is anything wrong?" flagged 22/24 harmless changes.
  - Independent result (small n, author-designed defects). Software QA. https://programmingtheloop.com/experiments/visual-checks/
- **Christian Anderson: Tev1 vs Jev on a 6 GB GPU (dev.to, Dec 20, 2026)**: 80 questions (72 JevBench plus 8 own routing and claim checks). Jev 1.13 79/80 at 0.27 s; Tev1 4B 76/80 at 0.25 s, with all JevBench misses on "did the answer do what was asked"; Tev1 0.8B 54/80 at 0.03 s. Lifetime Jev spend: 2,183 calls for $0.26.
  - Community demo. https://dev.to/iam-tech/tev1-vs-jev-on-a-6-gb-gpu-is-the-free-local-decision-model-good-enough-4339
- **OAra-Instinct 1.7B / 0.6B decision sidecar for local agents (OAra Labs, Hugging Face, Show HN Dec 19, 2026)**: One encoder pass handles tool surfacing, skill surfacing, an allow/block/escalate guard and 9B/27B routing. With a local 9B agent on 36 tasks: 26 → 30 solved, prompt tokens −16%, median turn latency 3.2 → 2.0 s. Guard: 0/898 false positives but 71.3% hijack recall (InjecAgent).
  - Vendor claim. https://huggingface.co/OAraLabs/OAra-Instinct-1.7B
- **Darren Lester (GDE): Gemini Decision 1 → 2 in a three-tier code-review rubric and a PR skill router (dev.to, Dec 19, 2026)**: The decision model passes or fails diff assertions, and uncertain ones go to an LLM critic. Decision 2 halved false escalations on one real commit (2 of 8 assertions), took 705 ms (~15% faster), and was less confident on checks it can't verify. In the PR router it dropped an irrelevant skill (0.837 → 0.362), 670 → 245 ms.
  - Community demo. https://dev.to/gde/gemini-decision-2-in-practice-upgrading-real-benchmarks-gotchas-41mb
- **isanakamishiro2: Databricks ai_decide on product damage photos (Qiita, Dec 20, 2026)**: 9 labelled illustrations as a first screen for returns. 7/9 right: chips, cracks and a crushed box caught, all 4 undamaged photos right, a scuff and a stain missed. ~0.5 s per image.
  - Community demo. Retail returns. https://qiita.com/isanakamishiro2/items/a49d4e8452264d3093b1
- **chataclaw: jev-pii-checker CLI (dev.to + Zenn, Dec 20, 2026)**: Regex finds candidates and Jev judges context and sensitivity. On 40 held-out documents: 100% precision and recall on entity types and 38/40 sensitivity calls, measured after fixes; the first blind run had 85% F1 on names and 87.5% on sensitivity.
  - Community demo. Privacy / compliance. https://dev.to/chataclaw/judge-how-sensitive-personal-information-is-from-its-context-jev-pii-checker-a-cli-that-asks-jev-5ggi
- **takurot: ProofLens, Decisions API plus Lean 4 to find where code contradicts a written deploy rule (Qiita, Dec 20, 2026; 2nd place, Build with OpenAI Tokyo)**: The Decisions API classifies 8 cases as allow, deny or not covered from the requirement text, and Lean 4 checks the implementation. 2 mismatches before the fix, 8/8 after.
  - Community demo (hackathon). https://qiita.com/takurot/items/41dcb2852541463b448e

### Added 2026-12-21

- **NTT East: rules → Strands Decider → Claude Haiku 4.5 for routing call-center conversations to a human desk (Shichijo Yuhi, NTT East, AI Builders Day 2026 talk, Dec 19, 2026)**: 42 conversations, four setups. LLM only: 97.6%, 996 ms, $0.0323. Rules → LLM: 97.6%, 691 ms. Rules → Strands Decider v2 E2B → LLM: 95.2%, 257 ms, LLM called on 8/42, $0.44–0.88 because of the GPU. Rules only: 66.7%, 41 ms. Hosting test on an NVIDIA L4: Lambda Managed Instances returned 77/100 HTTP 429s, SageMaker 0. The speaker's conclusion: at low volume a cheap LLM can be cheaper than a self-hosted decision model.
  - Published case (company test), n=42. Customer service / telecom. https://speakerdeck.com/shichijoyuhi/20261219-ai-builders-day-2026-decision-upload (summary: https://qiita.com/revsystem/items/affcca6225d495ecfc89)
- **ops-judge: rules → decision model (Kev-4B/Jev) → LLM → human for CI failure triage, scored on GitHub's own rerun history (KJLavender, GitHub, created Nov 1, updated Dec 21, 2026)**: 287 real failed jobs from 14 OSS repos. Always rerun 80.5%; LLM raw 63.1%, calibrated 82.9% (81.9% on unseen repos); Kev-4B calibrated 80.3%. Default policy: 71 automatic reruns (90% worked), 199 sent to a person; with `--rerun-above 0.7`: 249 reruns (86% worked), 21 sent to a person. Estimated saving about 3–9% of engineer time. Alerts lab: 8 pages, 0 false, 0 missed out of 14 alerts.
  - Independent result, close to negative. DevOps. https://github.com/KJLavender/ops-judge
- **El Agente Gráfico v3: Jev matches 99.6% of an LLM router's decisions in a chemistry-agent runtime (Aspuru-Guzik group, arXiv 2602.17902v3, Dec 18, 2026)**: Typed-graph runtime with an LLM-routed graph: 71–81% lower LLM API cost and 29–53% shorter runs than multi-agent. On recorded routing inputs, Jev matched 99.6% of the LLM router's decisions, with lower median latency and fees.
  - Independent result (academic; abstract only, agreement rather than correctness). Science / labs. https://arxiv.org/abs/2602.17902
- **Linjoy: vector gate + Gemini Decision 2 for multilingual concept deduplication (fadonmez, GitHub, Dec 20, 2026)**: 2,300 LLM-written pairs across 23 languages. False merges: vector 865, Gemini 3.1 Flash Lite 58, decision-only and hybrid 0. Tuned hybrid: 97.55% F1 with 0 false merges, $0.235 for the whole run.
  - Published case (company test), synthetic data. EdTech. https://github.com/fadonmez/multilingual-concept-dedup-benchmark
- **EstateBench: EstateDrawer's 439M local model vs 13 LLMs and decision APIs on 226 estate documents (EstateDrawer, Dec 19, 2026)**: 0 false positives for every model. Jev 1.16: F1 98.45%, 199 ms, $0.16 per 10k files. Gemini Decision 2: 99.49%, $0.51. Gemini Decision 1: 96.30%. Both decision APIs reach 100% after one threshold change. GPT-6.2 Sol 100% at $10.24 per 10k; Claude Fable 5.2 98.96% at $73.63. Vendor model: 100%, 49 ms, $0.
  - Vendor claim (own product, files built for the test). Legal / estate. https://estatedrawer.com/blog/estatebench/
- **jev-handoff: Jev decides when a store chatbot should hand a chat to a manager (notix3333, GitHub, Dec 20, 2026)**: 1,000 synthetic dialogues, 40 test. At the 50% threshold: 87.5% accuracy, 95% recall, 4 false handoffs (all after a change of intent).
  - Community demo. Retail customer service. https://github.com/notix3333/jev-handoff
- **JevSched: a pretrained System One model as a job-shop scheduler (Zhang et al., arXiv 2612.30503, Dec 18, 2026)**: The Sys-1 model scores candidate operations and machines inside a search over schedules. Claims the lowest average gap to state-of-the-art solutions among heuristic, learned and LLM-based methods, tested with 8 Sys-1 models.
  - Independent result (academic benchmarks; abstract only). Manufacturing. https://arxiv.org/abs/2612.30503
- **tanaikech: Gemini Decisions API vs generative Gemini at Othello and chess (GitHub Dec 19–20, dev.to Dec 21, 2026)**: 60-game round-robin, 3,819 moves, $24.02. Gemini Decision 2 beat Decision 1 8–0 and lost 0–8 to Gemini 3.8 Flash (normal run).
  - Community demo. https://github.com/tanaikech/gemini-decisions-board-arena
- **Zero-LLM cross-lingual MCP dispatch over Indian statutes (VaidhyaMegha, arXiv 2612.29724, Dec 17, 2026)**: Embedding/graph "decision model" modes route queries in 22 Indian languages to tools in 1.5 ms, with 96.43–100% dispatch. Live-DB accuracy 67.76% vs 21.50% for a 7.6B Cypher model.
  - Vendor claim (authors' company; own classifier heads, not a typed-decision product). Legal / public sector. https://arxiv.org/abs/2612.29724
- **GENDA: a customer-site support chatbot moved from RAG + LLM to Jev choosing pre-written answers (2lu3, GENDA tech blog on Zenn, Dec 21, 2026)**: Yes/no checks for feedback, thanks or wants-a-human, then a Choice among canned answers; answers only above measured thresholds, otherwise hands over to a person. Switched for predictability and to avoid prompt re-tuning. No numbers; in development.
  - Published case (company, in development), thin. Entertainment / customer service. https://zenn.dev/genda_jp/articles/2fc7aecf75c607
- **Thinking, Fast and Faster: early exit for Kev decision models (NYU, GitHub, Dec 21, 2026)**: 1.18× / 1.59× / 1.69× faster on Kev 0.8B / 4B / 9B, with the same answer on at least 99.2% of unseen-task examples.
  - Independent result (method). https://github.com/msradam/tff-paper

### Added 2026-12-22

- **S1Skills: Jev picks an LLM agent's skills from a 10,000-skill library, and the agent only executes (UT Austin, arXiv 2612.33864, Dec 21, 2026)**: SkillsBench, 87 tasks. Jev picks a correct skill first for 74.7% of tasks in 0.43 s, 31× faster than an LLM judge of equal accuracy (13 s). SkillRouter: 71.3% in 0.59 s. BM25: 59.8%. About $0.002 per choice and about $11 to install 10,000 skills. End to end, the agent earns 18% and 23% more reward on two agent models than with its own search, and 13% more when S1Skills also sets how many skills to hand over.
  - Independent result (academic benchmark). Agents / software. https://arxiv.org/abs/2612.33864
- **240 São Paulo court rulings: Jev, local decision models and generative LLMs structuring judgments (lab-dados, GitHub, Dec 22, 2026)**: Gold of 4,800 cells across 4 areas of law (CORRECTED Dec 23: built by consensus of two LLMs with a third LLM settling 134 disagreements, no direct human annotation; the 98% on 85% counts cells, not rulings, and only 15 of 240 rulings have all 20 answers confident; a simulated Jev-first cascade saves about 3%, r1223d). Accuracy over 20 variables: Gemini 4 Hydrogen 97.7% (64.8 docs/min), GPT-6 Luna 96.1% (81.8/min), Jev 93.6% (3,006/min; 98.2% on the 85% of cases with confidence ≥ 0.80), Clef 27B Q4 local 92.8% (99.2% on 78.8% of cases), Kev 27B 92.5%, Qwen3.5 27B 91.3%.
  - Independent result (real public documents). Legal / public sector. https://github.com/lab-dados/benchmark-decisao-local
- **49Agents browser-use permission layer: rules → Jev → human gate on every action a Claude browser agent proposes (49Agents, dev.to, Dec 21, 2026)**: 1,060 recorded steps from 24 real-site sessions. Rules allowed 79% and forced 37 correct asks. Jev scored 184 steps and stopped all 35 risky ones plus 7 of 149 harmless ones. 79 asks in total instead of 1,060, 72 of them correct. 82 hard cases: 98% recall, 0 of 31 look-alikes flagged. Live trap sites: 0 unapproved submits in 14 runs, 0 extra asks. About $5.24 per million agent steps, under 2% of the agent's run cost. Labels were made by Claude and not yet reviewed by a person.
  - Published case (company test of its own product). Agents / e-commerce / security. https://dev.to/49agents/we-ran-1060-browser-agent-steps-through-a-permission-layer-79-asked-a-human-4ckl
- **HR email agent: LLM vs Jev vs four LLM + Jev hybrids, pre-registered with a held-out test (vvweeks, capstone, GitHub, Dec 21, 2026)**: 100 held-out fictional emails × 3 runs, plus 20 attacks. Correct action: Claude Opus 85%, Jev 83%, keywords 73%, best hybrid 77%. Cost per routine email including staff: Opus $3.07, Jev $4.32 (16 extra escalations per 100), best hybrid $3.74, people only $6.95. Jev 0.2 s and $0.0002 per email, and stopped 20/20 attacks. The hybrid hypothesis was not supported. Every setup except keywords sent all 25 sensitive emails to a person.
  - Negative result (fictional data). HR. https://github.com/vvweeks/hr-email-agent
- **Google A2UI: a decision model makes a screen's layout choices and the LLM writes the content (Google Developers Blog, Dec 21, 2026)**: `a2ui-agent-experimental`. On 16 structured screens, DecisionFormat passed 93.8%, the same as LLM-written A2UI Express, with 12× fewer input tokens. A batch of about 5 questions took a median 113 ms on Jev and 317 ms on Gemini Decision 2 (30 batches). The LLM takes over below a 0.7 threshold.
  - Vendor claim. UI / agents. https://developers.googleblog.com/using-decision-models-with-a2ui/
- **LiveKit: decision-model guardrails on every turn of a voice agent, plus an Evals product built on decision models (LiveKit blog, Dec 21, 2026)**: `DecisionGuardrail` and `evaluate()` check override attempts, requests for a human and refund promises before the LLM's reply is spoken. Models: Microsoft-Decision-1, GPT-6 Luna Decisions, Google (Jev coming soon). The only number: Evals "up to 23x cheaper than competitors". No named customer.
  - Vendor claim. Voice agents / customer service. https://blog.livekit.io/decision-models-livekit-inference
- **Food Price Outlook: Jev vs a statistical model vs the seasonal rate on 5,508 settled price questions for 6 Indonesian staples, 2021–2026 (ramdhanhdy, GitHub, Dec 22, 2026)**: Brier score: seasonal 0.062837, logistic regression 0.060711 (3.4% better, not significant), Jev 1.16 0.060288 (4.1% better, significant; 1,836 paid requests; the author flags possible training contamination). Jev vs logistic regression: inconclusive.
  - Independent result (real public data). Retail / food procurement. https://github.com/ramdhanhdy/food-price-forecast
- **Is a decision model a less biased judge than its backbone? Clef/Clef-flash vs Qwen backbones (arXiv 2612.33819, Dec 21, 2026)**: 3,646 answer pairs. Verdict flips on swap: 21.4% vs 29.9% (9B), 12.9% vs 23.5% (27B). Misled by names or popularity: 8.1% vs 31.8%. But a chain-of-thought backbone is more accurate: 86.4% vs 72.9%, and 90.1% vs 77.5%.
  - Independent result. LLM-as-judge / evaluation. https://arxiv.org/abs/2612.33819
- **Position bias in seven decision-model judges (Takahashi, Wild; arXiv 2612.34397, Dec 21, 2026)**: RewardBench 2 in four orders. About 1 in 5 items gets a different pick, while mean accuracy barely moves. Jev passes the standard primacy/recency test despite a slot preference. A prompt instruction does not help. Averaging two orderings does.
  - Independent result (close to negative). Evaluation. https://arxiv.org/abs/2612.34397
- **Stateless AI traders: 4 LLM agents and Jev in a continuous double auction (Caton, Schuler, Vallier; arXiv 2612.32070, listed Dec 2026)**: 2,983 runs. Efficiency ranges from 8% to 92% without the no-loss rule. With it, all 5 agents come within about 6 points of zero-intelligence traders, and 3 remain materially less efficient.
  - Independent result (simulation). Economics / markets. https://arxiv.org/abs/2612.32070
- **jev-hr-router: Jev sorts an HR inbox, and code sends anything sensitive or unclear to a person (Nick Dowler, GitHub + blog, Dec 21, 2026)**: 150 Claude-written tickets with thresholds fixed before scoring. 0 routine tickets misrouted in either round. Round 2: 13/15 subtly sensitive tickets reached a person (2 missed). Round 1 held 12/50 routine tickets because of a badly worded question. 270 requests cost under 1 cent.
  - Community demo (synthetic). HR. https://github.com/ndowler/jev-hr-router (write-up: https://nickdowler.com/writing/jev-for-hr/)
- **systemone-pathfinder v0.10.0: a local 2B decision model plus a cloud LLM that may only clear holds, pre-registered blind test (fumofumo3, Zenn, Dec 22, 2026)**: 1,128 synthetic memos from logistics, maintenance, retail and training. False archives 0/432. Holds cut from 20.6% to 7.9% for $0.0164, against $0.5055 and 41.7% holds for all-cloud. All pre-registered hypotheses formally unsupported because 1 of 10 noise probes slipped through.
  - Community demo / negative result (synthetic). Knowledge management. https://zenn.dev/fumofumo3/articles/005acbe968c1e2
- **LangChain sample: Claude Sonnet 5.5 vs Jev 1.14 routing a security inbox in LangGraph/LangSmith (langchain-samples, GitHub, Dec 21, 2026)**: 28 synthetic emails, both 100%. p50 1.9 s vs 0.3 s. $2.28 vs $0.02 per 1,000 emails. Lesson: add an explicit "unclear" option, because Jev put vague emails in "other" with high confidence.
  - Vendor demo (tiny synthetic set). Security operations. https://github.com/langchain-samples/langgraph-email-routing
- **SABERA smart glasses: Jev picks the pre-registered spec answer during a sales conversation, and Claude writes only the post-meeting summary (naizo01, Zenn, Dec 21, 2026)**: Hackathon build. About 0.2 s per answer vs about 1.3 s when an LLM wrote it. Questions that are not registered get no answer. No accuracy numbers.
  - Community demo. Retail sales. https://zenn.dev/naizo01/articles/89931d4c1f9a79
- **Gradiated (PostHog) linden-1: "train your own decision model" (Dec 21, 2026)**: Claims a one-day full fine-tune of KnowLine-31B outperforms Jev. Claims decision models are 21% of OpenRouter requests (unsourced).
  - Vendor claim. https://www.gradiated.com/library/train-your-own-decision-model/
- **JevRerank (arXiv 2612.33328, Dec 20) and rejection-threshold reuse v3 (arXiv 2610.03387v3, Dec 21)**: Jev 1.13 beats BM25 and BGE reranking baselines at lower API cost than proprietary LLMs (abstract only). Reusing a rejection threshold across tasks raises false rejection by 7.5 points (Laya) and 16.8 points (Jev).
  - Independent results (method). Search / retrieval. https://arxiv.org/abs/2612.33328, https://arxiv.org/abs/2610.03387
- **Update, El Agente Gráfico v3 (arXiv 2602.17902v3)**: Full numbers. 5,493 routing decisions from 180 traces. Jev agreed with the LLM router on 99.62%. Router fees −62.9% ($1.5086 → $0.5603). Median time 0.099 s vs 1.254 s. 17 of the 21 disagreements skipped a fresh frequency check after a geometry repair.
  - Independent result (academic). Science / labs. https://arxiv.org/abs/2602.17902

### Added 2026-12-23

- **noc-bot: laya plus a local LLM watching live syslog at the Internet Week 2026 NOC (konoe_akitoshi, Zenn, Dec 23, 2026)**: laya triages new log types, the LLM decides when laya is unsure, and the LLM's answers train laya. The first version sent 74 Slack alerts in about 6 h, and members reacted to 3 of 69. A tiered redesign cut that to 20 in about 27 h (not comparable). Laya never decided alone. Labels: 15 human, about 900 LLM. Asked again about 92 log types, the LLM flipped 30. It wrongly said a BGP flap (about 20/h) had subsided, and it found an unalerted DHCP outage.
  - Published case (real operations, 3-day event) / negative result. Network operations. https://zenn.dev/konoe_akitoshi/articles/dee49536719fc4 (repo: https://github.com/IWNOC/noc-bot)
- **Decision models for short-answer grading on Better-ed production data (Predictive Systems Inc, arXiv 2612.36396, Dec 22, 2026)**: 248 real oral-assessment answers with human ratings. MAE: Jev 0.22 at 0.04 s, Claude Opus 5.5 0.22 at 1.01 s, Gemini 3.5 Flash-Lite 0.22 at 0.55 s, GPT-4.1 0.31 at 2.36 s. Similar results on ASAG2024 (for example SciEntsBank, 2,193 answers: Jev 0.20 at 0.03 s). Laya about 0.45. Atomic, explicit rubric criteria raised Jev–human agreement from κ 0.45 to 0.54.
  - Published case (company test on own production data). Education. https://arxiv.org/abs/2612.36396
- **Correction: lab-dados 240 São Paulo court rulings (Julio Trecenti, LabDados FGV Direito SP, full report Dec 22, 2026)**: the gold standard is **not human-adjudicated**. It comes from Claude Opus 5.5 + Gemini 4 Neon consensus (97.2%), GPT-6 Luna blind adjudication of 134 disagreements, and a blind audit of 140 cells (96.4%), with "no direct human annotation by jurists". Local models D3-Flash 9B (93.4%), Clef 27B Q4 (92.8%) and Kev 27B Q4 (92.5%) are statistically tied with Jev (93.6%), but ran on 24–120 of the 240 rulings. Laya collapsed in Portuguese (30%). Going from a T4 to an L4 sped decision models up 2.0–2.1×.
  - Independent result (real public documents, LLM-built answer key). Legal / public sector. https://lab-dados.github.io/benchmark-decisao-local/
- **Croatian retail product categorisation: Jev, OpenAI Decisions, vLLM D3, LLMs, BERT and TF-IDF on 29,684 real product names (Senko Rašić, GitHub, updated Dec 4, 2026)**: 5,938-item test set. TF-IDF 96.7% (≈$0), BERTić 96.5%, Gemma 4 31B 95.8% ($0.067/1k), OpenAI Decisions 95.4% (246 ms, $0.040/1k), D3 94.2%, Haiku 5.5 94.0% ($0.098/1k), Jev 93.8% (166 ms, $0.029/1k). On unseen brands, the zero-shot models win (Jev 94.3% vs TF-IDF 92.7%). TF-IDF needs about 5,000 labels to match Jev.
  - Independent result (real retail data). Retail merchandising. https://github.com/senko/classification-demo
- **Drupal AI 1.6: typed decisions on content, with doubtful answers sent to a stronger model or a person (Tomorrow's Publisher, Dec 23, 2026; Drupal announcement Dec 22)**: Marcus Johansson and Will Huggins report 1,500 brand checks on 100 articles: Jev 89% vs 88% for a leading chat model, 6.5¢ per 1,000 decisions, 0.3 s vs 2.2 s. Editors set the thresholds per action.
  - Vendor claim (project's own test, relayed). Publishing / media. https://tomorrowspublisher.today/news/drupal-ai-1-6-adds-typed-decisions-to-automate-content-checks-a4977ad4ee96/
- **Obsidian note-merge judge: Jev 1.16 and OpenAI Decisions vs GPT-6 Luna and Claude Haiku 5.5 on 70 real note pairs (Young Joon Lee, dev.to, Dec 23, 2026)**: 210 judgments. Luna 210 (1.8 s, prompt tuned on these pairs), Jev 207 (0.17 s), Decisions API 207/201 depending on option order, Haiku 201 (unstable on 4 pairs), three-question split 168. With a 0.9 confidence gate, Jev takes 174 (83%) and the Decisions API 180 (86%) with zero errors, leaving 14–17% for the LLM. About $0.00014 per Jev judgment.
  - Community demo (real personal data). Knowledge management. https://dev.to/lazyengineer/re-measuring-openais-decisions-api-and-jev-accuracy-was-no-longer-the-ob
- **Gemini Decision 2 → Gemini Helium two-stage inquiry triage (y-miyake, Qiita, Dec 23, 2026)**: 60 synthetic Japanese e-commerce inquiries × 2 runs. Clear inquiries: both 90.0%, at 0.34 s vs 1.46 s. Two-stage at a 0.6 threshold: 87.5% at $0.0425, against Helium alone at 80.8% and $0.0975 (−56.4%), with 40% of items sent to Helium. Higher thresholds added cost only. The extraction routing used test labels (upper bound).
  - Community demo (synthetic). Customer service / e-commerce. https://qiita.com/y-miyake/items/1de2507472f6252d3a48
- **Google ADK classifier API for agent routing and tool gating (SecurityBrief, Dec 22, 2026; ADK Python v2.16.0, Dec 3)**: model-agnostic (Gemini Decision 1, GPT-6 Luna Decisions, Jev, LLMs), failing closed to asking the user. Google's figures on 265 hand-labelled cases: Gemini Decision 1 99.4%, 205 ms, $0.027/1k; Gemini 4 Hydrogen 100%, 2,838 ms, $2.86/1k; Gemini 3.8 Flash 100%, 2,813 ms, $0.86/1k.
  - Vendor claim. Agents / security. https://securitybrief.com.au/story/google-adds-classifier-api-to-agent-development-kit
- **When do System One models pay off? Code-mixed classification with Translate and Refit (arXiv 2612.37559, Dec 22, 2026)**: 13 datasets, 8 language pairs. Pre-specified protocol on 11: Kev-9B beats tuned XLM-R and SetFit by 13.9 and 11.6 macro-F1 with 8 labels per class, is non-inferior at 32, and is about 6× more stable. Full-data encoders still win on several hate and offence sets.
  - Independent result. Moderation / multilingual. https://arxiv.org/abs/2612.37559
- **Large decision models as zero-shot recommenders: a diagnostic study (arXiv 2612.36042, Dec 22, 2026)**: three decision models beat trained recommenders, retrievers and LLM prompting on three dialogue datasets, and are fast. They lean on known titles, listwise choice favours the first candidate, and stated dislikes are only partly obeyed.
  - Independent result (public datasets). Retail / recommendation. https://arxiv.org/abs/2612.36042
- **InsureJev: a 0.8B decision model fine-tuned on California insurance appeal decisions (kxchia1, GitHub, Dec 22, 2026)**: public Persius/imr-appeals, 9,723 test records. Overall 85.45% vs TF-IDF 83.63% vs untuned base 63.38%. Overturn prediction 77.20% vs 75.16% (majority baseline 66.07%). Brier 0.2012.
  - Community result (real public data). Insurance claims. https://github.com/kxchia1/InsureJev
- **Voice restaurant game: Python shortcut → Jev → GPT-6.3 Astra fallback (Rizèl Scarlett, dev.to Dec 23 / LinkedIn Dec 18, 2026)**: her own benchmark: Astra 96% at 1,703 ms, Jev 1.16 87% at 83 ms, earlier Jev 53%, Clef-2 36%, Clef Flash 25%. Test size not given.
  - Community demo. Games / voice agents. https://dev.to/blackgirlbytes/how-i-made-my-voice-agent-respond-faster-with-jev-and-gpt-63-astra-iki
- **Nihon System Giken: Jev tried on email scoring, 1on1 question classification and internal quiz grading (t_maki, Qiita Jev Advent Calendar, Nov 30, 2026)**: 1on1: 57% agreement with Claude Haiku on 186 real questions (dropped). Quiz grading on 60 Claude-written answers: Jev precision 0.879 / recall 0.975 at 0.21 s and about $0.0004, vs Haiku 5.5 0.975 / 0.979 ($0.0011) and Sonnet 5.5 0.989 / 0.982 ($0.023). At a 0.7 threshold there were 0 false ticks, but misses rose from 7 to 34.
  - Published case (internal company test, tiny). HR / internal tools. https://qiita.com/t_maki/items/eaa31395bb216e9ef548
- **SWE-Decision: 17.26M-example decision-model dataset for routing and test-pass prediction (UChicago Booth, Hugging Face, Dec 22, 2026)**: ensemble-probability targets, which match the gold label 86.42% of the time. Soft-target training gives ECE of 0.62% vs 26.35% with hard labels (routing), and 0.43% vs 12.55% (programming).
  - Resource / independent result. Software / routing. https://huggingface.co/datasets/uchicagobooth/SWE-Decision
- **APUS Reflex 4: open decision model on Qwen4-35B-A3B with 10M-token context (Pandaily, Dec 22–23, 2026)**: vendor figures: 69.9% vs 69.5% (base model) over 631 long-context questions. AutomationBench 1.5 pass rate 80% → 90%. Apache 2.0.
  - Vendor claim. Model release. https://pandaily.com/apus-reflex-4-decision-model-open-source-10-million-token-context
- **Jev2DMP: Clef-2 classifies French hospital documents into the 107 DMP type codes, locally (citron, GitHub, Dec 22, 2026)**: validated on 6 fictitious documents, all exact, including a sensitive biopsy report flagged to hide from the patient (p 0.98).
  - Community demo (very thin). Healthcare. https://github.com/citron/Jev2DMP
- **Jev as an experimental scientist, re-run (Vajraaaang, GitHub, Dec 23, 2026)**: Jev 1.14 chose "no intervention" in all 8 synthetic systems (505 of 512 times when that option was not first). A revised prompt also scored 2/8.
  - Negative result (synthetic). Science / labs. https://github.com/Vajraaaang/jev-experimental-science
- **Update, 49Agents permission layer (FINDINGS.md)**: threshold sweep over 1,060 steps: at 0.55–0.60, 100% recall and 6.6 false positives per 1,000 steps; at 0.80, 77% recall. About $5.24 per 1M agent steps, p50 0.17 s. Labels are unreviewed Claude pre-labels. The live rig found and fixed 4 gate bugs.
  - Published case (company test). Agents / security. https://github.com/49Agents/browser-use-permission-layer/blob/main/results/FINDINGS.md

### Added 2026-12-24

- **EMA: Claude Sonnet 5 writes advice from an agent's past runs, Strands Decider 12B judges relevance and support (Amazon and CUHK, arXiv 2612.38590, Dec 23, 2026)**: the LLM proposes requirements, hidden checks and advice. The decision model keeps only related attempts and supported items. SkillFlow (20 targets × 5 runs): success 86% vs 44% with raw history and 17% with none (+42 pp), at $0.94 vs $1.46 per solved task. Gain drops to +8 pp (not significant) when the history is unrelated. History 10 → 1,000 attempts: EMA rises from 33% to 88%, while RAG stays flat. AppWorld (168 tasks): EMA 72.0%, EMA with self-improvement 79.8%, ACE 74.4%. Total cost per task: EMA+SI $0.327 vs ACE $1.578. "Not a live production system."
  - Independent result (public benchmarks, verifier answer keys). Agents. https://arxiv.org/abs/2612.38590
- **Interrogate, Then Read: a 2B decision model decides whether the LLM agent reads each tool output (Mahindra University, arXiv 2612.38798, Dec 23, 2026; AAMAS 2027 Findings)**: Decider-2B answers typed questions about the observation, and a learned gate chooses to read in full or show a card. Agent: Qwen3.5-9B. WebShop-HTML: 40.8% vs 34.0% for full reading, with 47% fewer input tokens. MedAgentBench: 58.5% vs 60.5% (not significant), with 33% fewer tokens. ScienceWorld: 31.1% vs 31.3%, with 13% fewer. LLM summaries collapse (14.9% and 19.3%). Pre-registered selection rules.
  - Independent result (public benchmarks incl. clinical FHIR records). Healthcare / e-commerce agents. https://arxiv.org/abs/2612.38798
- **S1bylSense: Microsoft-Decision-1.1 allocates GPT-6.2 Sol's sandbox exploration when building verifiers (Microsoft Research, arXiv 2612.39510, Dec 23, 2026)**: the decision model sees only objective evidence, never the LLM's reasoning. AutomationBench (600 tasks, 6 enterprise domains): Best-of-N 53.93% vs 49.77% for the best ground-truth-free baseline. ROC-AUC 77.7 vs 71.5. Verifier-guided completion 55.49% vs 52.36% (Veritas) and 45.33% unguided. Build cost $1.70 per task vs $5.49 (RRD) and $0.51 (CodeT).
  - Independent result (Microsoft authors evaluating Microsoft's own model). Enterprise SaaS agents. https://arxiv.org/abs/2612.39510
- **DECIBEL: LLM-judge biases in 20 decision models (Deng, Xu and Zhao, GitHub, Dec 23–24, 2026)**: 8,036,805 judgments. 16 of 17 decision models favour the first of two open-ended answers, about 14 pp on average. An authority statement backing the wrong option cuts accuracy from 79% to 53% on financial questions and from 93% to 84% on contracts. Decision models favour their backbone's answers (ρ = 0.70). They keep 73% of the backbone's order effect and 51% of its authority effect.
  - Independent result. Evaluation / LLM-as-judge. https://github.com/DECIBEL-Audit/DECIBEL
- **Correction: Drupal AI 1.6 brand checks (Tomorrow's Publisher, Dec 24, 2026)**: the 1,500 checks are 100 fictional-brand articles × 5 runs × 3 configurations. Jev 89.2% (0.307 s, 6.5¢ per 1,000). GPT-5.6 Sol 87.6% with reasoning off and **99.8% with reasoning on**. Jev wrongly blocked 39 of 250 compliant articles; the reasoning model blocked 1. Replaces the r1223 "88% leading chat model" framing.
  - Vendor claim (synthetic). Publishing / media. https://tomorrowspublisher.today/news/drupal-ai-1-6-lets-teams-split-content-checks-into-separate-actions-f43475728d9c/
- **Kuribocchi: live anonymous Christmas chat. Clef-flash checks every message before sending, Gemma 4 writes the end cards (sh_araki, Qiita, Dec 24, 2026)**: 4-way choice (none, dating, harassment, personal info) with the last 10 messages as context, after a regex for contact details. Blocking on "sum of non-none ≥ 0.8" instead of "top-1 ≥ 0.8" fixed split votes: 28/29 on the evaluation set. About 1.4 Neurons per check, about 300 users a day on the free tier.
  - Community demo (live public app, 29-item evaluation). Trust & safety. https://qiita.com/sh_araki/items/4641b79135b7e1d7866e
- **HN sentiment tracker by AI lab, classified with Jev inside Kadoa (Adrian Krebs, Dec 23, 2026; HN 454 points)**: Kadoa (his startup) extracts and aggregates the comments, and Jev classifies whether each one judges a lab or model and how favourably. Covers 89 models since 2022. Jev agreed with his labels on 92% of about 100 comments.
  - Published case (founder's own product, thin validation). Market research. https://www.adriankrebs.ch/hn-lab-sentiment/
- **"Opus 5.6 most condescending": Jev 1.14 as a pairwise judge of LLM answers (micjm, Dec 23, 2026; HN 532 points)**: 71 battles; Opus 5.6's lead CI is −0.3 to +66.1 Elo. 0 of 700 single responses scored above 0.5. Astra 6.3 agreed 50/60, and 36/38 when Jev was at least 60% confident.
  - Community demo. Evaluation. https://micjm.com/blog/opus-5.6-most-condescending/
- **Anesttec (アネステック): Jev and 8 other models on inquiry triage, defect tickets and exams (Anest_Doi, Qiita Jev Advent Calendar day 18; Dec 15, updated Dec 18, 2026)**: Complaint/department triage: Jev 91.3% vs Sonnet 5.5 96.7%, at $0.024 vs $3.67 per 1,000. Urgency 47–75% for every model. Fictional defect root cause (18 options): Jev 87.1%. The real-data part (107 masked past defect tickets, human labels) was "not very useful". At confidence ≥ 0.9, Jev covered 51.3% of items at 98.8%. Labels on the synthetic sets are Claude-made.
  - Published case (company test, mostly synthetic). Software QA / customer service. https://qiita.com/Anest_Doi/items/002630f12700dc7b9d34
- **SHIFT Inc.: Microsoft-Decision-1.1 pre-screens Purview eDiscovery chat logs for harassment investigations (Nakane Tetsuhiro, SHIFT Group tech blog, Dec 17, 2026)**: The company gets an investigation request every few weeks. Two yes/no questions (power and sexual harassment) are asked per Teams or email message, and investigators review the highest probabilities first. The model separates the manufacturing phrase "the screw got stripped" (power 6.1%) from insults (67.0%), where Purview Communication Compliance often misfires on that phrase. No accuracy or time-saved figures; PoC code.
  - Published case (internal process, no outcome numbers). HR / legal. https://note.shiftinc.jp/n/n6d1fa6132f30
- **jev-labeler: a 33 MB distilled decision model labels Apache OpenDAL PRs and issues on one CPU core (Kilerd, GitHub, Dec 23–24, 2026)**: 120 human-audited items. PR type accuracy: 96.4% vs rules 91.7%, TF-IDF 88.1% and live Qwen 3.8 27B 98.8%. 111 ms on one core. Zero-shot on ratatui: 72.3%.
  - Community result (real repository data). Software ops. https://github.com/Kilerd/jev-labeler
- **Vals Router Index: OpenRouter's "Jev Router" (Vals.ai as of Dec 9; Folkbench recap Dec 24, 2026)**: overall 54.17% at $5.30 per task vs Shift-X 59.64% at $1.44 and Ramp 55.68% at $0.96. Coding 49.97% at $11.14. Jev Router is 2nd or 3rd on EMB (70.98%) and Terminal-Bench 4.0 (45.96%).
  - Independent result (mostly private tests). Model routing. https://www.vals.ai/benchmarks/vals_router_index
- **vigilant-heron: rules plus Jev as a WAF vs OWASP CRS (quack.jp, Zenn, Dec 24, 2026)**: synthetic holdout of 86 attacks and 118 normal requests. Attacks blocked: 81 vs 66. Normal requests wrongly blocked: 0 vs 4. Prompt injection: 12/12 vs 3/12. 157 ms median, about $39 per 1M calls, fails open by default.
  - Vendor claim (synthetic). Security. https://zenn.dev/chataclaw/articles/646d1e0f82fa8d
- **Baseten's five open decision models and their serving (Kiely and Feil, Dec 23, 2026)**: bison-1, mammoth-1, groundhog-1, elephant-1, joey-1. Prefill-only, with bidirectional blocks. Production latency targets under 100 ms (30–50 ms for small models). Elephant cold start about 2 s weights + 11 s runtime over 1,200 starts.
  - Vendor claim. Infrastructure. https://www.baseten.co/blog/inference-engineering-for-decision-models/
- **SenseNova Decision 4B (SenseTime, Pandaily, Dec 24, 2026)**: open multimodal decision and grounding model. Decision Index 0.4.1 score 77.41, claimed above Jev 1.14, Gemini Decision 1 and GPT-6 Luna. 41 ms text, 125 ms visual. ECE 2.28%.
  - Vendor claim (model release). https://pandaily.com/sensetime-sensenova-decision-4b-multimodal-decision-grounding-model-open-source
- **JevBot: a decision model drives a robot arm by keyframe choices (arXiv 2612.38446, Dec 23, 2026)**: RLBench-18 59.1% at 0.331 s per round; 100/120 trials on a real robot.
  - Independent result. Robotics. https://arxiv.org/abs/2612.38446
- **Phantom Abliteration Transfer: a decision model cannot spot data from an uncensored teacher (Abhishek Mishra, arXiv 2612.39070, Dec 23, 2026)**: Jev serves as the refusal judge (251 harmful prompts). As a detector of abliterated-teacher answers, it is at chance even few-shot, as is Kimi K3.1 Pro.
  - Negative result. Safety / data screening. https://arxiv.org/abs/2612.39070
- **Toronto Traffic Pulse: Gemini Decision 2 scores 336 live city traffic cameras with 6 questions each (mwjoffe, GitHub, Dec 23, 2026)**: about 36 s and about $0.05 per citywide sweep (about 510K input tokens), about $4.75 a day at 15-minute intervals. No accuracy check.
  - Community demo. Public sector / transport. https://github.com/mwjoffe/toronto-traffic-pulse
- **Digital Grid: considering Gemini Decision 2 for labelling and masking sales-call recordings (Koji Suganuma, Zenn company Advent Calendar, Dec 24, 2026)**: today's pipeline is Gemini Transcribe plus Gemini 3.8 Flash labels feeding weekly KPIs. The switch is being evaluated because 3.8 Flash retires Sept 2027. Plan only.
  - Unverified (plan). Sales / call centre. https://zenn.dev/digitalgrid/articles/841ac78fb3ab74

### Added 2026-12-25

- **IBM AskIBM: Granite Switch decision adapters tested against the Claude Sonnet 5 router on real traffic (IBM Research technical note, Dec 17, 2026)**: AskIBM handles about 20,000 chats a day for more than 250,000 employees. Today Claude Sonnet 5 routes every turn (quick action, answer from search, or hand off to specialist agents) at 8.5 s median. Three adapters fine-tuned on AskIBM data run on one GPU: quick action, router, and injection guard. On 1,000 real held-out turns the router matched Claude's call 85% of the time. A full turn took 3.65 s median in the lab. Quick actions reached 69% → 87% after fine-tuning, "on par" with the production classifier. Claude Opus with Granite Switch over MCP asked a clarifying question in 67 of 78 ambiguous conversations vs 31 on its own (MT-RAG-UN). The answer key is agreement with Claude; not yet switched over.
  - Published case (company test on its own production traffic). Enterprise IT / internal service desk. https://research.ibm.com/blog/granite-switch-412-augmenting-frontier-models-with-granite-switch
- **Snowflake Decision routes, Claude Haiku 5.5 judges the unsure 17%: entity resolution (Augusto Rosa, Archetype Consulting, Snowflake Builders Blog, Dec 21, 2026)**: the decision model accepts at ≥0.9 and rejects below 0.5, and Haiku judges the 0.5–0.9 band (16.7% of pairs). F1 0.931 on 10K and 0.917 on 100K gray-zone pairs at $0.08–0.09 per 1,000, vs Claude Sonnet 5.5 alone at F1 0.938 and $1.49 (about 5% of the cost). Decision alone: 0.848. In its 50–80% band only 6–21% of pairs are true matches; above 0.9 it is 97% right. Synthetic data (3M people, full answer key) is modelled on a client's 371 labelled pairs. For the client (about 17M records), the AI pass adds under 1 point of recall.
  - Published case (consultancy test, synthetic data). Retail / Customer 360. https://medium.com/snowflake/snowflake-decision-claude-haiku-near-sonnet-accuracy-for-entity-resolution-at-about-5-of-the-fab2a69019fe
- **FinDecide: 20 decision models vs 9 LLMs on Korean banking tasks (KakaoBank Financial Tech Lab, arXiv 2612.40210, Dec 24, 2026)**: 12 datasets (8 from KakaoBank) covering smishing (2,049 messages), harmful queries, banking-math errors, RAG hallucination detection, retrieval relevance and sufficiency, and intents. Best decision models average 84.8% vs Claude Opus 5 85.8% over 13 text tasks. Decision models win 5 tasks, tie 1 and lose 7. KorSmishing: Gemini Decision 2 96.0%, Opus 95.8%, Jev 1.14 77.4%. Decision models beat base LLMs on calibration in 13 of 16 comparisons, but in only 5 after temperature scaling. Weakest on Korean financial knowledge.
  - Independent result (bank research lab, zero-shot). Banking. https://arxiv.org/abs/2612.40210
- **DECA Bench: decision models on rule-bound mid-call decisions (Bluejay Labs, Dec 23–24, 2026)**: 300 text questions (bank, clinic, retail and insurance call centres, each with 30 rules and records). Best decision model: Gemini Decision 2 at 67.6% (135 ms, $0.30 per 1,000). Others: SubQ Snap 1.3 55.3%, Liquid d1.3-ultra 54.3%, GPT-6 Luna Decisions 42.6%, Microsoft Decision 1.1 39.0%, Jev 1.14 35.3%. Six models are statistically at chance (29.3%), including Decagon's Decibel (30.1% vs its maker's 89%). Reference LLMs: GPT-6.1 Sol high 99.5% (3.1 s, $6.19), gpt-oss-120b 48.5%. Hardest types: evaluation 32.6%, conversation state 36.4%.
  - Independent result / negative result. Voice agents / customer service. https://research.getbluejay.ai/benchmarks/deca/leaderboard
- **SOBisect: Jev scores steer git bisection to the bug-inducing commit (Kutay Demiray, GitHub replication package, Dec 25, 2026)**: total checks with Jev + BM25: 636 vs 1,083 for standard bisection and 825 for Fonte, on 206 Defects4J bugs. Linux kernel (259): 1,000 vs 1,909 and 1,399 (StackVote). Jev alone: 866 and 1,694, worse than a matched non-AI control (771 and 1,140). Clef Flash alone: 991 and 1,827. Pre-registered 200-case held-out set.
  - Independent / community result (real bug data with answer keys). Software engineering. https://github.com/KutayDemiray/sobisect-replication
- **Clay: lead routing with Jev, escalating to the Claygent LLM agent below a 0.85 confidence line; Clay launches its own Classify decision model (Rachel Cai, Clay blog, Dec 23, 2026; Nico Druelle's skill)**: free code checks run first, then one Jev call answers all routing questions. Below 0.85, Claygent reads the company website, then a human settles the rest. Every decision is logged with who decided and an override field. Clay claims 4× cheaper routing, minutes to seconds, and accuracy 75% → 98%. **Nico's own SKILL.md shows 8 demo signups instead:** 0/8 wrong owner vs 2/8 for rules and 3/8 for four AI columns (32 runs). He writes "not a benchmark". Josh Whitfield runs Jev first and sends unsure rows to Parallel's Decisions API.
  - Vendor claim (Clay) / community demo (builder's test). Sales / RevOps. https://www.clay.com/blog/gtm-agentic-workflows
- **AI Shift (CyberAgent group): 9 models on 1,600 synthetic product-selection questions (Kimura, AI Shift Advent Calendar day 25, Zenn, Dec 25, 2026)**: Jev 1.16 99.6% (280 ms, $0.059 per 1,000), Gemini Decision 2 100%, Liquid d1.3-ultra 99.9%, GPT-6 Luna Decisions 82.3%, Clef Flash 75.3%. Gemini 3.5 Flash (minimal reasoning) scored 73.1% at 1,231 ms and $2.36. With 99 near-miss products Flash fell 97 → 21; with 5 conditions, 100 → 6. For the VoiceAgent phone ordering product; no coupling yet.
  - Published case (company test, synthetic, LLMs at minimal reasoning). Retail / voice commerce. https://zenn.dev/aishift/articles/6dc044078cde4b
- **Loop or Ask?: Claude Opus 5.5 writes decompositions, a looped decision model answers lookups, code combines (Peize Ding, arXiv 2612.40766, Dec 22/25, 2026)**: ask beats a direct decision on rules (99.2% vs 68.2%) and FrozenLake 4×4 (91.7% vs 18.5%). Reasoning tokens are best on ALFWorld (79.3%). Opus-written programs: chains 95% vs 80% hand-written; FrozenLake 85% vs 90% (20 decisions each). Confidence routing between loop and ask did no better than random.
  - Independent result (synthetic plus ALFWorld). Agents. https://arxiv.org/abs/2612.40766
- **Self Decision Distillation (Tencent Hunyuan, arXiv 2612.41022, Dec 24, 2026)**: an LLM distills its own reasoning into a Jev-style student of itself. Qwen3-4B-Jev beats zero-shot frontier LLMs on Orak (9 games), about 40× faster and 284× cheaper than GPT-6.2 Sol.
  - Independent result (research). Games / methods. https://arxiv.org/abs/2612.41022
- **Cyber-Jev-Bench V1.0 (Ant AI Security Lab / inclusionAI, GitHub, Dec 25, 2026)**: over 200 security decision tasks in 7 domains; 127 text entries and 92,980 questions, items private. Top: APUS-Reflex2.2 72.1. Jev 1.16 is 20th (67.5), Clef-2 60.1, Nemotron 3.5 Decision 8B 56.5.
  - Independent result (benchmark). Security. https://github.com/inclusionAI/cyber-jev-bench
- **NTT DATA: cost estimate for Jev-type models in TopicGPT topic assignment (nttdata_tech Advent Calendar, Zenn, Dec 25, 2026)**: estimates only, from public prices and papers; the authors say nothing was measured on their own data.
  - Unverified. Text analytics. https://zenn.dev/nttdata_tech/articles/3a351c4e5e377a
- **Demos (Dec 24–25, 2026)**:
  - kskwtnk: Google Meet "unanswered question" detector on Gemini Decision 1 (self-acted test only)
  - kashinari: Gemini Decision 1 vs 2 on 60 COCO cats (at 90%: 25 vs 59 found)
  - ys-yoshida: Strands Decider on 4 AWS environments (59–192 ms round trip)
  - HeliumDive: UI Automation → Jev and local VLM → LLM, 43/43 above threshold
  - AntiBluff: local tev1 audits 60 ComfyUI repos, escalates to a 35B LLM
  - Neo4j: decision-model graph traversal (510 calls)
  - Community demos. https://qiita.com/kskwtnk/items/293a01b2831d050660ba, https://zenn.dev/kashinari/articles/9c7afd44975fa5, https://qiita.com/ys-yoshida/items/0d22aa3f7af9a82ffcfb, https://dev.to/yhs0719yhs/heliumdive-a-windows-pc-agent-that-clicks-in-015s-first-and-asks-the-ai-last-44j1, https://dev.to/900_bytes/i-scanned-60-comfyui-custom-nodes-locally-here-is-what-actually-runs-when-you-install-them-586i, https://medium.com/neo4j/graph-traversal-with-decisions-1d8a4fa54850

### Added 2026-12-26

- **news-briefing: an LLM writes, Jev checks claims against frozen excerpts, Perplexity Decider confirms, an LLM repairs (elanthus, GitHub; study Oct 16–19, live to Dec 25, 2026)**: a public daily AI news briefing (HY3, Claude Haiku 5.5 or DeepSeek V4 Flash write). Jev scores six check kinds (threshold 0.80; 0.60 for citations) and Decider v1.2 must confirm in isolation. One bounded repair follows, and a slot publishes only if follow-up checks pass. Frozen 28-day study: 25 flags in 15,713 checks, 19 confirmed; 13 of 16 repairs applied; $2.10 total. Blind human adjudication: supported claims 8/14 originals vs 13/14 repaired, but meaning preserved 0/14 pairs. Raw reviewer agreement on support was 28/45. Live: 72 of 73 dates ready (Oct 14 – Dec 25); review spend $3.64.
  - Community demo (one-person production service, frozen protocol, human-adjudicated; small n). Media / content publishing. https://github.com/elanthus/news-briefing/blob/main/docs/results/jev-stage-v1.md
- **ED triage second look: Winnow-E4B and Liquid d1-3B fail a pre-registered test on 586 real Korean ED patients (Nick Chen, GitHub plus iThelp article, Dec 26, 2026)**: rank nurse-rated KTAS 4–5 patients so 117 get rechecked; experts say 78 were urgent. Winnow AUROC 0.63 (passes gate 1); it finds 21 vs 16 by chance (+5, CI −3 to +13), so it fails gate 2. d1 AUROC 0.50 fails gate 1. Pain score found 30.8; untuned Gemma 4 found 26. Post hoc: 71 of 117 slots went to trauma. With the nurse's level in the input, Winnow copied it 586/586, and a "random number" field moved it +70.6 points. Option order alone moved it a median of 31 points. Public PLOS ONE data with an expert answer key; protocol frozen with a timestamp; drafted with Claude Code.
  - Independent result / negative result. Healthcare (emergency triage). https://github.com/nickchen1998/ktas-decision-models
- **Salesforce Agentforce: Koa Decisions replaced the GPT topic classifier, about 1.5 s to under 50 ms (Salesforce Engineering, Sitaram Asur et al., Dec 7, 2026)**: Koa Decisions is a Gemma-based single-control-token classifier (up to 500 tokens, randomized label mappings for zero-shot categories). It picks the topic before the generative LLM takes over. Also tested for voice semantic endpointing ("significant improvements" vs GPT, no figure). 10–20 more internal uses identified (classification, policy and safety checks). No production accuracy published; the paper benchmark is 85.5% intent routing, up to 7.5× faster than frontier LLMs.
  - Published case (production), self-reported, latency only. CRM / customer service agents. https://engineering.salesforce.com/engineering-ai-decision-models-how-salesforce-slashed-agentforce-routing-latency-by-more-than-30x/
- **Decision models as eval judges on 98 production traces from an apartment-leasing AI agent (Hamel Husain and Antaripa Saha, hamel.dev, Oct 20, 2026)**: the decision model returns P(failure) for each agent trace, against a human key of 61 failures and 37 passes. With 80% precision and recall floors, OpenAI Decisions (GPT-6 Luna) reached F1 0.87 at 3.72¢ per 100 evals and Perplexity Decider F1 0.79 at 0.82¢. Liquid d1 and Clef Flash fell short; one Clef group predicted 8% where 60% failed. Jev and d1-ultra were well calibrated (Brier 0.187 and 0.173). Default 0.50 thresholds underperform.
  - Independent result (real production traces, small n). Real estate / leasing customer support. https://hamel.dev/blog/posts/decision-model-evals/
- **Qoder (Alibaba): an in-house decision model gates agent actions and selects memory and knowledge (Alibaba Cloud blog, Dec 25, 2026)**: "already in practical use" for action-safety blocking (+21.75% quality, +45.63% speed, −96.9% cost vs unnamed models), memory relevance (+6.9 ranking, +7.09 recall vs GPT-6 Luna Decisions and Gemini Decision 1) and knowledge relevance (+7.65, +6.83). Qoder Decision Lite 1 is #1 on the JevBench Composite (82.1). No datasets or volumes.
  - Vendor claim, thin evidence. Developer tools / coding agents. https://www.alibabacloud.com/blog/qoders-in-house-decision-model-tops-the-jevbench-composite-leaderboard_603934
- **HN "Jev 1.16" thread: practitioner uses (Dec 25, 2026, 172 points)**:
  - routing financial termsheets, factsheets and KIDs
  - classifying 600,000 keywords for under $2 at an e-commerce SaaS
  - transaction categorisation (dumplingmoney)
  - "quality of our accounting system went up massively while cost went down"
  - Azure-only teams picking GPT-6 Luna Decisions
  - Unverified (comments). https://news.ycombinator.com/item?id=51052794
- **Demos and thin items (Dec 25–26)**:
  - siino A2UI forms: Gemini 3.8 Flash writes JSON vs Jev answers and rules build the form. 16.5 s vs 0.37 s; checks 26/27 vs 27/27 (3 cases).
  - freee's LLM Proxy added the OpenAI Decisions API (year-end post, no use)
  - GitHub Copilot SDK decision models in public preview (Dec 17)
  - ghariza 1.7B open agent decision model; dessq HR and IT helpdesk; shiguang-album (Jev first pass, LLM review)
  - Evil Martians Jev T-800 Santa demo; Nemotron Decision Street Fighter II
  - Community demos / product news. https://zenn.dev/siino/articles/a2ui-akiya-catalog-domain, https://developers.freee.co.jp/entry/freee-ai-platform-2026, https://github.blog/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/, https://github.com/M0-AR/ghariza, https://github.com/adarshshukla4312/dessq, https://github.com/clementzhang29/shiguang-album, https://evilmartians.com/chronicles/i-vibe-coded-a-65-dollar-t-800-that-hunts-santa-using-jev-and-an-esp32

### Added 2026-12-27

- **LangChain raven-1: a decision model that judges LLM agent runs up to 6.6M tokens long (LangChain Labs blog, Dec 16, 2026)**: A 70M projection model picks the relevant 128-token chunks, then a decision model fine-tuned from Qwen3.6-35B-A3B (8 of 40 layers removed) answers typed questions about the run ("user frustrated?", "stuck in a loop?", "tool call failed?") with evidence spans. The test set came from six of LangChain's own agents: 23,767 question–answer pairs, 27 questions, median 72K tokens (95th percentile 1.6M). raven-1 scored 77.3 at $1.14 per 1,000 trajectories vs Claude Opus 5.5 85.3 at $497, so about 90% of the accuracy at about 1/450 of the cost. Standard Jev 1.14 scored 4.9 points lower at similar cost. Liquid d1.3-ultra scored 1.0 higher overall but lost above 1M tokens. Evidence spans matched 74.8%. In 700 sampled threads from 7 internal agents, 22 exceeded 1M tokens. Price is $0.00075 per request plus $0.0025 per 1M tokens; free in LangSmith Online Evaluators until Dec 31. In a community check (Guille6520, Dec 18, 3,012 synthetic support trajectories), short runs had 98–100% of faults found with 0–0.8% false alarms. Long runs (18 per type) found only 14/18 frustrated, 6/18 looped and 7/18 false claims, and missed every loop and false-claim fault beyond 100 blocks.
  - Vendor claim (vendor's own internal agents; labels not published). Community check is a demo on synthetic data. AI agent operations / evaluation. https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories, https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories, https://github.com/Guille6520/raven-trajectory-audit
- **Kuruma Draft (クルマドラフト会議): Microsoft-Decision-1.1 scores 40 cars and gpt-6.2-sol is called only on split votes (nomhiro, Zenn Dec 17, updated Dec 22; repo and findings Dec 27, 2026)**: One decision call asks up to 67 questions (about 11,400 tokens, 0.46 s): noul fit for each of 40 cars, a choice asked 3 times with shuffled order, conditions read from free text, an injection check and checks on the LLM's sales copy. Code enforces height, seat and budget limits. gpt-6.2-sol picks from the top 5 only when the top choice is below 0.5, and gpt-6-luna writes the copy. On 45 synthetic profiles (answer keys from sol and from Claude Opus, not humans), decision + code + sol matched 97.8% / 91.1% with 0 violations at $1.07 per 1,000, vs sol alone at 97.8% / 93.3% for $11.18. Decision + code alone scored 91.1% / 84.4%; luna alone 71.1%. At top probability ≥ 0.5: 33/33 (13/15 on Claude's keys). Shuffling option order changed the top pick for 43% of 40 profiles. Copy check: 10/10 rude or pushy texts caught; fabrications 74% caught with 11% false alarms. Live event: 44 real users, 2 rewrites, median 1.7 s to result. On 60 unseen personas, button-only match went 30% → 55%. Tuning raised the dev set 84% → 93% while the test set stayed at 87% (author's own overfitting note).
  - Community demo (live public event app; synthetic evaluation with LLM answer keys). Automotive retail. https://zenn.dev/nomhiro/articles/kuruma-draft-decision-llm-hybrid, https://github.com/nomhiro/proposal-car-use-decision-model
- **Headwaters: Azure OpenAI Decisions API checks phone photos of documents before AI-OCR (Headwaters Co., Zenn Nov 3; SpeakerDeck Dec 23; talk Dec 25, 2026 at すきやねん Azure!! #45)**: gpt-6-luna on the Decisions API answers one choice per photo (scan, warping, skew, screen photo, uneven lighting) to pick the preprocessing before OCR. On 100 labelled photos (20 per class) from the public Real5-OmniDocBench it got 72/100 right (95% CI about 63–80%). By class: lighting 95%, skew 90%, scan 90%, screen 65%, warping 20% (11 of the 20 warping photos called skew). At confidence ≥ 0.9 it was right 37/39; at 0.0–0.5, 8/22. The run used 263,302 tokens. The talk proposes keeping answers at ≥ 0.9 and sending the rest to an LLM, but the handoff figures quoted are CMU's (arXiv 2609.26550), not Headwaters' own. Speaker: Takekawa Tomoki. A separate Dec 4 Headwaters release describes a poster using Decision-1 and Jev to score story-translation candidates (no numbers).
  - Published case (company test on public data; LLM coupling proposed, not measured). Document intake / AI-OCR. https://speakerdeck.com/headwaters/azure-openai-decisions-api-o-katsuyou-shita-ai-ocr-no-seido-koujou-shisaku, https://zenn.dev/headwaters/articles/f441bb79e5b8d9, https://www.headwaters.co.jp/news/azure_45.html
- **Vercel AI Gateway Auto Routing: `vercel/decision` rates each request and the gateway picks the LLM (Vercel changelog, Dec 26, 2026)**: The decision model rates the request as Light, Standard, Advanced or Frontier and "never answers your prompt itself". The gateway routes to the top-ranked model in that tier by capability, then cache-adjusted price. Conversations stay on their model while the cache is warm, tool-result turns skip the decision call, and users can steer in plain language. Tier probabilities and candidates are logged in response metadata. There is no routing surcharge (customers pay the served model plus the decision call). Public beta, BYOK not supported. No accuracy or savings figures.
  - Vendor claim (product launch, no customer, no numbers). AI infrastructure / model routing. https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway, https://vercel.com/docs/ai-gateway/models-and-providers/auto-routing
- **Decision models picking among an LLM planner's moves never beat the LLM (ahklsfg, GitHub, Dec 27, 2026)**: DeepSeek V4.1 Flash proposes Blocksworld moves; Jev, Gemini Decision 1 or a logprob judge picks one. On 12 hard states, DeepSeek with reasoning scored 12/12 optimal ($0.0419, 833 s) and without reasoning 8/12 ($0.0005, 31 s). The best of 32 hybrids scored 7/12 ($0.0052, 158 s); the best external selector (Gemini) 6/12. Without reasoning, the planner left the optimal move out of its proposals in 4/12 states. Misleading lookahead hurt the selectors. The 100-state held-out set was never used.
  - Independent result (negative; pilot, small n). Agents / planning. https://github.com/ahklsfg/decision-models-blocksworld-study
- **Jev-Interaction: Jev decides whether a voice agent stops, finishes its sentence or continues, while a response model writes the reply (NativeBond Lab, Xidian, Northwest A&F, Fudan; arXiv 2612.40556, Dec 24, 2026)**: Jev scores what the caller's interjection is for, and a policy maps that to an action. On 48 recorded English and Mandarin requests with a 3.2 s overlap limit, the mapped controller switched as intended on 39/48 vs 20/48 for direct scoring. At the default 1.2 s limit it managed 1/48, because the forced stop fires before Jev answers. In a separate matched replay, both controllers switched on 42/41 recordings with 6.4–7.9 s left, 24/23 at about 5 s and 0 at about 3 s. "Finish the sentence" was obeyed 166/166, then 99/160, then 0/100 as less time remained.
  - Independent result (lab replay, small n). Voice agents / contact centres. https://arxiv.org/abs/2612.40556
- **Calibration of 9 decision models: are the probabilities literal? (coolsteed / Bolun Zhang, GitHub, Dec 26, 2026)**: 91 cases with known true probabilities, 8,409 requests. For a 1% coin, Jev 1.16 said 26% in choice mode but 3% via noul, though it still picked the likelier side in every unequal coin case. Six mutually exclusive intervals asked separately summed to 123%. In a simulated review queue with a 5% failure rate, choice says 25% and triggers needless reviews.
  - Independent result (methods; synthetic). Cross-industry (threshold design). https://github.com/coolsteed/decision-model-calibration
- **Jev 1.16 in Brazilian Portuguese vs English on agent decisions (md-augustolinhares, GitHub, Dec 26, 2026)**: 170 invented cases mirrored in both languages (routing, effort choice, irreversible-action guard, claim support), 350 decisions per language. PT/PT 95.4% vs EN/EN 94.3% (McNemar p = 0.388). Effort choice was +7 pp in Portuguese and routing −2 pp; guard and claim support were 100% in both. At confidence ≥ 0.85 the Portuguese answers were right 283/285. About $0.034 per 1,000 decisions.
  - Community demo (synthetic). Agents / multilingual. https://github.com/md-augustolinhares/jev-polyglot
- **No Re-ranker Wins Everywhere: decision models vs cross-encoders on 29 collections including Brazilian legal and regulatory search (arturnovais, ICAART 2027; code Dec 26, 2026)**: gpt-6-luna Decisions and Jev 1.13 compared with cross-encoders, Cohere and a generative list re-ranker. An LLM judge grades unjudged documents. Collections include JurisTCU, NormasTCU, ANEEL, Ulysses-RF and Regulation-BR. A pilot of about 20 labelled queries chooses the pipeline for a new collection, with seven pre-registered tests. Headline figures were not extracted (they are in the paper's tables).
  - Independent result (numbers pending). Legal / public-sector search. https://github.com/arturnovais/reranker-pilot
- **Clinton Veterinary Clinic: Whisper plus Strands Decider plus a local Qwen LLM fill in exam-room "question trees" (GitHub org, repos Dec 26–27, 2026)**: Whisper large-v3 transcribes. Strands Decider 2B (llama.cpp) answers option questions with follow-ups ("What kind of animal? Dog" → "What breed?"), always offering "not mentioned" and returning a confidence. Qwen 3.5 4B answers open questions and chat in plain text for medical notes. Only speed figures are given: the decider reads 4,000 tokens in 0.6 s on an RTX 3060 laptop, and Whisper's words differed by 3–6%. The LLM answered 9 open questions about a made-up visit correctly in 6 s. There are no accuracy results on real transcripts, and the repos do not say whether it is in use.
  - Published case (organization's own build; unverified use, no outcomes). Veterinary healthcare. https://github.com/clintonveterinaryclinic/transcription-ai, https://github.com/clintonveterinaryclinic/transcription-server
- **Jev product filter silently cut a price-tracking site's new items to 62 a day (tachibanana0, Zenn, Dec 25, 2026)**: A TypeSafe Jev filter ("is this a paper household product?") on a Rakuten-API site made one external fetch per item. That used up Cloudflare Workers' free-plan limit of 50 subrequests per invocation after 2–3 keywords, so about 67 keywords silently returned nothing. The filter was also applied to detergent and soda water, rejecting valid items.
  - Community demo (failure write-up). E-commerce affiliate. https://zenn.dev/tachibanana0/articles/workers-subrequest-limit
- **Strands Decider E2B as difficulty judge in a Bifrost gateway routing to Claude Haiku, Sonnet or Opus on Bedrock (raaacho, Qiita, Dec 25–26, 2026)**: It needs a GPU: CPU took 2 s on the smallest input vs a 1.5 s router budget. One L4 g6.xlarge costs about $0.8/h (about $590/month). On RouterArena, accuracy did not differ across decision-model, semantic and Haiku-LLM routing, and answer cost was lowest with the decision model.
  - Community demo. AI infrastructure / model routing. https://qiita.com/raaacho/items/cdda20aa9c2e36e8ff1c
- **Glancer: a 4B online judge beside a VLM "brain" for robots (arXiv 2612.24607, Dec 15, 2026)**: Checks "subtask done?" and "gone wrong?" at 29 ms per check, and claims to beat frontier decision APIs offline and to recover from failures in a closed loop. Abstract only read.
  - Independent result (abstract only). Robotics. https://arxiv.org/abs/2612.24607
- **Mako-4B: a home-built, temperature-calibrated decision head on Qwen3.5-4B (Danuka Wickramasinghe, dev.to, Dec 25, 2026)**: Top-choice accuracy is 81.24% on multiple choice, 86.86% on yes/no and 75.00% on ordered rating. "I need help with my account" got 72.1% Login support, which shows why a 70% auto-route rule is risky.
  - Community demo. Customer support routing. https://dev.to/danuka_wickramasinghe_993/building-mako-4b-what-changed-when-i-calibrated-a-decision-model-51ag
- **Context Shield: Jev screens tool output and subagent replies for Codex CLI and Claude Code (bojieli, GitHub, Dec 27, 2026)**: Hooks screen content so provider safeguards don't stop overnight agent runs. Checks fail open. No numbers.
  - Community demo (tool, no results). Developer tools / coding agents. https://github.com/bojieli/context-shield
- **LDM Decision Bench v2.3.0 (esube-ai, GitHub, Dec 26, 2026)**: A benchmark of 236K checkable decisions from real work across text, pictures, sound, video and documents, in 161 tasks (137,294 public rows).
  - Benchmark (not a use case). Cross-industry. https://github.com/esube-ai/ldm-bench
- **Evernorth Tech Blog (Cigna group): "Jev Isn't an LLM" (Medium, Dec 11, 2026)**: An explainer on routing, LLM selection, tool narrowing and the "Jev decides, the LLM writes" pattern. It describes no deployment and gives no numbers. Read via RSS only; the page is behind Cloudflare.
  - Unverified (explainer from a health-services company's tech blog). Healthcare / pharmacy benefits. https://evernorthtech.medium.com/jev-isnt-an-llm-9af942d5f587
- **HN comment: decision models used as an advisory over opencode.db agent sessions (cyanydeez, Dec 26, 2026)**: Flags dangerous bash commands. The commenter says the model "inverts certainty" on hedged language. No numbers.
  - Unverified. Developer tools / coding agents. https://news.ycombinator.com/item?id=51063619
- **DECIBEL is now on arXiv (2612.41429, Dec 24, 2026)**: An update to the existing DECIBEL entry, not a new item.
  - Note. https://arxiv.org/abs/2612.41429

Suggested for "Checked and left out":
- **Google DeepMind security oversight agent (Dec 21, 2026)**: Strong production numbers (more than 30M internal tool calls in 7 days, 1.43% sent for review, 4x fewer attacks than a pure AI monitor), but the model tier is Gemini LLMs (3.5 Flash-Lite, 4 Hydrogen), not a decision model. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
- **dev.to "My claims agent would have paid LKR 3 million…" (Dec 26)**: Motor-insurance triage on 34 synthetic claims; Gemini 3.5 Flash-Lite plus rules, no decision model.
- **arXiv 2612.40356 (travel agent; code decides, no decision model)** and **2612.40735 Ideomimicry** (studies decision models as subjects, not a use case).
- **Gemini Decision 2 explainers (dev.to shipsoloai, shamuddin, Dec 26)** and **DANAMIC SenseNova recap (Dec 27)**: secondary coverage of known vendor claims.
- **Show HN fastdecisions.dev (Dec 24, 2 points)**: a DNS decision-model demo; too thin.

### Added 2026-12-28

- **Tazz: a GPT-5.6 Luna support agent for a Brazilian ride-hailing app, with Jev as a one-way judge that may only clear lexical false positives (Everton Resende, consultant write-up, Dec 14, 2026; dev.to Dec 27; Qiita Dec 28)**: Tazz handled about 335 support messages a day across 5 channels (WhatsApp, Instagram, app, web, email). The agent (GPT-5.6 Luna, GLM fallback, 9 tools) writes replies. Before the LLM there is a 6-layer gate; after it, a 5-layer deterministic guardrail (canary checks, numbers, ride status). `typesafe/jev` sits behind the guardrail and can only clear blocks the guardrail raised on wording. It can never clear numeric or canary blocks. On 55 calibration cases it scored 55/55: 0 false blocks and 0 bypasses at a 0.3 threshold, 543 ms p50. The overall agent, on the same model, went from 10 to 23 of 31 eval cases, and handoffs to humans fell from 80.6% to 38.7%. Curated KB lookup went from 29/48 to 48/48. Those gains come from many changes, not Jev alone. The case-study page calls the judge a "calibrated LLM judge"; the blog names `typesafe/jev`. Infrastructure fell from $1,800 to $140 a month, which is unrelated to the decision model.
  - Published case (consultant's self-report on a client's production system; small eval sets; Jev's own effect not isolated). Mobility / ride-hailing customer support. https://evertonresende.com/en/blog/stateful-agents-in-production, https://evertonresende.com/en/projects/tazz, https://dev.to/evertonresende/anatomy-of-stateful-agents-in-production-durable-objects-prompt-caching-and-holdout-evals-189m, https://qiita.com/evertonresende/items/eea6e5443d70aa54cf57
- **Turkish earthquake aid messages: zero-shot open Jev (Laya) fails, fine-tuning fixes it, LLM-labelled distillation into Laya fails (brnalprn, TÜBİTAK 2204-A student pilot, GitHub, updated Dec 27, 2026)**: Real February 2023 help messages labelled by volunteers (deprem-ml, majority of 3): 8,112 training and 2,028 test messages, 11 needs. On the same 150 test messages, macro-F1 was 0.228 for zero-shot Laya-multilingual (ECE 0.416; its confidence was inversely related to correctness, AUROC 0.34; its "hand to a human" head said "act" on every message). Qwen3-8B without thinking scored 0.620 (27 s per message on CPU, 10/150 replies missing labels); TF-IDF scored 0.769; a fine-tuned BERTurk scored 0.892; the 2023 field model scored 0.889. With thinking on 40 messages, Qwen rose to 0.744 macro-F1 at 102 s per message; BERT scored 0.904 on those 40. Fine-tuned on 6,857 human labels, Laya reached 0.729 (0.778 with a tuned threshold, ECE 0.012). When Qwen3-8B labelled 3,000 messages as a teacher, a TF-IDF student matched the teacher (0.600 tuned), but a Laya student scored 0.127 (0.408 tuned). A cost-based threshold cut missed rescue requests from 63 to 9 of 919 (TF-IDF). The comparisons use only 150 and 40 messages, and the author wrote the zero-shot label definitions.
  - Independent result (student pilot on real disaster data with volunteer labels; negative for zero-shot decision models). Public sector / disaster response. https://github.com/brnalprn/jev-deprem
- **Gen-AX X-Ghost: can Gemini Decision route phone calls from raw audio? (Minowa, Gen-AX Research, Zenn, Dec 28, 2026)**: There are 8 fictitious companies (bank, telecom, non-life insurance and others) with 159 call desks; the largest bank has over 70. An LLM wrote 1,310 caller utterances (about 7 s each), which were read by a synthetic voice and converted to telephone quality. Given transcripts (gpt-4o-transcribe), Gemini Decision 2, Gemini Decision 1 and the Azure OpenAI Decisions API (gpt-6-luna) all chose the right desk about 97% of the time. Given audio directly, Gemini Decision 1 fell about 15 points, while Gemini Decision 2 matched its transcript accuracy. On 318 long utterances (30 and 60 s, with corrections and side topics), Gemini Decision 2 got 318/318 from both audio and text; Gemini Decision 1 got 25 wrong from audio. Transcripts were faster and cheaper in every case (about 0.5 s median difference at 60 s). Playing 60 s audio at 2× kept every answer right and cut cost about 25%; on 7 s clips, 2× lost about 2 points and saved about 5%. Answers are measured against intended labels on synthetic speech, not real calls.
  - Published case (company test, synthetic data). Contact centres / voice agents (includes insurance desks). https://zenn.dev/genax_corp/articles/20261222-gemini-decision-voice-agent
- **Clinical trial matching: Jev reranks as well as GPT Luna at one-fifth of the judging cost (Bhatnagar, Patel and Ajith, NYU Generative AI Engineering final project, GitHub, Dec 27, 2026)**: The test set is 50 TREC Clinical Trials 2022 topics (synthetic patient descriptions), with 20 candidate trials each from BM25 plus MedCPT on extracted conditions. It was held out from development on TREC 2021. nDCG@10: hybrid search 0.598, plus Luna whole-trial judge 0.746 ($0.0039 per topic), plus Jev whole-trial judge 0.740 ($0.0008 per topic). Jev minus Luna was −0.006 (95% CI −0.022 to +0.010). Whole-trial judging beat rule-by-rule judging for both.
  - Independent result (student project, public benchmark, pooled relevance judgments). Healthcare / clinical trial recruitment. https://github.com/suryaajith21/reading-the-fine-print
- **rss-curator: the OpenAI Decisions API decides which tech articles are worth reading, then gpt-6.1-terra writes the Japanese summary (catatsuy, Zenn and dev.to, Dec 28, 2026)**: The Decisions API (gpt-6-luna) rates each new RSS article 0–2, and the score is the expected value (p1 + 2·p2). The bar was raised from 0.8 to 1.2 to 1.4 as the prompt improved. Only accepted articles go to the Responses API for 3–5 summary bullets, then to Slack. gpt-6.1-terra replaced gpt-6.1-sol because its Japanese read better. The long fixed rubric sits first in the input so prompt caching applies. Cost was under 1 cent a day. False negatives (a Cloudflare outage post scored 0.03) and false positives (an AWS how-to scored 1.95) were fixed by rewriting the rubric, not by moving the threshold. The author favours precision over recall. No precision or recall figures are given. It runs on GitHub Actions with no server.
  - Community demo (personal production tool). Media / content curation. https://zenn.dev/catatsuy/articles/ae2dcf867e7404, https://dev.to/catatsuy/building-my-own-recommendation-system-with-llms-22do, https://github.com/catatsuy/rss-curator
- **AWS Japan: decision model vs Claude Haiku 5.5 to pick which FAQ section a chat question needs (hikotty, aws_japan publication on Zenn, Dec 28, 2026)**: This is one of 16 cost-cutting methods for a Bedrock chat app, tested on 26 questions. Haiku chose among 8 FAQ domains, cutting input from about 56K to 9,500 tokens on average with 26/26 correct, for $0.00006 per routing call. The smallest Strands Decider v2 model, injecting every domain at p ≥ 0.5, also got 26/26 with English instructions. With Japanese instructions, 2 questions failed because only an unrelated domain passed 0.5. Running Decider on Lambda CPU for this roughly 900-token input was estimated at about $0.001 per call. That is more than Haiku, so self-hosting saves money only against pricier models (Sonnet 5.5 would be about $0.0013). The post also repeats the known Amazon ticketing case.
  - Vendor claim (AWS staff test, 26 questions). Customer support chat / cost optimisation. https://zenn.dev/aws_japan/articles/ai-chat-cost-optimization
- **Email triage on Gemini Decision 2 with deterministic routing rules (Nishito, AI Nexus, Zenn and Qiita, Dec 28, 2026)**: Four questions are asked in one call: category (6 options), sales pitch (yes/no), urgency (0–3) and needs reply (yes/no). Thresholds live in `rules.json`. A pure Python function decides the actions: anything below 0.70 category confidence goes to human review, and ongoing threads and urgent or unclear items are always notified. On 22 anonymised real emails, category and notify decisions were 22/22. On 100 synthetic emails, category was 93/100 and notify 94/100, with 0 missed important emails and 6 extra notifications (all low-confidence reviews). New Relic alerts scored 8/15 because 7 test emails had no sender or product name. No LLM is used.
  - Community demo (consultancy build; small real sample). Operations / inbound email. https://zenn.dev/ai_nexus_jp/articles/gemini-decisions-api-mail-triage-architecture, https://qiita.com/ai-nexus/items/16e1ea4b38d2377d9667
- **Jev 1.16 "LTSafe" re-measured on 48 equipment-inspection records: the 0.9 auto-accept threshold had to move to 0.93 (jodycraft, Zenn, Dec 28, 2026; measured Dec 19)**: The question is whether to escalate before restarting the line, asked of 48 manufacturing inspection records (9 needing immediate action). Accuracy was 41/48 for Jev 1.13 and 1.14 and 40/48 for 1.16, with no misses for any version. At p ≥ 0.9, 1.13 was 8/8 and 1.14 7/7, but 1.16 was 8/10. Two "plan a fix within 24 h" records crossed 0.9 while their severity score was correctly 2. Raising 1.16's threshold to 0.93 restored 26 auto-accepted with 0 errors. Brier scores were 0.103, 0.110 and 0.131. Cost was $0.00091 per 48 records at the holiday discount. No LLM is in the loop.
  - Community demo (practitioner series, small n). Manufacturing / maintenance. https://zenn.dev/jodycraft/articles/jev-1-16-48-remeasure
- **Newsweek op-ed: decision models clear routine insurance claims (Suraj Srinivasan, HBS, and Arun Subramaniyan, Articul8 CEO, Dec 22, 2026)**: The authors say that in "our tests on about 2,000 cases with known answers", a decision model handled every case alone with errors under 5%. A leading chatbot handled 92% at about 160 times the cost. They also say a decision model sorted 100,000 news articles in 40 s for $0.50, versus over 30 minutes and $37.58 for a chatbot at "about the same accuracy". The op-ed names no model, data or method. One author runs the vendor of Bivia.
  - Vendor claim (unsourced test; co-author is the vendor's CEO). Insurance claims. https://www.newsweek.com/why-ai-chatbots-arent-paying-off-for-businesses-12848416
- **Pentalink to resell Articul8's Bivia in Korea (Digital Daily and DailySecu, Dec 28, 2026)**: The pitch is that the LLM generates and reasons while Bivia handles classification, tool choice and result checks, giving reasons and confidence and passing unclear cases to a person. Claims: 10,000 decisions in 15 s (about 667 a second), replacing "60–70% of existing LLM use cases", $0.042 per 1M input tokens with no output charge, and 50+ languages. Articul8 also released "Bivia Bits" for spreadsheets and developer tools. No customer is named.
  - Vendor claim (distribution news). Enterprise IT (Korea). https://m.ddaily.co.kr/page/view/2026122809422932108, https://www.dailysecu.com/news/articleView.html?idxno=210550
- **Demos and thin items (Dec 27–28, 2026)**:
  - AI Contest Radar (Korea): keyword rules, then Jev double-checks borderline listings each morning. Of 690 kept, Jev removed 19 (2.8%) and recategorised 170 (25%). Judging all 3.7K listings cost about $0.11, at 2 s p50 per request. No accuracy check.
  - Juspay NeuroLink: a `decide` inference type ("next") beside generate and stream, plus XOR, Juspay's Apache-2.0 open-weights decision model (text; `xor-omni` for image and audio). No outcomes yet.
  - Mirsad (Aosus Arabic open-source community): Matrix and Telegram spam bot using Perplexity Decider through the OpenRouter Decisions API, enforcing at spam ≥ 0.9 for newcomers only, with moderator reactions logged as labels. No figures.
  - PORT Inc. "AI Action Day" recap: one engineer ranked 10 development requests by "can AI finish this alone?" with a decision model; the delegable ones came out on top at about 1/150 of a frontier model's cost and under 1 s. Another engineer concluded Jev wasn't needed for their task.
  - Eden AI blog: one billing ticket routed by Jev (318 ms, $0.015 per 1,000) vs DeepSeek V4.1 Flash (868 ms, $0.0055) and Flash with reasoning (2,064 ms, $0.038).
  - sgr-judge-bench (recorded Sep 20): Jev 1.13 110/120 TabFact claims vs GPT-5.6 Luna 102, DeepSeek Flash 100 and GPT-5.6 Terra 112, at $0.093 vs $0.17–3.40 per 1,000.
  - Community demos / product news / vendor explainer. https://github.com/Sweet-Butters/korea-ai-contest-tracker, https://github.com/juspay/neurolink, https://github.com/aosus/mirsad, https://zenn.dev/port_inc/articles/dd90fc873d0ba4, https://www.edenai.co/post/ultra-cheap-decision-models-sub-cent-ai-calls, https://github.com/slavadubrov/sgr-judge-bench

Suggested for "Checked and left out":
- **Computerworld "Decision models: the AI model family that doesn't overthink" (Dec 22)**: secondary coverage. Its facts (Jack & Jill, Google's YouTube and Shopping uses, Nemotron) are already in the catalog. It adds a Gartner caution: start with bounded, low-risk workflows.
- **Google ADK for Java 2.0 `ClassifierNode` (Dec 16)**: a framework feature backed by an LLM classifier, not a decision model.
- **LexisNexis Risk Solutions, AI-agent detection for insurers (Dec 7)**: "decision model" here means a risk-rules engine.
- **DiLab Shtrih negation test (dev.to, Dec 28)**: an in-house 265K-parameter classifier, not a decision model.
- **arXiv 2612.38463 (AWS and HSBC, skill lock-in)**: no decision model.
- **koji0705 Jev RAG tutorials (Qiita Jev Advent Calendar, Nov 8–30)**: tutorials with no results.

### Added 2026-12-29

- **Blue-Decide-2B: a decision model vs a generative fine-tune for warehouse CCTV checklists (KGraph AI Solutions, Bangalore; arXiv 2612.44581, Dec 28, 2026)**: The data is the company's own 1,036 warehouse events (5,958 human-verified yes/no judgements). One pass over the frames and up to 10 questions returns one probability per question. On validation it caught 162 vs 136 of 211 positives (AUROC 0.937 vs 0.905), but on 120 held-out events (515 judgements) AUROC was 0.827 vs 0.819 and 0.793 vs 0.818, with every interval including zero. Answer time was 0.166 s vs 0.592 s, at 2.1× the throughput. The conclusion is that deciding is cheaper, not more accurate. No LLM is coupled.
  - Published case (company research on its own data; deployment not stated). Logistics / warehousing. https://arxiv.org/abs/2612.44581
- **Edge camera alerts: a cloud LLM compiles site rules once, and a 9B decision model on a Jetson AGX Xavier handles alert types added later as one sentence (Ahmed Berat Özer, Ankara University; GitHub, Dec 29, 2026)**: The model is OpenChoice v2 Compact 9B on llama.cpp, with criteria pre-registered and tested on public datasets. A decision took 0.90 s (down from 6.64 s). One sentence that names no object caught 80 of 99 wheeled events. LLM-written rules cut false alerts to 8.6 vs 19.5 min/h (ShanghaiTech) and 14.1 vs 56.0 (Avenue). Negatives: the combined design failed its pre-registered test, rules beat the decision model on known types (76 vs 58 of 81), and an embedding model was better for plain objects.
  - Independent result (student project, public data). Security / video monitoring. https://github.com/ahmedberatAI/triage-with-decision-model
- **Decision models as link scorers in a low-resource-language web crawler (Dinzinger, Ghosh Dastidar, Granitzer; arXiv 2612.43458, Dec 27, 2026)**: On GlotCrawl-60 replays over 40 languages, Jev found 1.38× the target pages of a breadth-first crawler and Perplexity Decider 1.34×, but a cheap self-learning scorer reached 1.33×. Most of the gain is a head start early in the crawl, and each extra page from Jev costs about $0.002. No LLM is coupled.
  - Independent result (academic, real web data). Web data / search. https://arxiv.org/abs/2612.43458
- **Formatting API results the way a person would lifts a decision-model hallucination check on LLM agent replies from 84% to 97–99% (kofoworola, GitHub jev-format-study, Dec 27, 2026)**: The test set is 1,300 cases with a pre-registered plan. For Jev 1.16, raw JSON scored 84.0%, readable dates and money 97.4%, and all six properties 98.6% at half the length (43% cheaper per call). Gemini Decision 2 went from 90.9% to 97.0%, Nemotron 3.5 Decision 8B from 79.9% to 88.5%, and GPT-6 Luna Decisions from 74.3% to 84.2%. A GPT-6.2 Sol judge scored 96.0% vs Jev's 84.5% on raw JSON, but with the best format the gap closes (98.5% vs 97.5%), and the judge costs about 90× as much. The API data is mocked, one error is planted per draft, and one author checked the labels.
  - Independent result (community study, synthetic data). Customer support / SaaS agents. https://github.com/kofoworola/jev-format-study
- **BoxCheck: Gemini Decision 2 screens detection boxes, then GPT-6.1 Terra re-checks the boxes it passed (kashinari, Zenn, Dec 29, 2026)**: On 320 VisVerify-Bench boxes (160 bad), Decision 2 alone was 73.4% correct and caught 101 of 160 for $0.043. The Decision 2 → Terra cascade reached 77.2% (18 missed) for $0.204, vs 78.1% for Terra on everything at $0.27. That is about 24% cheaper for 3 fewer correct answers, with people reviewing 197 boxes instead of 127.
  - Community demo. Data labelling / annotation QA. https://zenn.dev/kashinari/articles/b5bb69a4cbf0df
- **adk-go-decision-gate: Gemini 4 Hydrogen proposes merges, Gemini Decision 2 answers four questions, and Go rules allow, confirm or deny (bazarum, GitHub, Dec 24–26, 2026)**: On 50 real agent commits, strict wording allowed 0 of 11 clean small changes. Simple wording allowed 3 of 11 but let 2 of 12 known-defect commits through. Separation against the original briefs was 0.75 vs a 0.80 target. The author's verdict: "asks a person almost every time".
  - Community demo (negative result, real commits). Developer tools / coding agents. https://github.com/bazarum/adk-go-decision-gate
- **The Cost of Autonomy for AI Agents with Hidden Errors (Saluja, Aghazadeh, Pishro-Nik; arXiv 2612.45280, Dec 28, 2026)**: With drifting error rates, agents need ongoing random audits and a minimum harm budget. On real Jev and Kev9B decisions, a fixed 0.9 threshold broke the budget in over 90% of runs once tasks got harder, and the proposed rule kept that under 5%.
  - Independent result (theory plus experiment; abstract only). Cross-industry (payments, bookings). https://arxiv.org/abs/2612.45280
- **Arxiv and benchmark items, Dec 17–28, 2026**:
  - Hate Detection Suite (arXiv 2612.45229, Dec 28): 7,892 antisemitism posts from 19 platforms, with prompts tuned for generators and decision models. Its "best classifier" is 20% better than frontier models at under 5% of the cost. The abstract doesn't say what kind of model that classifier is, and the author sells the API.
  - Learned Relevance Eviction with Jev scores (arXiv 2612.42192, Dec 25): complete evidence sets returned rose from 32 to 57 of 1,522. Simpler length controls do better, and answer accuracy was not measured.
  - soderlind/copilot-vs-jev (Dec 28): Jev 1.16, Microsoft-Decision-1.1 and GPT-6 Luna Decisions tie on 60 synthetic items (95–96%). Jev p50 was 171 ms vs 231 ms and 317 ms, and the Copilot preview was rate-limited on 7–13% of requests.
  - Aleinikov blog (Dec 17/19): Gemini Decision 2 vs Decision 1 on 600 EN/DE intents. Accuracy was flat, but the 0.99 cutoff routed 3.3% of traffic vs 45.8%, and a planted label was followed 4% vs 75% of the time.
  - Unverified / independent results / community benchmarks. https://arxiv.org/abs/2612.45229, https://arxiv.org/abs/2612.42192, https://github.com/soderlind/copilot-vs-jev, https://www.alekseialeinikov.com/en/blog/topics/ai/gemini-decision-2-vs-jev-price-tests-migration
- **Thin items (HN and GitHub, Dec 26–29, 2026)**:
  - dumplingmoney.com uses Jev to categorise household transactions and receipts (HN comment, no numbers).
  - A founder says an accounting harness built "using Mastra and JEV extensively" had "good traction and revenue" before the board shut the company down (HN comment).
  - aimilter is a Postfix/Sendmail spam milter around a local decision model, so far tested only with simulated mail.
  - decision-gate (threshold calibration tool), n8n + Gemini Decision 2 support-triage and lead-intake templates, and a local decision-model Gmail cleanup: no results.
  - Unverified / community demos. https://news.ycombinator.com/item?id=51082245, https://news.ycombinator.com/item?id=51087996, https://github.com/charlyrohart/aimilter, https://github.com/NafiGit/decision-gate, https://github.com/ansau555-svg/support-triage-router

Suggested for "Checked and left out":
- **S-blip-hub/recruitment-agent (Dec 27–29)**: an LLM (Qwen 2.5 7B) plus fixed rules on invented resumes, 106 of 120; no decision model.
- **Felix-Klavetoft/invoice-approval (Dec 28–29)**: Qwen3-4B reads invoices and rules decide; no decision model.
- **arXiv 2612.41507 Sindhi-Jev, 2612.44859 MedJev-U, 2612.41873 APUS-Reflex4-10M**: Jev-named or Jev-style heads, with no decision model working beside an LLM.
- **PandeyRahul llm-vs-jev-blog**: DeBERTa stand-ins, which the author says "are not Jev".
- **Procurement Mind (RTK, Estonia's state shared-services centre): Jev 1.13 races an LLM planner in a drafting workspace for small public purchases (Alvar Laigna, Medium, Sep 29, 2026)**: The LLM planner still routes every message and drafts the documents. Jev handles three narrow decisions: message routing (raced against the planner and taken only when confident), relevance of 12–16 retrieved passages, and the CPV code from an embedding shortlist of about 25. Routing takes ~0.8 s vs ~7.5 s (~2 US cents) for the planner. In the first week Jev made 60 decisions with 0 errors and 0 timeouts, all for under 1 US cent, and 11/11 confident routing decisions agreed with the planner. The sample is partly the team's own test traffic, and short Estonian replies stay on the slow path.
  - Published case (public-sector proof of concept, early live use, small n). Public sector / procurement. https://medium.com/@alvarlaigna/system-one-next-to-the-llm-first-week-in-a-procurement-assistant-6689fe112a24
- **every, Inc. (Healthca app) jev-qa: Jev picks each next action for exploratory iOS QA and Claude Code reads the findings (every Tech Blog, Oct 15, 2026)**: Jev takes 0.33 s per step, about 10% of step time. In 2 minutes of free exploration Jev made 40–50 actions vs 15 for Claude acting directly (~7 s each). Cost was about ¥0.01 per step and ¥0.8–0.9 per 4-minute run. Fixed scripts still win on known flows (Claude script 19.5 s vs Jev ~33 s after tuning). The tool nearly tapped a web paywall's purchase button that loaded late.
  - Published case (company tech blog, intern project, test environment, no defect denominators). Consumer apps / QA. https://tech.every.tv/entry/2026/10/15/125805
- **Wisam ul Haque: Jev 1.14 vs Claude Opus 4.7 (no thinking) on 2,872 routing decisions each (Medium, Dec 14, 2026)**: Fictional SaaS desk with 4 routes and 784 human-checked rows. Accuracy tied (on 380 items, 3 vs 2 unique wins), both had 0% injection obedience, and both had a 9.8% per-call error rate on rule-boundary items. Cost was $0.10 vs $39.74 (about 400x); Jev was ~7x faster, and Claude's p99 was 13 s vs under 1 s for Jev. An escalate-below-threshold hybrid (τ 0.50–0.99) never beat Jev alone.
  - Independent result (synthetic, single author). Customer support routing. https://medium.com/@wisamulhaque/decision-model-vs-llm-who-makes-better-routing-decisions-f4dcc9897ecc
- **MakeUseOf: Laya vs ChatGPT 6 Luna on email, spending, junk-file and Windows-log chores (Shaheer Khan, Dec 28, 2026)**: The tasks were 1,000 emails, 34 transactions, 240 files and 50 log entries. Laya took 3 min / 5 s / 15 s / 3 s vs 10 min / 55 s / 1.5 min / 1 min for ChatGPT. Accuracy on small spot checks: 97.5% vs 76%. The file calls freed 2.4 GB, and the log check found a GPU-driver fault. ChatGPT is only a comparator.
  - Community demo (consumer press, tiny samples). Personal productivity. https://www.makeuseof.com/stop-wasting-chatgpt-on-these-jobs-because-laya-tiny-local-ai-does-them-better/
- **AFM-Jev: a Jev-style local decision engine on Apple Foundation Models beside an assistant for Austrian banking workflows (Alexander Klinsky, Medium, Sep 23, 2026)**: It classifies requests, chooses the required tools, and reviews possible personal-data detections conservatively, under GDPR and EU AI Act design constraints. It was compared with Jev, Semif, Kev and Laya on 52 synthetic, mostly German cases (figures in charts only). One variant improved known cases 20/24 → 22/24 but transfer cases only 42/48 → 43/48 at +14% latency, so it was not adopted.
  - Community demo (open source; not a certified banking product). Banking. https://medium.com/@alexander.klinsky/afm-jev-a-local-decision-engine-for-resource-constrained-banking-workflows-306bb38ac011
- **Raj Kundalia: employee expense approval on Jev's noul, choice and score with policy in code (Medium + GitHub, Dec 19, 2026)**: 15 synthetic scenarios, 42 Jev calls, 14 claims: 7 eligible, 5 restricted, 1 needs info, 1 to human review. The author says these are not accuracy figures. No LLM in the loop.
  - Community demo. HR / expenses. https://medium.com/@rajkundalia/not-every-ai-task-needs-a-generative-model-what-i-learned-building-with-jev-4b3c351b85b8
- **n8n templates not yet catalogued (Sep 20 – Dec 7, 2026)**:
  - #24439: Jev feedback and bug triage with masked text and Telegram alerts.
  - #22372: Jev intent and negativity triage for Telegram shop messages, with OpenAI answering product questions.
  - #22480: HR/L&D survey-comment triage.
  - #22836 / #21674 / #20558: Jev-scored news digests with OpenAI or You.com.
  - #22099: notes dedup with Gemini and Jev.
  - #20135: HubSpot pipeline hygiene with human approval.
  - #20737 / #20894: lead qualifying and routing via "beatapi (JEV)".
  - #19769: Gmail labelling.
  - #20266: economics lesson with TypeSafe and OpenAI.
  - #21184: Clocked (rezolve.ai) Extract and Decide ticket routing.
  - Community demos (templates, no outcomes). https://n8n.io/workflows/24439, https://n8n.io/workflows/22372, https://n8n.io/workflows/22480
- **madewithjev builds from October not yet catalogued (Oct 9–15, 2026)**:
  - Grep (AJ Asver): frontier models research and Jev makes the final call against customer criteria, with a threshold sending low-confidence cases to a human.
  - Openlayer jevals: evals and guardrails as one Jev request per trace.
  - TrueFoundry client follow-up agent (Akshay Pachaar): "as accurate as Opus at 150x lower decision cost".
  - MediaPipe Decision Maker test (Natzir): 75% alone vs 92% for Jev.
  - Smaller builds and model news: jevgate, pi-skimmer, Smart Find, brojev, SeleniumBase CAPTCHA detection, BeelineBench, ProbabilityBench, THX-01, Standard One SH, Applied Compute AC2.
  - Vendor claims / community demos. https://madewithjev.com/builds/grep-decision-outputs, https://madewithjev.com/builds/jevals, https://madewithjev.com/builds/jev-in-trueforge-agent-harness, https://madewithjev.com/builds/mediapipe-decision-maker-test
- **StartLux-Decision (27B open) vs GPT-6.3 Astra at spotting 18 hand-marked "suspicious actions" in a public interview video (GeekPark, Dec 28, 2026)**: 4 Hz real-time vs under 1 Hz; combined detection/precision 80% vs under 70%. Promotional framing; no data published.
  - Unverified. Video analysis. https://www.geekpark.net/news/376042

### Added 2026-12-30

- **Tick photo triage: Cloudflare Clef 2 checks twice, then Claude Opus 5.6 on doubtful photos (Hugues Clouâtre, Field CTO at 3Pillar Global; clouatre.ca Dec 28, updated Dec 30; GitHub, Zenodo DOI)**: The two models ran together. A photo is cleared as "not blacklegged" only when two Clef 2 checks agree; doubtful photos go to Opus and the rest to a person. In a pre-registered test on 700 new iNaturalist photos, the route wrongly cleared 0 of 400 blacklegged ticks and cleared 278 of 300 dog ticks, against 0 and 283 for Opus on every photo, at 44% of the cost ($3.41 vs $7.83 per 1,000). Opus saw 181 of 700 photos. Clef 2 alone cleared 227–244. An earlier two-stage route failed its safety limit. Independent result; public health triage. https://clouatre.ca/posts/tick-photo-triage/ , https://github.com/clouatre-labs/tick-triage-exhibit
- **context-mail-gateway: pre-delivery compliance check on outbound email in Exchange Online (karpikpl; GitHub, Dec 29)**: Microsoft-Decision-1.1 on Azure AI Foundry answers typed questions (e.g. implied guarantee, off-label use), and code returns, holds or sends each email. It was compared side by side with GPT-6 Luna (Decisions API, and chat with structured output) on 60-email synthetic pharma and broker-dealer test sets (22 risky each). The decision model missed 0 of 22 risky emails and held 5 of 38 (pharma) and 9 of 38 (finance) safe ones, at about 105 ms and $0.02–0.03 per 1,000. The chat LLM held 2 and 1 of 38 safe ones and missed 1 risky finance email, at 2–2.8 s and $0.15–0.23 per 1,000. A keyword list missed 18 and 14 of 22. Community demo (AI-written data); regulated pharma and financial services. https://github.com/karpikpl/context-mail-gateway
- **jev-context-compactor: Jev selects the context a Qwen3.5-27B reader sees (Vajraaaang; GitHub, Dec 23–29)**: The two models ran together. On 200 LongBench 2WikiMultihopQA questions with the same reader, F1 went from 62.74 (Jev off) to 72.18 (95% CI +4.80 to +14.27), with 11.2% fewer reader tokens. As a reranker, nDCG@10 rose 17.7–19.4% on three BEIR sets. Pre-registered, Holm-corrected; $0.96 in Jev fees. Independent result (community); agent context / RAG. https://github.com/Vajraaaang/jev-context-compactor
- **Insurance-claims agent tested by three decision-model judges (kat, Zenn, Dec 30)**: The two models ran together. A Strands Agents agent (DeepSeek V3.2) handles claims in 100 simulated conversations with a MiniMax customer. Strands Decider, Gemini Decision 2 and Jev judge whether each reply says the payment is complete, and code checks the tool log. Rule-breaking payments were 14 of 100 before a tool fix and 0 after. All three judges caught the one false "paid" reply among 690. Accuracy on 77 labelled hard replies with the final criteria: 90%, 96% and 95%. Sending the 7% of replies with any judge below 0.5 confidence to a person covered all 17 misreads. Cost was about $0.03–0.04 for 690 replies. There is no LLM-judge comparison. Community demo; insurance. https://zenn.dev/kat/articles/af1067fbf8f136
- **SPOF-Bench (Zidan Zhu; arXiv 2612.46406, Dec 29)**: 10 tool-calling LLMs vs 11 decision models, side by side, on simulated fourth-party vendor risk (64 paired worlds). Perplexity Decider V1.2 matched Qwen4-Max's wealth (+$385.7k vs +$386.3k) at $0.37 total API cost, 138× below the top LLM (Gemini 4 Neon, +$525.3k). Jev 1.13 lost money, and a Bayesian filter beat 9 of 11 decision models. Independent result (synthetic); enterprise risk. https://arxiv.org/abs/2612.46406
- **"A Second Look at System One: What Reranking Benchmarks Miss" (Iannelli, Ai; arXiv 2612.45640, Dec 28)**: A dedicated 8B reranker beat the decision model Kev on all 10 collections. Kev surfaces about 1.7× more unjudged passages, and LLM-judge panels closed 51–58% of the gap. Asking Decider for "needed" rather than "relevant" evidence raised MuSiQue complete-chain recall from 58.7% to 73.2%. Independent result; retrieval. https://arxiv.org/abs/2612.45640
- **jev-format-study, now on arXiv (Kofoworola David-Okesola; arXiv 2612.46346, Dec 29)**: An update to the known repo. Human-readable dates and amounts add +13.8 points to Jev's hallucination check (95% CI 11.7–16.0), and +14.8 on unseen apps. That is 97.5% vs 98.5% for an LLM judge on 200 cases (not significant), at about 1/90 the cost. Independent result (mocked data). https://arxiv.org/abs/2612.46346
- **decision-model-experiments: NFL fourth downs and poker (jcatanza; GitHub, Dec 30)**: A fine-tuned Qwen3.5-4B, scoring each action, was compared side by side with untrained LLMs. On 651 held-out 2025 plays it gave up 0.177–0.194 win-probability points per play, less than heuristic rules or the coaches. On 3,300 poker decisions it led Gemma 4 26B by 4.2 points and Qwen3.5 397B by 12.5, and tied Opus 5.5 on 500. It rarely bets when checking is free (at most 6% vs the solver's 28%). Community demo; sports analytics. https://github.com/jcatanza/decision-model-experiments
- **mantrap: malware scanner and Claude Code guard with optional Jev (cagataycode; GitHub, Dec 30)**: With Jev on, it caught 509 of 600 malicious npm packages, 600 of 659 hidden-instruction pages and 303 of 352 risky agent actions, with 0.6–3% false alarms. There is no Jev-off or LLM comparison. Community demo; developer security. https://github.com/cagataycode/mantrap
- **Ghariza: an open 1.7B "instinct layer" for tool, skill, safety and model picks (M0-AR; GitHub, listed Dec 30)**: 19 wins and 4 losses vs OAra-Instinct-1.7B on 13 public suites, e.g. tool pick 93.2% vs 77.0% and hidden-attack blocking 98.8% vs 70.5%. No LLM-alone comparison. Community demo. https://github.com/M0-AR/ghariza
- **Thinking Fast About Claims: System One models vs small LLMs for fact-checking (lucasfrag; GitHub, listed Dec 29–30, creation date unchecked)**: Side by side on 13,516 claims across five datasets. Jev scored 84.6/84.4 accuracy/macro-F1 on FEVER vs 83.2/82.9 for GPT-5-mini, and OpenJev-27B scored 85.4 on AVeriTeC. Community benchmark; fact-checking. https://github.com/lucasfrag/fact-checking-system-one
- **Jason Bedford, "Two Words to Flip a Router: White-Box Attacks on Decision Models" (jbed.net, Dec 28)**: Adversarial attacks on OpenJev and what it costs to defend one. It is a security analysis, not a coupling case. https://www.jbed.net/blog/2026-12-28-two-words-to-flip-a-router/
- **Checked and left out (r1230-a)**:
  - jev-codex (ng-pool, Qiita, Dec 30): no numbers.
  - simpang (no results yet).
  - TypeSafeAI/jev-harness: a community org, with mock values.
  - Show HN "ReAct alternative with decision models" (no numbers).
  - automation-engine-casestudy, cabin-command, invoice-review, Candidatehub and ResolvOS: no decision model.
  - Shopify Engineering "open models into task experts": post-trained LLMs, not decision models.
- **nocall.ai, Jev beside the call LLM for "move to next topic?" (nocall Inc.; PR TIMES, Oct 2, 2026; found Dec 30)**: before the change, one generative LLM both judged topic advance and wrote the reply. Now Jev makes the advance call in parallel and a prepared reply plays at once. 20 calls per method (40 topic transitions each), synthetic audio, server-side timing: median 1.01 s → 0.43 s (−58%), p90 1.48 s → 0.47 s. Within-topic LLM replies were unchanged (1.38 s vs 1.34 s). No accuracy figure; pre-production. **Published case (own test); together, compared against LLM alone.** https://prtimes.jp/main/html/rd/p/000000037.000076585.html
- **Andrea Sozzo hotel-review aspects (Medium, Dec 30)**: 1,983 Booking.com reviews, 9 aspects × 5 labels. On 945 validation labels, agreement with GPT-6 Astra (the reference) / F1 / cost per 1,000 reviews: Snowflake Decision 86.88% / 0.9147 / $0.099; Qwen3 Next 87.30% / 0.9201 / $0.546; Gemini Decision 2 91.43% / 0.9446 / $0.294; Claude Sonnet 5.5 93.97% / 0.9606 / $11.07. A fallback from Snowflake Decision to Gemini Decision 2 below p = 0.50 sent 45.7% of reviews and gained a net +5 of 945; rejected. Full run: 17,847 labels, $0.196. **Independent result; side by side (decision-model cascade, no LLM in the pipeline).** https://medium.com/@andrea.sozzo/home-alone-2-1-983-reviews-and-20-cents-in-inference-costs-22bc9bb26d19 ; https://github.com/andreasozzo/hotel-review-benchmark
- **Musubi Multimodal System One Model and three detectors (EIN Presswire, Dec 29)**: 20 simultaneous moderation rules correct on 97% of posts, against Claude Haiku 5.5 at 95% and Gemini Decision 2 at 84%; claims millions of daily requests. No denominators or named customer. **Vendor claim; side by side.** https://www.einpresswire.com/article/965531296/musubi-releases-ai-models-that-set-a-new-standard-for-detecting-ai-fakes-and-nuanced-abuse
- **QueryPie AI QEV data-leak detection model (PR TIMES, Oct 19, 2026)**: a Gemma 4-based decision model tested on 3,167 internal JA/EN/KO documents. It found 1,277 of 1,281 confidential documents (99.69%, F2 98.98%); the JEV API missed 46. No LLM. **Vendor claim.** https://prtimes.com/main/html/rd/p/000000008.000166345.html
- **Gota, "jevを業務を入れるまでにやること" (what to do before putting Jev into business use; Speaker Deck, Oct 4, 2026)**: 10 decision types measured by coverage at a 95% accuracy target. Harmful post, agent-start and issue type: 89–100%. Issue priority and bug-vs-spec: 1–19%. Cost under 1/20 of Claude Haiku 4.5 on 4 Japanese tasks. **Community result; side by side.** https://speakerdeck.com/gotalab555/jev-o-gyoumu-o-ireru-madeni-yaru-koto
- **Lightup "その場フロー" (live workflow diagrams during meetings) and Jev adoption support (PR TIMES, Sep 21, 2026)**: meeting audio is turned into workflow diagrams; Jev and LLMs are chained over several stages to limit hallucinations. No numbers. **Vendor claim; together.** https://prtimes.com/main/html/rd/p/000000395.000042366.html
- **SendSignal pre-post backlash check (Yakaze Tech Studio; PR TIMES, Sep 24, 2026)**: Jev scores 20 criteria × 4 levels in about 1 s. The company claims up to 200× faster and under 1/400 the cost of a generative model, with no denominators. **Vendor claim; side by side.** https://prtimes.jp/main/html/rd/p/000000012.000132397.html
- **RAYVEN WorkLens AI × Jev alpha (PR TIMES, Sep 30, 2026)**: a PC work assistant that suggests taking over repeated tasks and warns before sending to unusual recipients. No numbers. **Vendor claim.** https://prtimes.jp/main/html/rd/p/000000020.000162360.html
- **Megazone Cloud named Korean master distributor for Articul8's decision model (Bivia; 비비아 in the article) (동행일보, Dec 8, 2026)**: the same "LLM generates, decision model routes and approves" pitch as Pentalink (Dec 28). No numbers. **Vendor claim.** https://www.dhilbo.co.kr/news/articleView.html?idxno=2653

### Added 2026-12-31

- **QuRepair: Jev diagnoses, GPT-4o repairs quantum programs (Slim, Hamieh, Kotaich, Ghosn, Chehimi, Mohanna; American University of Beirut; arXiv 2612.47351, Dec 29)**:
  - The two models ran together. Jev 1.13 turns linter, API and quantum-rule evidence into a typed diagnosis, and GPT-4o repairs the program from it.
  - On the same 608 jobs, Jev as diagnoser repaired 62.83% (382) at $37.57 and 35.9 s per instance. GPT-4o as diagnoser repaired 58.88% at $83.94 and 110.9 s. With no diagnosis stage, 60.86% at $41.56 and 47.6 s.
  - The gain over no diagnosis is not significant (p = 0.285). The overall result is 62.83% vs 47.04% for the best prior method.
  - Independent result (academic); developer tools. https://arxiv.org/abs/2612.47351
- **Selective Answer Replacement (Smail, Baali; CMU; arXiv 2612.48651, Dec 30)**:
  - The two models ran together. A frozen small LLM gives a greedy answer and a sampled one, and Jev scores both. The sample replaces the greedy answer only when Jev scores it higher.
  - ARC-Challenge (1,069 questions) and CommonsenseQA (1,221) on Granite 1B and 3B: +2.05 to +5.02 points. GSM8K (1,319) on Granite, Phi and Qwen: +1.74 to +6.90 points. All significant.
  - Clef and an OpenAI decision model also beat greedy. A stricter Jev margin cut harmful swaps from 50 to 6, with accuracy at 70.44% → 70.38%.
  - Independent result (academic). https://arxiv.org/abs/2612.48651, https://github.com/OVRLab/jev-guided-decoding
- **Duzz click layer for QA automation (Ben Ohayon, Duzz AI, Tel Aviv; blog and GitHub, Dec 31)**:
  - A decision model clicks by scoring screen columns and rows, zooms when unsure, and flags uncertain clicks for a reasoning VLM. The company says about 80% of actions in its real QA runs are simple clicks.
  - On 5 GUI-grounding benchmarks (13,054 targets per model), gemini-decision-2 averaged 85.1% and beat the prior #1 (27B–72B VLMs) on all five, at $1.37 per 1,000 clicks. Jev 1.16 scored 77.4% at $0.34 and 0.64 s; d1.3-ultra 75.7%; Perplexity Decider 66.0%.
  - The confident 80% of clicks were right 87.3% of the time, and the flagged 20% only 47.9%. The VLM escalation was not measured.
  - Published case (own benchmark, auditable traces); side by side; QA and computer use. https://duzz.ai/blog/cheap-fast-calibrated-clicking-with-decision-models, https://github.com/duzz-ai/grounding-decision-cascade
- **StreamDecision: streaming video decision models under an LLM planner (Yifei Li et al.; arXiv 2612.49003, Dec 30)**:
  - The two models ran together. An 8B or 27B planner turns a proactive request into closed questions and rules, and a 2B–35B decision model answers them on every frame from a shared cache.
  - With planner, workload and GPU fixed, it beats polling the same planner by 5.9 points. It raised JoyAI-VL-Interaction on InteractionBench from 31.8 to 50.2, and a 2B decision model with an 8B planner scored 48.0.
  - Independent result (academic, the authors' own models); video assistants. https://arxiv.org/abs/2612.49003
- **InstinctBench (Natural Intelligence; GitHub Dec 27, natural.inc leaderboard)**:
  - Side by side on 19,783 items covering 495 decision kinds in 20 sectors. Jev 1.16 one-step: 78.2% (77.6–78.8), 73 ms, $0.012 per 1,000. GPT-6 Luna without reasoning: 73.5%, 573 ms. Claude Haiku 5.5 without thinking: 70.1%. Models that reason first: 84.6–89.1%.
  - Usable at 5% error: 56% vs 0% for the non-decision LLMs. Jev 1.16 does best in finance (86%) and worst in healthcare (68%).
  - The page promotes Jev's introductory price. Community benchmark (third party, unreviewed). https://github.com/naturalintell/instinctbench, https://natural.inc/instinctbench/leaderboard/
- **Insurance chat agent answer cache (Krishna Tiwari, Nepal; dev.to and his blog, Dec 31)**:
  - The two models ran together. The RAG LLM answers, then Jev labels the question general, contextual or dynamic. Only general answers at p ≥ 0.80 are cached in Redis.
  - On 50 hand-written EN, Nepali and Romanised-Nepali questions, 15 of 19 general answers were cached and 0 of 31 contextual or dynamic ones (only 5 of 19 at 0.90). The threshold was tuned on the same set.
  - The cache itself is untested, with no speed or cost figures. Community demo (PoC for an unnamed insurer); insurance customer service. https://dev.to/krishnacyber/not-every-ai-agent-question-needs-a-fresh-llm-answer-38il
- **zeroday Rust security scanner (M4TTH3; GitHub, Dec 28)**:
  - The two models ran together. Static rules flag places, Jev answers yes/no to clear false alarms, and the user's AI coding agent reviews the rest.
  - On 15 projects (3.9M lines), 740 places were flagged and 327 were asked about. Jev cleared 494 reports, leaving 235 places, with 2,418 requests for 28.4¢. Agents read 178 of the 235 and 56 were worth a look. 14 of 15 known bugs were found.
  - There is no run without Jev to check what the cleared places missed. Community demo; developer security. https://github.com/M4TTH3/zeroday
- **Applicant ranking with Jev and DeepSeek (Angelica, Zuhri, Roestam, Arief; GitHub Dec 30; ICCCE 2027 paper)**:
  - DeepSeek writes skill rubrics from job postings, and Jev and DeepSeek each label every skill in 100 synthetic CVs.
  - The two agree on 80.5% of labels, with ranking Spearman about 0.77. Self-repeat rates: Jev 99.0%, DeepSeek 97.5%.
  - Consistency only, not hiring quality. Independent result (academic, synthetic); HR. https://github.com/jessieangelicauni/jev-deepseek-applicant-ranking
- **Kedaruya reception desk (NAE; Zenn, Dec 31)**:
  - A live character-chat site replaced LLM-written replies with gemini-decision-2. One call scores about 7 choice axes plus scores and yes/no questions, and code picks a scripted line, behind canned buttons and a KV cache.
  - The only figure is infrastructure cost near zero, within free tiers. Community, in production; the decision model replaces the LLM. https://zenn.dev/naenotenet/articles/4e9fa95ec11878
- **ChoiceBreak (Choi, Hwang, Lee; arXiv 2612.47668, Dec 30)**:
  - A word-by-word jailbreak of five vendors' decision models reached 64.0–93.5% attack success on HarmBench.
  - GPT-6 Luna Decisions was jailbroken on 64.0% of questions vs at most 12.0% for existing jailbreaks on Luna Chat.
  - Security analysis, not a coupling case. https://arxiv.org/abs/2612.47668
- **RestoreJev (W2GenAI-Lab; GitHub Dec 30)**:
  - A Qwen3.5-9B LoRA read as a one-pass decision model picks among 23 image-restoration tools plus STOP.
  - On 48 images it took 2.06 s per image vs 123.45 s for the LLM-planned 4KAgent and 30.96 s for AgenticIR.
  - The decision model replaces the LLM planner. Independent result (academic, unreviewed). https://github.com/W2GenAI-Lab/RestoreJev
- **Jev vs small LLMs at chess (StealthTensor; GitHub Dec 28)**:
  - Judged by Stockfish, Jev blundered on 9.0% of moves vs 14.3–23.1% for four 1.7–4B LLMs.
  - A one-night custom model later beat Jev 12–0.
  - Community demo; side by side. https://github.com/StealthTensor/jev-vs-slm
- **pi-roam-triage (seed-swap; GitHub Dec 30)**:
  - Jev 1.16 and DeepSeek V4.1 Flash judge each finished agent turn in parallel. GLM-5.3 breaks ties, and unknowns go to a human.
  - In use in one household since Dec 24. No published numbers. Community demo; together. https://github.com/seed-swap/pi-roam-triage
- **homelab-agent (joonsoome; GitHub Dec 29)**: Nemotron Decision routes coding tasks to model profiles. It claims 3.3× (DeepSeek) and 15× (Qwen) faster simple edits, with no denominators. Community demo. https://github.com/joonsoome/homelab-agent
- **offensive-name-filter (josefaidt; GitHub Dec 29)**: Jev alone scores user-chosen names, at 83 ms median and 164 ms p95 over 60 names. No accuracy figure. Community demo. https://github.com/josefaidt/offensive-name-filter
- **Checked and left out (r1231-a)**:
  - arXiv 2612.48057 (DMN ontology, not typed decision models).
  - SingVL-S1 (model release).
  - DriveSys², GameLoop and GG Agents (other senses of "System 1" or "decision model").
  - Cynthia Wang's Gemini Decisions API tutorial (dev.to, no case).
  - changelog-bot v1.0 (Jev as an experimental "WHY engine", no numbers).
  - codefashiondev's Qiita posts (no numbers; they link to jevtypesafeai.com, not TypeSafe).
  - nomhiro's 2026 retrospective (no new numbers).
  - AI Builders Day reports (NTT East talk already used).
  - VEDA, SillyTavern-NGB-Jev, csharp-clef-unicode-xss-lab, system-one-tool-search, jev-csv and pyramid (no results or no LLM comparison).
- **Accounts-payable audit: four System 1 models vs five hosted LLMs (Amit Dingare, Medium, Dec 31)**: The models were compared side by side on synthetic invoices, CORD receipts, DocILE real invoices and RVL-CDIP pages, with dev and test splits kept apart, failures counted as wrong and 95% bootstrap intervals. JEV-9B (distilled from Jev 1.13) answered all 150 discount and all 150 duplicate-pair questions correctly (calibration error 0.03/0.01). It missed all 22 arithmetic-error invoices, at confidence 0.51–0.74. Untrained Laya fell below the majority-class guess. No System 1 extractor reached 98% auto-accept precision. gpt-6-luna got every header field right on 99% of clean invoices against 95% for Clairic-flash. It matched the flagships at 1/40–1/70 of their cost ($0.23–$0.60 per 1,000 documents). On real scans, every model scored 0–15%. **Independent result; side by side; finance back office.** https://medium.com/@dingare/bechmarking-system-1-models-for-ap-audit-8cb8ad6b0216
- **Weave-8B ranks 3,931 FOMC speeches for $0.51 (keltokhy / @eltokh7; GitHub fedlock-weave, model released Dec 28; Digg Dec 29)**: An open 8B "System 1 relational model" replaces FedLock's TrueSkill LLM tournaments (61k–89k calls on Llama 3.3 70B, DeepSeek V3 and Gemini 2.0 Flash, $40–$130). It ran in 4.9 min on one B200. Measured against actual 6-month Fed Funds changes from 2000 to 2026, hike/cut AUC was 0.813 vs 0.795 / 0.769 / 0.811, and added R² +0.166 vs +0.135 / +0.089 / +0.083. Its ranking tracks the Llama tournament at ρ 0.975. **Community demo (the model maker's own test); side by side; economics/finance.** https://github.com/keltokhy/fedlock-weave ; https://digg.com/ai/nq3wrlrv
- **Arize AX decision-model eval judges (Arize blog, Jim Bennett and SallyAnn DeLucia, December 2026)**: The two models work together. A decision judge runs on every span, and failures and low-confidence answers go to an LLM judge or a person; one Jev call can carry up to 64 eval questions. Arize's September comparison: 1,000 judgments for $0.05 (Jev) vs $14.30 (Claude Opus 5), 141 ms vs over 3 s. Rewording a question swung ROC AUC (Kev 9B: 0.85 vs 0.54). No customer is named. **Vendor claim; together; LLM evals.** https://arize.com/blog/decision-models-cut-llm-evaluation-costs/
- **Security Boulevard, "The LLM Should Write the Machine, Not Be the Machine" (Dec 30)**: SOC opinion piece placing decision models between deterministic code and agents. It quotes Perplexity's own Guardian 1 Decider figure: about $217 to screen more than 250,000 internal agent sessions. The figure is secondhand; the source is still unopened. **Unverified; security.** https://securityboulevard.com/2026/12/the-llm-should-write-the-machine-not-be-the-machine-why-pure-agent-ai-socs-will-lose/
- **MetaDecision-31B-Rain, 2nd of 251 open-weight systems on JevBench (Sina Finance, Dec 31)**: From MetaTask AI Lab (元任务) and Tsinghua SEM. It scored 88.3, against 78.5 for Gemini Decision 1, 77.4 for Microsoft-Decision-1 and 73.5 for OpenAI Decisions (as of Dec 15). The lab says it is used internally to label training data; there are no deployment numbers. **Vendor claim; model news.** https://t.cj.sina.cn/articles/view/5506906732/1483cba6c00101df1j
- **Checked and left out (r1231-b)**:
  - AWS Support three-stage agent routing (arXiv 2612.45484 via a Korean Medium summary, Dec 30): a production LLM router with a reranker, no decision model.
  - Pipecat creator on Latent Space (Jev as a demo of a composite voice architecture; no numbers).
  - Laya creator profile (FlipItMoney, Dec 29).
  - Wenge AI "Decitron" press release (Dec 27; decision intelligence, no numbers).
  - Zoom Developer Blog Decisions API complaint-routing tutorial (Oct 20; no numbers).
  - JD Supra "Breaking the AI Review Loop" (unreadable).
  - Google Developers supply-chain and eval-metrics posts (sidebar mention only).
  - Linear Digressions (Nov 30) and HackerNoon "Using Jev in Production" (Paraform, Sep 29): explainers.
  - n8n: nothing newer than #24439.

### Added 2027-01-01

- **MinusPod podcast ad remover (ttlequals0; GitHub and minuspod.app docs, benchmark report Dec 23, page updated Dec 26; HN comments Dec 31)**:
  - Ad detection and verification can run on a System One decision model such as Jev. The boundary "ad reviewer" must be an LLM.
  - On HN, the developer runs Jev for two detection passes, with Qwen or Claude as the reviewer. A user runs Jev plus a DeepSeek Flash reviewer, for $3.30 in total over two months.
  - The 17-episode benchmark scores F0.5 against human-verified ad spans.
    - jev-latest: 0.788 (P 0.849, R 0.678) at $0.0047 per episode, p50 0.5 s.
    - claude-opus-5-6: 0.920 at $0.488.
    - gemini-decision-2 0.779, gpt-6-luna-decisions 0.752, liquid d1.3 0.749, pplx-decider-v1.2 0.748, clef-2 0.741, microsoft-decision-1.1 0.583.
  - A per-segment Jev variant was cross-validated at 0.914 held-out, at $0.0021 vs $0.0773 per episode for Haiku 4.5. The author: "competitive with Haiku at roughly 3% of the cost."
  - Independent result (community benchmark) plus a community demo of the two models together; media. https://minuspod.app/docs/benchmarks/llm/results/ https://minuspod.app/docs/benchmarks/jev/ https://github.com/ttlequals0/MinusPod
- **Bakuwaki.jp firefly-squid board moderation (unn00; Qiita, Jan 1)**:
  - There is no LLM. Code checks banned words first.
  - Jev scores abuse into three bands: block, hold for the admin, or show.
  - For prank reports, Jev only labels posts ("they're here" or "none here") and replies (whether they deny the post). Code adds up the crowd's denials, reports and downvotes before attaching a warning.
  - On 497 labelled items:
    - abuse: 32 of 34 caught, 1 false positive;
    - denials: 25 of 26, 0 false positives;
    - "none here": 58 of 61, 0 false positives;
    - "they're here": 20 of 21, 5 false positives.
  - Speed and cost: 0.17 s per item and about $0.50 per 10,000.
  - Published case (solo production site); decision model alone; community moderation. https://qiita.com/unn00/items/a4419b2c0d4c2367b769
- **Pathfinder, Probe and Captain agent setup (meccha__eeyan / minoru365; Qiita, Jan 1)**:
  - Gemini Decision 2, with Jev as fallback, makes small calls for Claude, Codex and agy agents: search-method hints, model choice, task difficulty and screenshot checks.
  - The screenshot check was kept.
  - Per-turn suggestions were dropped because none was acted on.
  - "Done"-claim checks were dropped because all 5 flags were false positives.
  - Hints appeared in 18 of 269 exchanges, with no effect measured.
  - Community demo; honest negative. https://qiita.com/meccha__eeyan/items/4ddc289148051a1dac7b
- **CBRNE safeguards on Nemotron 3.5 Super VL (Ghosh et al.; arXiv 2612.49577, Dec 31)**:
  - In a simulated monitoring cascade, a covariance activation probe beats linear probes and Jev as the request monitor, at about 19.2x lower cost and 7.3x lower latency.
  - Policy tokens raise compliance 15.3 pp to 76.0%.
  - Independent result (academic, vendor-affiliated); Jev loses. https://arxiv.org/abs/2612.49577
- **SingGuard-RSI (Yi et al.; arXiv 2612.49854, Dec 31)**:
  - A 4B "policy-adaptive decision model" checks an LLM agent's trajectory against each applicable safety policy in parallel.
  - Macro Unsafe F1 is 79.58% (7 agent benchmarks) and 86.60% (5 content benchmarks), at a P50 of 182 ms per policy.
  - Independent result (academic, benchmarks only). https://arxiv.org/abs/2612.49854
- **RED memory framework (Lin and Zhang; arXiv 2612.51072, Dec 31)**:
  - Decision models are compared with rerankers and SetR prompting in the "Decide" stage before a frontier reader LLM.
  - RED-Compose cuts SimpleMem's reader cost by 56% on 997 LoCoMo questions.
  - The decision model's own share is unclear. Independent result (academic). https://arxiv.org/abs/2612.51072
- **Jev mech arena (atx-xxb; GitHub, Dec 31)**:
  - Jev Lite times a shield in a Unity shooter, cutting the penalty 66.4% on 12,000 simulated states.
  - A 10-metre rule still won all 12 live duels.
  - No LLM. Community demo. https://github.com/atx-xxb/jev-mech-arena
- **TripS1, "Landing Decision Models in Online Travel Service" (TripS1-Team; GitHub, Dec 31)**: a placeholder repo holding only its title. It may be a forthcoming travel-industry paper. **Unverified; watch.** https://github.com/TripS1-Team/TripS1
- **Checked and left out (r0101-a)**:
  - jevmail.fyi (HN, seven users, no numbers).
  - judge-core (cascade library behind ops-judge).
  - job-finder, pi-bash-approval, bot-harness, open-operator and askmydocs (no results).
  - Gemini hackathon repos: proofgate, undertow, billshield and sensepatch.
  - jev_vs_llm_comment_coding (no published agreement figures; recheck).
  - llm-vs-jev-blog (DeBERTa, not Jev).
  - decision-aware-call-skipping (vllm-sr d3 only, no LLM).
  - dev.to model-ladder and complaint router (no decision model).
  - Qiita apitory (about LLM judges).
  - Qiita Tadataka_Takahashi 2026 review (passing mention).
  - note.com kazu_t 2026 review (invented example), hotaruika_taku manga (book explainer) and tetsuji16 MOBIUS-1 Flash (model news).
  - arXiv 2612.44201, 2612.47203 and 2612.49525 (other senses of "decision model").
  - RestoreJev arXiv 2612.49100 (same as the GitHub item).
  - note.com search API (403; only hashtag feeds read).
- **MOBIUS-1 Flash, an open 9B decision model (vLLM Semantic Router team; Hugging Face card Dec 28; AI Weekly Dec 31; OpenTools Jan 1)**:
  - An Apache-2.0 Loop Transformer with 9 question types over text, images, video and PDFs, including Verify, which flags sentences a source does not support. It is served through vLLM-SR in front of LLMs.
  - Self-reported: 997 of 1,071 on Decision Bench (93.1%), vs 92.6% for Claude Sonnet 5 and 93.7% for GPT-6 Luna. Calibration error 0.02. FP8 and INT4 give the BF16 answer on 99 of 100 questions. 64 questions take 222 ms on one MI325X.
  - No named user. Vendor claim; model release. https://huggingface.co/vllm-sr/mobius-1-flash, https://opentools.ai/news/vllm-semantic-router-mobius-1-flash-9b-decision-model
- **n8n #26209, bank expenses with TypeSafe and Firefly III (melchior-c, Dec 23)**: TypeSafe picks a budget category for each Enable Banking debit, code overrides internal transfers, and the workflow backfills Firefly III. No LLM step and no numbers. Community demo; personal finance. https://n8n.io/workflows/26209
- **Sumi Raj, client visit notes tagged with Jev (Medium, Dec 15)**:
  - One Jev Choice over 8 theme buckets per note, behind a FastAPI upload. Notes under about 0.5 confidence go to a person.
  - About 650 input and 100 output tokens per call, and about 6–8 s for 85 rows at 6-wide concurrency. Dummy data and illustrative counts; an LLM was argued against, not measured.
  - Community demo; internal reporting. https://medium.com/@sumraj.m16/how-we-used-typesafes-system-one-model-to-turn-free-text-visit-summaries-into-structured-sortable-6cf94e54ea28
- **TechJuice retelling of a "NO1ennn" agent-cost guide (undated, about Sep–Oct 2026)**: 1,018 papers classified for $0.08 and 500 emails triaged for 3.5¢. It also says "one customer reduced agent cost per completion by 87% while cutting wall-clock latency in half". The customer is unnamed and the primary guide was not found. Unverified. https://www.techjuice.pk/ai-agents-jev-decision-model-costs-frontier-model-bloat/
- **Huxiu, EchoVault (Dec 29)**: a writer's local knowledge base over about 10M characters of past articles, using embeddings, hybrid retrieval and a decision model. The body could not be loaded. Unverified. https://www.huxiu.com/article/4917906.html
- **Checked and left out (r0101-b)**:
  - Medium explainers: eroltak (Dec 25), omerkaragulmez (Dec 21), matthew_9189, skyicpxt, marie_97452 and the levelup, plainenglish and aimonks posts.
  - rzesh's year-end LLM lessons (no decision models).
  - Google's 2026 and December recaps and Jetstream (Gemini Decision 2 re-announced), and GitHub's top posts of 2026.
  - The TypeSafe blog and OpenAI customer stories (nothing new beyond Jev 1.16, Exa Decisions and Ollive).
  - The AIMultiple use-case list, updated Dec 29 (no new named deployment).
  - BigGo on the Datadog breach (not the Decisions API), Coinpaper on Alibaba (Qoder) and Digg on Nemotron 3.5 (known).

### Added 2027-01-02

- **Texas crash narratives: methods paper with an LLM benchmark (Rafe and Das, Texas State University; arXiv 2609.24052, Sep 21, 2026; backfill)**:
  - Jev answers a gated screen and then a 27-question typed schema per police narrative. Two frontier LLMs were run on the same records.
  - Jev screened 499,500 narratives and coded 195,857.
  - Against 2,416 blinded human judgments, Jev's F1 is 0.908. One frontier LLM gains 0.059; the other is indistinguishable.
  - Recalibration cuts calibration error 3.3x. Coded-field agreement understates fidelity by a median 0.26 kappa.
  - The calibrated variables add 10,747 injury and fatal crashes a year to nine causal factors.
  - This paper is the basis for the pregnancy-crash item (2610.00213).
  - Independent result (academic, real public-sector data). Public sector / transport safety. https://arxiv.org/abs/2609.24052
- **AIPR expense-claim review (jmorenobl; GitHub, created Dec 13, pushed Jan 2, 2027)**:
  - Scripts check the hard rules. Nemotron 3.5 Decision 8B judges the judgment rules. Claude Haiku writes only the two messages.
  - Rival: Haiku following a prose SOP.
  - Long claims, 30 cases × 5 runs:
    - 90.0% fully correct vs 95.3% (intervals overlap); Sonnet with the SOP scores 100%.
    - Clean claims escalated: 0/45 vs 5/45.
    - Same outcome in all repeats: 30/30 vs 26/30.
    - $0.0045 vs $0.0084 per review, and 5.5 s vs 24.7 s.
  - Short claims: 96.7% vs 98.7%. With the older d3 decision model, short claims scored 84%.
  - Script-generated claims; both labellers are Claude models (95/95 agreement).
  - Community demo (synthetic). Finance ops / HR expenses. https://github.com/jmorenobl/aipr
- **Tsumugi build loop: Jev scores Claude's design choices (kamonabe1927; note.com, Dec 28, 2026)**:
  - Two Jev scores ride along with each choice Claude makes in an autonomous language-development loop.
  - Shadow phase, 79 decisions:
    - 6 flagged: 0 overturned, 5 false alarms, 1 open.
    - 73 unflagged: 2 overturned, or 0 or 4 depending on the definition.
    - A 0.9 threshold catches both, but flags 73 of 75.
  - In the loop to Dec 28: 373 decisions, 34 flagged, 1 changed after rereading.
  - The flag stays as a cue for what to reread, not a predictor.
  - Community demo (personal production, real decisions); honest negative. Software development / agent governance. https://note.com/kamonabe1927/n/n650bad4b0e4f
- **Korean public-document tables (ttyon/doc-agents; GitHub, Dec 7, 2026)**:
  - 78 real test tables. Small VLM, then rules and pplx-decider, then a 27B VLM on failure: TEDS 0.983 at 19.6 s. 27B alone scores 0.980 at 32.3 s.
  - The decider changed 1 of 78 tables over the rules alone (AUROC 0.96 on broken output, which the rules also catch).
  - Document QA on 32 questions: Claude Opus 5.5 scores 0.969, against 0.719 and 0.875 for the local 27B.
  - Independent result (community, real documents); negative for the decision model. Public sector (Korea). https://github.com/ttyon/doc-agents
- **Split-attack detection in agent swarms (tms7331 / Thomas Redfern; Apart Swarm Alignment Hackathon, Nov 6–8, 2026; AIAF LA hub 4th place)**:
  - Jev 1.14 labels each tool call (about 248,000 calls, $12). A flow graph picks agent groups, and a GPT-6.1 Sol monitor reads the top 3.
  - The monitor alone over the raw log: 1/8 at 543 agents. With the pipeline: 80/80 judgments, 0/80 false alarms, up to 4,803 agents.
  - Labelling costs 5–85¢ per fleet.
  - Scripted agents, one mechanism.
  - Community demo (hackathon, synthetic). Security / AI oversight. https://github.com/tms7331/apart-research-sprint-swarmgraph
- **RAG claim verification cascade (Do Rosario and Atef; arXiv 2610.20634, Sep 30, 2026; backfill)**:
  - 495 LLM-AggreFact claims. Jev trails GPT Astra by 0.56 points at 187x lower cost.
  - Jev admits 23.2% of unsupported claims vs 14.1% for Astra.
  - The cascade reaches 74.10 at $2.92 per 1,000 vs 73.83 at $8.93, but random escalation does as well.
  - Independent result (human labels). RAG / content QA. https://arxiv.org/abs/2610.20634
- **Rubric judges: decision models vs flash LLMs (Rao and Callison-Burch; arXiv 2609.29769, Sep 24, 2026; backfill)**:
  - Jev and Perplexity Decider, on 9 human-judged panels.
  - The LLM judges cost 16–357x more. The decision models trail significantly in at most 6 of 27 comparisons.
  - Over 85% of LLM verdicts repeat the decision models' most confident errors. Cascades gain at most 2.7 points.
  - Independent result (academic). AI evaluation. https://arxiv.org/abs/2609.29769
- **Foyer personal inbox (Federico Lucca; arXiv 2610.32955, v1 Nov 12, v4 corrected; backfill)**:
  - 231 real Italian and English emails, 11 systems.
  - The stored production labels score 28%, and logistic regression 0.77 on type. A hosted decision model ties it on every field.
  - Missed emails that needed action: 18% for the classifier vs 4% for the best generative model. A cost-chosen threshold gives 10%, tied with the hosted decision model.
  - Independent result (single user). Email / productivity. https://arxiv.org/abs/2610.32955
- **Clinical AI judges (Gershon et al.; arXiv 2610.28826, Oct 20, 2026; backfill)**:
  - 118 pediatric answers: Jev's AC2 of 0.50 matches or beats 7 of 12 LLM judges (Opus 5.5 0.49, GPT-6 0.38).
  - HealthBench Professional: 91% agreement with the reference judge.
  - The frontier judges cost 73–294x more. Side by side.
  - Independent result. Healthcare evaluation. https://arxiv.org/abs/2610.28826
- **office-judge, Traditional Chinese office text (KJLavender; GitHub, pushed Jan 1, 2027)**:
  - The chain: rules, then Kev-4B or Jev, then Claude, then a person.
  - On 100 held-out messages: 0 of 56 leaks missed, accuracy 0.93, and 42% of sentences needed the LLM.
  - Kev-4B has AUC 0.98, but its 0.5 cut-off missed 42% of leaks. Rewording the question sent every sentence to the LLM.
  - LLM-written data and labels. Same author as ops-judge.
  - Community demo (synthetic). DLP / office ops. https://github.com/KJLavender/office-judge
- **Support knowledge base, Jev layers ablated (Yazs-17/classin-kb-qa; GitHub, Dec 16–17, 2026)**:
  - 95 questions on a fictional KB.
  - The LLM pipeline scores 84.2%. Adding Jev gating, then a post-check, then routing gives 80.0%, 73.7% and 66.3%; false refusals reach 37%.
  - Jev alone, with no LLM, scores 72.6%.
  - Community demo; negative. Customer support. https://github.com/Yazs-17/classin-kb-qa
- **Shopper Steps (Vin Busquet; GitHub, Dec 31, 2026)**:
  - 9 decision models (Baseten, Clef family, Nemotron Decision) read 292 real OPeRA shopping sessions to predict a later buying click.
  - Score out of 100: 57.8 vs 56.4 between two text formats, pre-registered, so can't tell. A small no-AI table scores 57.6.
  - 27,090 calls for $0.87.
  - Independent result (real retail data); negative; no LLM. Retail. https://github.com/computationalcore/shopper-steps
- **JASCO adaptive Jev cascades (Liu et al.; arXiv 2612.06384, Dec 3, 2026)**:
  - Error stays below a 5% target at 83.5–94.2% coverage on PPE, RM-Bench and RewardBench 2, with no pre-deployment calibration data.
  - This resolves the "JASCO paper not found" watch item.
  - Independent result (benchmarks). AI evaluation. https://arxiv.org/abs/2612.06384
- **OpenRouter market share after three months (yukio__takagi; note.com, Dec 23, 2026)**:
  - Jev's share of requests is 13.0% (Dec 19), 2nd since Nov 1 behind DeepSeek v4.1-flash (21.2%). Perplexity's decision models hold 3.0%.
  - Jev's share of visible decision-model requests fell from 99% to 81%.
  - Among other makers, only Perplexity remains in any use-case top 10.
  - Market data, not a case. https://note.com/yukio__takagi/n/n476f0f56accd
- **Smaller community items**:
  - MedJev, open local model on MIMIC-IV (arXiv 2610.36006): mortality AUROC 0.926 vs XGBoost 0.902, ED triage 0.745 vs 0.809; no LLM coupling.
  - Gemini Decision 1 → 2 threshold trap (Aleinikov, dev.to Dec 17): on 600 MASSIVE intents, accuracy ties at 85–87%, but a 0.99 cut-off passes 45.8% of requests on Decision 1 and 3.3% on Decision 2.
  - jev-detect-ai: flags 15/16 bare LLM emails vs 3/68 human emails.
  - hn-for-3-dollars: 60,473 HN comments for $2.00; no accuracy check.
  - basura-vision, waste bins from video: recyclable F1 Jev 92%, d3 91%, YOLO 54%.
  - Viva Recall: an LLM writes checks and Jev marks; 10/10 paraphrases credited on 60 labelled answers.
  - Thread Police Slack bot: Jev, no numbers.
  - Flide, inference engine: 10,000 emails × 8 questions in 28 s on one H200; project claim.
  - systemone-pathfinder v0.11.0: 45% of RAG chunks were mojibake before the gate.
  - Community demos. https://arxiv.org/abs/2610.36006 https://dev.to/aleksei_aleinikov/gemini-decision-2-vs-jev-price-speed-and-the-099-threshold-trap-1lnc https://github.com/RickTorresJr/jev-detect-ai https://github.com/efekamak/hn-for-3-dollars https://github.com/sipelepis/basura-vision https://github.com/jacquescogal/viva-recall https://github.com/seanparkross/slack-thread-police https://github.com/OmniJev/Flide https://zenn.dev/fumofumo3/articles/a65950f329f895
- **Checked and left out (r0102-a)**:
  - HN: ReasonBoard and Microsoft FreeHand (other senses), preme.dev, the Paseo fork and the Laya photo comment.
  - dev.to: the Decision Index post, Model Watch, onepoint explainer, copyleftdev hunch, the Clef 2 pricing note, zhanglei 4B and CATACODE.
  - Zenn: syki (no numbers) and yieldspace Kiri (infrastructure).
  - Qiita: babyllm NaN, the codefashiondev explainer, koji0705 RAG tutorials, tari3210 and year-end recaps.
  - note.com explainers: bright_wasp9493, ndsystems_jp, daijobu_ax, nokori_hanashi, lovely_zebra2726, noptium, tdn_nngn555 and ai_authentic01.
  - GitHub: ApTMaLt "SRE-Jev" (a homemade linear model, not a decision model), Layer-20 (architecture test), and SDK, plugin and game repos.
  - arXiv Dec 29–31 robot "System 1" and "decide" hits.
  - jev-lab.com returns HTTP 502. madewithjev.com has no new builds.
  - About 285 uncatalogued arXiv IDs from the awesome lists are still unread. The scored list is kept in r0102/raw/arxiv/backlog_scored.txt.
- **kirja bookkeeping: expense-account suggestion with a Ballot Jev 0.5B fine-tune (kirjanpito on Hugging Face, Jan 1)**:
  - kirja is open-source Finnish bookkeeping software that runs on the user's own computer. The decision model scores every account in the chart of accounts, and a person checks each suggestion. No LLM is coupled.
  - On 99 held-out sellers (public-sector purchases):
    - right account: FunctionGemma 68, Ballot Jev 74 (FP32 and INT8), Gemma-4-E2B fine-tune 80;
    - Ballot Jev's top three held the right account for 96 of 99;
    - at ≥95% confidence, Ballot Jev was right on 40 of 41 picks and Gemma on 42 of 42.
  - On 260 purchases: FP32 194 right, INT8 191 right. INT8 uses 75% less disk and runs at 463 vs 926 ms per purchase on CPU.
  - Community demo (accounting); the generative fine-tune won on top-1. https://huggingface.co/kirjanpito/kirja-ballot-jev-0.5B
- **NTT West, customer-email flow for B2B sales (NTT WEST Engineers' Blog, Dec 16)**:
  - Jev gives P(needs a human response). At ≥0.5 a Bedrock LLM (AgentCore, Strands Agents) drafts three replies from human-confirmed requirement documents only. An employee approves in Teams, and Cedar policies block unapproved sends.
  - Dummy data and one scenario: Jev scored 51% against the 0.5 threshold. There is no labelled data, so no accuracy figure.
  - Community demo (company PoC; telecom, sales). https://engineers.ntt-west.co.jp/entry/2026/12/16/093000
- **CaseJudge-Decision-4B, Chinese criminal-case screening (amberhan12 on Hugging Face and ModelScope, v0.9.0 preview, Dec 30)**:
  - A LoRA on Sage-Decision-1.5-4B scores risk level (3 classes) and crime category (17 classes). It runs on CPU as a GGUF.
  - Planned stage 1 of a pipeline: P(normal) ≥0.95 is a candidate to pass; everything else goes to a 35B generative CaseJudge LLM that writes evidence and reasons; then human review.
  - On 800 mixed items, accuracy 0.841 → 0.888 and miss rate 0.130 → 0.098, while false alarms rose 0.058 → 0.081. On 500 sealed items, 0.882 accuracy and 0.061 miss rate.
  - The cascade is not yet run (shadow run planned). Community demo; public safety and legal. https://huggingface.co/amberhan12/CaseJudge-Decision-4B
- **Sebastian Raschka, "The State of LLMs 2026" (Ahead of AI, Dec 31)**:
  - Chapter 4, "The return of text classifiers as decision models", calls Jev "a ChatGPT moment for classification" and explains choice-head scoring (GLiDE).
  - His own use: Jev flags expense emails for his bookkeeping, 561 requests for "less than 3 cents".
  - He relays that OpenAI's Nikunj Handa said, on Latent Space, that the first Decisions API used GPT-6 Luna weights.
  - Independent commentary; personal use. https://magazine.sebastianraschka.com/p/the-state-of-llms-2026
- **Nemotron-3.5-Decision-8B-PayDispute, card disputes and chargebacks (quartzap1 on Hugging Face, Jan 1)**:
  - Six coupled typed decisions (Reg E / Reg Z regime, reason code, provisional credit, CE 3.0 defence, liability tier, route) on CFPB-grounded plus synthetic cases. Labels come from a rule engine.
  - On 200 test cases (1,200 decisions): QLoRA 94.0% (76.0% of cases fully right) at 5.2 s p50; BGE-Large probe 92.5% (79.0%) at 7.2 ms; base model 78.3%; Liquid d1-3B 63.2%; Gemma-3-1B generating JSON 50.0%.
  - No LLM coupling. Community demo; fintech. https://huggingface.co/quartzap1/Nemotron-3.5-Decision-8B-PayDispute
- **Asoba nehanda-decision-v2, a sufficiency gate for research agents (Hugging Face, about Dec 28)**:
  - Qwen3.5-0.8B with a pointer head answers four yes/no questions on an agent's state. It is the System-1 gate in Asoba's explore → implement loop (KEV `/v1/systemone`).
  - 96.8% on 60,000 automatically labelled rows, but only 74 of 150 (49.3%) agreement on a frozen human-verification set.
  - Community demo; honest caveat. https://huggingface.co/asoba/nehanda-decision-v2
- **Cloudflare Radar 2026 Year in Review (Dec 16)**: jev, gpt-6-luna and deepseek-v4-flash each passed 1M AI Gateway requests within two days of launch. jev reached the weekly top five within five weeks. Vendor platform data (adoption only). https://blog.cloudflare.com/radar-2026-year-in-review/
- **LingDT-Decision-Fast-1.1 (Ant Ling / antdigital-ai; Hugging Face Dec 31; remio Jan 1–2)**: an open multi-select decision model ("all that apply" or none) on Ling 3.0 Tiny, released with the ZeroToN benchmark. It is billed as the first model for OpenRouter Decisions API's `multi_choice`. No customer. Vendor claim; model release. https://www.remio.ai/ja/articles/ant-ling-open-sources-lingdt-decision-fast-1-1 https://huggingface.co/antdigital-ai/LingDT-Decision-Fast-1.1
- **Starsg Tokreef gateway (EIN Presswire, Jan 1)**: rules, then a decision model judges the purpose of a request (anti-distillation) before the upstream LLM call. It reports fixing a truncation gap that let an instruction mid-document skip review. No numbers. Vendor claim. https://natlawreview.com/press-releases/safeguarding-llm-accounts-anti-distillation-and-burst-protection-tokreef
- **Reflex-RUA (Lin et al.; arXiv 2612.47935, Dec 30; remio Jan 1)**:
  - A lightweight VLM "fast judge" monitors robot execution and wakes the System-2 VLM only when needed.
  - On RoboDojo (simulation): Turbo 80.1% success with 86.9% lower API cost than RoboProbe; Flash 71.5% success with 69.7% lower cost than HexaShell.
  - The judge is not a named decision model. Independent result (academic). https://arxiv.org/abs/2612.47935
- **Ondřej Bláha, "I Tested Snowflake Decision: Opus-Level Accuracy at Under 1% of the Cost" (Snowflake Builders Blog on Medium, Dec 14)**: compared with Jev, Claude Haiku and AI_CLASSIFY, including the automation rate at 95% accuracy. The body returns 403 and the author feed is empty. **Unverified; read by hand.** https://medium.com/snowflake/i-tested-snowflake-decision-opus-level-accuracy-at-under-1-of-the-cost-a9931c36da4d
- **Checked and left out (r0102-b)**:
  - No decision model: Myntra query NER (DeBERTa), Vakilex legal deterministic checks (18 → 1 failed of 100), Mercedes-Benz of Lehigh Valley Baygrade video grading, HockeyStack cost-aware agents, Huawei Qingdao and Xiamen port agents, Cast agent placement, and AWS posts Dec 7–31.
  - Known or covered: Sozzo hotel reviews, Musubi, the AgentsPulse DECIBEL write-up, jina-decision-v1, Microsoft Command Line top 12, the Salesforce Dec 17 multi-agent post, the AWS AgentCore Evaluations tutorial, the Laya founder profile, and Parallel WebJev (sponsor blurb).
  - Explainers: GMO's 2026 post list, Cameron Wolfe on decision models, and Medium posts by Romin Irani, Yii Chen, Samir Jha, Anushka Shukla and Neeraj Chowdary.
  - Hugging Face cards: PIHC-Decision (toy), ztd-arbiter (unclear self-reported "production"), Prelude, Uzhi, KRong and zeppelin (releases).
  - Still unresolved: TripS1 (placeholder), Huxiu EchoVault (unreadable) and the NO1ennn guide (not found).
  - Not reached: LinkedIn, X, Reddit, Make.com, GeekNews, and the Hugging Face cards after the rate limit.

## Checked and left out

- Perplexity "Decider powers Pro Search": found only in secondary blogs; Perplexity's model card and docs don't say it.
- Radient + Inception Mercury (casestudies.com): about Mercury routing in general, undated; no Mercury Decide link confirmed.
- Liquid d1 "six real applications": public datasets and open-source app ports, with no customer named. It belongs as a vendor claim if wanted: "d1 matches or beats GPT-6.1 Sol on four of them. It costs 19x to 200x less" (https://www.liquid.ai/blog/d1-decision-model, runs 2026-10-05).
- Base Labs Elephant-1, AWS Strands Decider, Fastino GLiDE: no named users found.
- "Dext head of applied AI, seven cents per 1,000 changes": seen only in a search-engine summary; no source found.
- OpenAI using the Decisions API for its "Dots voice assistant": seen only in Artiverse (secondary); not confirmed.
- Composio Firewall: the docs page doesn't mention Jev.
- "SaaSNext 68.4% latency cut": the search tool itself flagged it as likely fabricated.

## Still to research (every run adds a row group)

Claims and underwriting, lending and credit, KYC and fraud, healthcare prior authorization and coding, legal intake and contract review, logistics exceptions, retail returns and catalog tagging, content moderation (e.g. Musubi, TechCrunch Oct 6), security alert triage, IT tickets, sales lead routing, procurement, HR and recruiting beyond Jack & Jill, and public sector casework. For each, search vendor and rival docs and customer pages (TypeSafe, OpenAI, Microsoft, Cloudflare, AWS, Fastino, Liquid, Base Labs, Inception), news, GitHub, community catalogs, n8n and Make, X, LinkedIn and YouTube.
