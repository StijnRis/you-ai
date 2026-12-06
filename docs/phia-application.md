# Philips Innovation Award 2027 (PHIA) application

Working copy of the answers for the PHIA application at
https://programs.kuanta.ai/phia (league: **Rough Diamond**). The form is the
source of truth; this file keeps the drafts and the facts behind them.

- Deadline: 6 December 2026, 23:59. Word limits are per field; counts are
  checked with `wc -w` on each answer.
- Positioning chosen: **personalized data for health and well-being**.
- Items marked **[FILL IN]** need a fact only the founder knows. Nothing in
  this file claims users, revenue or funding that do not exist.

## Facts the answers rely on

| Fact | Status |
| --- | --- |
| Started at Accel AI Innovate hackathon, Amsterdam, 23 Sep 2026 with Philip and Pelayo (first commit 25 Sep 2026) | true, per Stijn's CV file |
| Working prototype: Expo app (Android, iOS, web), on-device SQLite | true, see README |
| Sources: file exports (CSV/JSON/XML/ZIP, Google Fit, Samsung Health, Apple Health), live weather, GitHub, Google Calendar, Spotify, daily mood check-in | true |
| Correlation with lags, self-experiments, plain-language chat | true |
| Bring-your-own AI key, relayed through a stateless worker | true |
| External users / user testing | **none yet** |
| Funding | **none** |
| Revenue | **none** |
| KvK registration | **none** (hence Rough Diamond) |

## Market numbers used (checked 6 Dec 2026, third-party estimates)

- Global mHealth apps market, 2025: about USD 40-44 billion (Fortune Business
  Insights 40.65, Straits Research 40.14, Spherical Insights 41.32,
  Precedence 43.13, Polaris 43.66). Growth forecasts 12-15% CAGR to 2034/35.
  Sources: https://www.fortunebusinessinsights.com/mhealth-apps-market-102020,
  https://straitsresearch.com/report/mhealth-apps-market,
  https://www.precedenceresearch.com/mhealth-apps-market
- Wellness apps segment, 2025: USD 8.65 billion, 15.4% CAGR to 2035 (Emergen
  Research): https://www.emergenresearch.com/industry-report/wellness-apps-market
- Health & Fitness apps, 2025: 3.96 billion installs, in-app purchase revenue
  USD 4.5 billion, up 13% (Sensor Tower, as reported in the same search).
- Dutch sleep disturbance prevalence 32.1% (Epidemiology of Sleep and Sleep Disorders in The Netherlands, Sleep Medicine 2016): https://www.sciencedirect.com/science/article/abs/pii/S1389945716302362
- Estimates differ because each firm defines the market differently (medical
  apps in or out). Treat them as order of magnitude.

## Competitors (cross-source or not)

| Product | Combines sources? | Weakness for our positioning |
| --- | --- | --- |
| Apple Health / Google Fit / Samsung Health | Within their own ecosystem only | Tied to one vendor, little cross-metric explanation |
| Exist.io | Yes, the closest competitor; correlations across services | Cloud account, no plain-language Q&A, no guided experiments; about USD 6.99/month |
| Bearable | Partly (mood, symptoms, sleep, Apple Health sync) | Built around manual logging and chronic-illness tracking; cloud |
| Gyroscope | Yes, aggregates trackers | Pricing has varied widely (USD 13-39/month per comparison sites); cloud, dashboard-style |
| Welltory | Syncs Fitbit/Apple/Google data | Centred on HRV and stress, not open-ended cross-source questions |

Prices come from third-party comparison pages and may be out of date.

---

## 01 Profile

**One-liner (suggested):** YouAI finds out what is really behind your bad
sleep and low energy by combining the data you already track (sleep, activity,
mood, calendar, weather), and your health data stays on your phone unless you choose otherwise.

**Sector (suggested):** Health / Well-being (digital health). **Industry:**
Digital health and wellness software.

**Product types:** Software/App, AI/Machine learning model, Data/Analytics.

**Milestones to tick (true today):** Core business concept defined;
Prototype / MVP built. Do **not** tick first external users, company
registered, first client paid, funding.

**Prior participation:** hackathon origin; **[FILL IN]** whether that counts
and whether any other competition or accelerator was entered.

Still to fill in by the founder: city, country, team member details, website,
social channels, logo, consent boxes.

## 02 Innovation

### Problem description (max 500 words)

About a third of Dutch adults report sleep disturbance (32.1% in a Dutch
epidemiology review, Sleep Medicine 2016), and poor sleep and low energy are
what most people want to fix first. They also track a lot: a watch or phone for
sleep and steps, a calendar full of meetings, a mood note now and then, maybe
music or work data. But each of those lives in its own app, and each app only
sees its own slice. The questions people actually care about sit between the
slices: "Do I sleep worse after late meetings?", "Does a walk before noon lift
my mood?", "Is my low energy about sleep, weather or stress?"

Today that gap is filled by guesswork. The big platforms (Apple Health, Google
Fit, Samsung Health) show charts per metric, inside their own ecosystem. The
few tools that do combine sources are dashboards or correlation lists in the
cloud: they require an account, hand your most sensitive data to a third party,
and leave the user to interpret a table of coefficients. Very few turn a
pattern into something to try next, and fewer still tell you afterwards whether
the change worked.

This causes three concrete problems:

1. **Insight gap.** The data exists, but the connections between sleep, activity,
   mood and daily context are invisible to the person who owns the data.
2. **Trust gap.** Health and mood data is among the most sensitive personal
   data there is. Many people hold back from combining it in yet another cloud
   service, and under GDPR it is special-category data that carries real risk
   for the provider and the user.
3. **Action gap.** Even when a pattern is found, people do not know what to
   change, and they have no way to test a change on themselves reliably. So
   well-being advice stays generic ("sleep eight hours") instead of personal.

The founder lived this: tracking his own data in several apps and never
getting an answer out of it. The result is that millions of people collect health data and then do little
with it. Prevention and well-being only work when the advice fits the person.
Generic advice does not, and personal advice needs the person's own combined
data analysed in a way that is honest about uncertainty.

### Offered solution (max 500 words)

YouAI is a personal health-and-well-being analytics app for Android, iOS and
the web. We start with one problem: poor sleep and low energy. It brings the data a person already has into one timeline, finds the
patterns between sources, answers questions in plain language, and helps the
person test changes on themselves.

**1. One timeline from what you already have.** The user imports export files
(CSV, JSON, XML or ZIP, for example from Google Fit, Samsung Health or Apple
Health) or connects live sources: weather, Google Calendar, Spotify and GitHub.
A daily mood check-in provides the outcome that everything else is measured
against. Every source becomes the same kind of event, so a new metric is a row
of data, not a new feature.

**2. Unknown formats are handled once.** When a file has a shape the app has
never seen, a language model proposes a conversion mapping once. It is stored as
data, can be inspected and edited, and is reused for every similar file after
that. This removes the integration work that normally blocks cross-source
tools.

**3. Patterns that hold up.** YouAI lays every metric over every other metric,
including delays of up to a few days, and reports only relationships that are
statistically supported. It also says how many days of data stand behind a
claim and how sure it is.

**4. Ask in plain language.** "Do I sleep worse after late meetings?" is
answered with the user's own numbers, not generic advice.

**5. Self-experiments.** The user picks a goal. YouAI proposes an
evidence-backed change for a week or two, reminds the user to check in, and
afterwards evaluates what actually moved. Personal advice becomes personal
evidence.

**6. Privacy first, local by default.** All data lives in a database on the
user's device and no account is needed. Accounts and sync between devices are
planned for later, and will be strictly opt-in: privacy remains the default
and users choose if their data leaves the device. The only server component is a small stateless
relay for the things a phone cannot do alone (passing AI calls, finishing an
OAuth sign-in, fetching calendars for the web build). The AI runs with the
user's own key today, so the user chooses the provider and the data sent for
a question stays minimal.

A working prototype exists and runs on all three platforms. It has been built
from a hackathon start; it has not yet been tested with outside users, which is
the first thing we want to do next.

### USP (max 150 words, bullets)

- **Cross-source by default:** sleep, activity, mood, calendar, weather and
  more in one timeline, with lagged correlations, not one app's view.
- **Privacy first:** data stays on the device by default, no account needed.
  Later sync is opt-in, so health data is only ever in the cloud if the user
  chooses.
- **Any export works:** an AI figures out an unknown file format once, then
  remembers it, so users are not limited to a list of supported integrations.
- **Answers, not dashboards:** plain-language questions answered with the
  user's own numbers and an honest confidence level.
- **From insight to action:** guided self-experiments that check afterwards
  whether a change worked.
- **One codebase** for Android, iOS and web, so a small team ships everywhere.

### Scalability (max 250 words)

Yes. YouAI is software: it is built once and duplicated at almost zero marginal
cost, and nothing is customised per customer. Because analysis runs on the
user's device, our server load and storage cost per user stay close to zero,
and we hold no health database that needs to be scaled, secured or audited per
region.

The one real variable cost is AI usage (chat, experiment evaluation and
format conversion). That is why the AI is bring-your-own-key today, and why
the planned premium tier covers AI usage: users who want it pay for the
compute they use, so cost grows with revenue, not ahead of it. Conversions of
unknown file formats are cached as data, so each new format costs a model call
once, not once per user.

Geographically, the product has no local dependency. Imports work with the
export formats of global apps, weather is available worldwide, and the app is
language-model driven, so adding languages is mostly translation of the
interface. The main regional work is the legal side of health data, and local-
first processing makes that lighter than for cloud competitors. A single
Expo codebase serves Android, iOS and the web, so adding a platform or market
does not mean adding a team.

Partnerships can also scale distribution: an organisation (insurer, employer,
care provider or researcher) could offer YouAI to its members without ever
receiving their individual data.

## 03 Team

### Team overview (max 250 words)

YouAI is built by three classmates who did the same bachelor's and now do the same master's in Computer Science at TU Delft, and who compete in hackathons together:

- **Stijn Risseeuw**, leads the team and product. Master's Computer Science at
  TU Delft (cum laude bachelor's, top 2% of cohort), teaching assistant and
  research assistant, and software engineer who shipped a cloud product for a
  company. https://linkedin.com/in/stijn-risseeuw
- **Philip Lekkerkerker**, data. Strong in data science and machine learning.
  Master's Computer Science at TU Delft. **[FILL IN LinkedIn URL]**
- **Pelayo Fernández**, the human side: how people use the product and what
  makes it useful to them. Master's Computer Science at TU Delft. **[FILL IN LinkedIn URL]**

YouAI started at the Accel AI Innovate hackathon in Amsterdam in September
2026 (182 participants), where we built the first version and kept developing it
afterwards. Together and in pairs we have a track record in competitions:
2nd place at the Aiso x Prosus hackathon (out of 12 teams), 2nd place at the
ProRail Data Challenge (out of 9 finalist teams, built an anomaly early-warning
system on 500M+ sensor rows), 3rd place at the bunq hackathon (a calendar-linked
banking app), and 2nd place at CrowdApply (out of 6).
**[Confirm which of these Philip and Pelayo were part of.]**

We build full products fast and know the data side well. We work on YouAI next
to our studies.

### Core competencies (max 250 words, bullets)

Secured:
- **Leadership and product:** Stijn leads, with experience mentoring and
  teaching, running client meetings and shipping a production system.
- **Data and machine learning:** Philip, plus Stijn's coursework in machine
  learning, statistical learning and data mining. Anomaly detection and
  explainable models built in competitions.
- **Human side:** Pelayo focuses on how people experience the product, which
  matters for a product that asks people to change habits.
- **Full-stack engineering:** mobile, web, data pipeline and cloud relay in one
  working prototype, with automated tests and CI.
- **Privacy and security:** Stijn's master's includes security, cryptography
  and privacy-enhancing technologies, and we compete in security (CTF) events.
- **Speed of execution:** many hackathon builds, from idea to demo in a day.

Missing:
- Health and behaviour-change expertise (clinical or coaching credibility): our
  master's programmes are in data, AI and computer science, not health.
- Regulatory knowledge: GDPR for health data and where wellness ends and
  medical-device rules begin.
- Business and go-to-market experience, sales and partnerships.
- Formal user research: the product has not been tested with outside users yet.
- Time: all three work on this next to our studies.

## 04 Market

### Market analysis (max 500 words)

**Market size.** YouAI sits in digital health and wellness apps. Analyst
estimates put the global mHealth apps market at roughly USD 40-44 billion in
2025, growing 12-15% a year towards USD 110-170 billion by 2034-2035. The
narrower wellness apps segment is estimated at about USD 8.65 billion in 2025,
growing 15% a year. Health & Fitness apps were installed 3.96 billion times in
2025 and in-app purchase revenue grew 13% to USD 4.5 billion (Sensor Tower).
These come from different firms with different definitions, so they are an
order of magnitude only.

**Addressable part.** We do not address the whole mHealth market: most of it is
clinical, provider or medical software. Our serviceable market is people who
already track their health with a phone or wearable and want to understand it:
self-trackers, wearable owners, people managing stress, sleep or energy, and
people with long-term conditions who track symptoms. As an illustration, not a
forecast: if we reached 100,000 paying users at about EUR 50 a year, that
would be EUR 5 million in annual revenue, a small fraction of the wellness
apps segment. **[Replace with sourced numbers for the Netherlands/EU wearable
owner count if wanted.]**

**Geography.** We start in the Netherlands and the wider EU, where privacy is
a purchase reason and GDPR makes cloud health data heavy for providers. The
product itself has no geographic limit; North America is the largest market
by revenue in most reports and a later step.

**Competition.** There are many apps, but almost all see one slice of a
person's life:
- **Apple Health, Google Fit, Samsung Health:** free and everywhere, but
  limited to their own ecosystem and charts per metric.
- **Exist.io:** the closest competitor. It combines many services and finds
  correlations, at about USD 6.99 a month. It is cloud-based, needs an account,
  and does not offer plain-language questions or guided experiments.
- **Bearable:** strong for mood and symptom logging, especially chronic
  illness, but built around manual entry and cloud storage.
- **Gyroscope:** aggregates trackers into a dashboard; pricing has varied and
  the data is held in the cloud.
- **Welltory:** focused on HRV and stress, not open cross-source questions.

**Why now.** Three things changed: phones can now run serious analysis
locally; language models make it possible to read any export file and answer
questions in plain language; and the EU is tightening rules and expectations
around health data (GDPR today, the European Health Data Space next), which
makes cloud-free designs more attractive. Wearable data is also piling up
unused. A counter-risk is "orthosomnia", anxiety caused by sleep tracking
itself, so YouAI focuses on actions and experiments, not on scores.

**Our position.** The gap is not "another tracker". It is the combination of
three things nobody offers together: any data source, answers in plain
language with honest uncertainty, and on-device privacy. We acknowledge the market is
crowded and large platforms could copy features; our response is to be the
independent, privacy-first layer across ecosystems.

### Go-to-market strategy (max 300 words)

**What we sell.** A personal health analytics app, starting with sleep and
energy. The core is free: import, timeline, correlations and mood tracking,
all on device. Our lead revenue stream is a **consumer subscription** of
roughly EUR 5-7 a month (category norm: Exist and Bearable are about USD 7).
It includes premium features (deeper analyses, more live sources, guided
experiments, reports to share with a doctor or coach) and the AI compute, for
users who do not bring their own key. **[Decide the exact price after
testing.]**

Later, as an option once we have users: partnerships with employers, insurers,
care providers or research groups that want to offer personalised well-being
insight to their members without receiving individual data.

**Where and how.** The app is sold through the app stores and the web.
Distribution starts with communities that already care about their data:
quantified-self and wearable users, sleep and stress communities, and
people tracking symptoms. We will use content built on the app's own
findings, and partnerships with coaches, clinics and researchers who can
recommend it.

**Pricing logic.** Free tier to earn trust (data stays on the device by
default, so there is no cost to hold users), paid tier where we carry real cost (AI)
or deliver extra value. Partnerships are priced per seat or per programme.

**Next steps.** Test with a first group of users, measure whether they find a
pattern they act on, and learn what they would pay for before fixing prices.

### Customers (max 300 words)

**Who.** Our first customer is the adult with poor sleep or low energy who
already tracks something (a phone, a watch, a mood note) and wants to know what
is actually causing it, not another score. Second wave: people managing a long-term
condition or high stress who want evidence for conversations with a doctor or
coach. Third: organisations (employers, insurers, care providers, researchers)
that want to support well-being.

**Customer research.** Honest status: we have not yet run structured customer
research or tested the app with external users. The product was built from our
own need and from a review of competing apps. First step in this programme is
to interview and test with 15-25 target users and see whether the patterns
change their behaviour. Planned validation (dates are a proposal, **[adjust]**):
15 interviews and a first test group of 10 users in January 2027, success
measured as the share who run at least one self-experiment and report a change.
Pricing will be tested in the same group.

**Gaining customers.** Free entry with no account (accounts and sync come later, opt-in), so there is little friction
to try. Shareable findings (a user can show a pattern without exposing raw
data), communities of trackers, and referrals from coaches and clinics.

**Retaining customers.** A daily mood check-in builds a habit and a growing
personal dataset; the longer someone uses the app, the better the findings.
Experiments give a reason to come back at set moments, and results are about
the user's own life, which is hard to replace by switching apps. Because the
data lives on the device, we must also make export and backup easy so users
do not lose their history.

### Key risks (max 300 words)

1. **No validated demand yet.** Mitigation: user interviews and a test group
   first; do not build more before we see people act on insights.
2. **Retention.** Self-tracking apps are known for novelty drop-off.
   Mitigation: the daily check-in, experiments with a clear end and result,
   and weekly summaries.
3. **Crowded market and platform risk.** Apple, Google or Samsung could add
   cross-source insight, or a competitor could add AI. Mitigation: stay
   cross-ecosystem and privacy-first, which platforms struggle to be.
4. **Regulation.** Health data is special-category data under GDPR, and
   claims that sound medical can bring medical-device rules. Mitigation:
   local-first processing, no diagnosis or treatment claims, clear wording
   that findings are correlations, and legal advice before partnerships.
5. **Wrong or misleading insights.** Correlation is not causation, and AI
   answers can be wrong. Mitigation: report only statistically supported
   patterns, show data coverage and confidence, and tests on the statistics.
6. **Dependence on third-party formats and APIs.** Exports and APIs change.
   Mitigation: the format-recognition approach stores conversions as data, so
   a fix is a mapping, not an app release.
7. **AI cost and provider dependence.** Mitigation: bring-your-own-key today,
   usage-based premium tier, ability to switch provider.
8. **Limited capacity and expertise.** We are three students working next to our studies, with no health background. Mitigation: agree weekly hours, and find an advisor with a health
   background through the programme.

## 05 Financials (Rough Diamond)

### Funding secured (max 250 words)

No. YouAI has not received any funding. It has been built so far with the
our own time and no outside money. The current costs are close to zero:
the app runs on the user's device, and the cloud relay and website run on
low-cost serverless hosting. **[FILL IN any own savings or grants if you
want to mention them.]**

### Funding in progress or expected (max 250 words)

We are not raising a round at the moment and have no pre-money valuation.
Before raising we want to validate demand with real users and, if possible,
land a first partnership. The planned costs for the next phase are small:
user testing, legal advice on health-data rules, app-store fees and AI
usage. We expect to fund this ourselves and from non-dilutive sources
(for example innovation grants or the prize money of a programme like this
one). After validation we may look for a pre-seed round or a collaboration
with an organisation that wants to support the product.

## 06 Learning objectives (does not influence assessment)

### Programme goals (max 150 words)

We want to turn a working prototype into a validated business. Specifically:
feedback from experienced entrepreneurs on the business model, help to
test with the right first users, and introductions to health-sector partners
such as care providers, insurers or researchers who could pilot the product.
We also want practical guidance on privacy and health-data regulation, and
coaching on how to present the idea clearly. Finally, we hope to meet a
co-founder or advisor with health or behaviour-change expertise, which is the
biggest gap in the team today.

### Skills to develop (pick up to three)

1. Market research & customer validation
2. Business model development
3. Regulatory affairs, certification & compliance

(Alternative if the founder prefers: Go-to-market strategy.)

### Prior participation

Started at the Accel AI Innovate hackathon (Amsterdam, September 2026). We have
entered other hackathons and data challenges, but no incubator or accelerator.
**[Confirm.]**
