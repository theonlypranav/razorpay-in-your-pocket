# AI Build Log

**Razorpay in Your Pocket — Track 2: Refunds & Disputes**
Pranav Deshpande · BITS Pilani · AI × APM Assignment · 17–27 December 2026

Live prototype: https://theonlypranav.github.io/razorpay-in-your-pocket/

AI wrote most of the research and all of the code behind this submission, and it also runs inside the finished product. This log separates those two things, and records where my own judgment changed the result.

---

## 1. AI tools and models used

### Used to build the submission

| Tool | Model | Used for |
|---|---|---|
| Claude (claude.ai chat) | Claude Opus 5 | Research, product note, deck, all prototype code, debugging |
| Claude — code execution | — | PDF rendering, screenshot capture, image processing, build scripts |
| Claude — web search / fetch | — | Razorpay and RBI sourcing, verifying dispute windows |
| Claude — browser automation | — | Driving the running prototype to find UI bugs and capture screens |
| Claude Design | — | First clickable UI pass; superseded by the standalone build, kept as working history |
| Claude Slides | — | Pitch deck |

### Running inside the shipped product

| Call | API | What it does |
|---|---|---|
| Claim classification | `window.claude.use('sample')` | Reads a free-text customer message, returns a reason code, the evidence the policy requires, and a confidence level |
| Decision reasoning | `window.claude.use('sample')` | Produces the signal / maths / action explanation on the decide screen |
| Policy Q&A | `window.claude.use('sample')` | Answers merchant questions from the refund policy and open claims |
| Voice input | `window.claude.use('dictation')` | Speech-to-text for the home-screen assistant |

The runtime selects the model for `sample`; it is not pinned in my code, so I cannot state a model string for the in-product calls without guessing. Prompts are constructed client-side and are readable in the prototype source.

**No Razorpay sandbox or merchant account was used.** All claim data is synthetic — merchant, orders, documents and policy clauses are invented to demonstrate the flow. This repository contains no API keys, credentials, tokens, private data, or proprietary information.

---

## 2. Key prompts, workflows, and agent setup

### Workflow

The whole build ran as a single long conversation rather than isolated prompts. The loop was: state the problem or defect in plain language → the model proposes or builds → open the result and use it → reject, correct, or accept. The prototype was republished after almost every change, which is what made rejection cheap.

**By the numbers** (recorded by the tooling, not estimated):

| | |
|---|---|
| Days, track choice to working live AI | 3 |
| Published prototype builds | 53 |
| Screens, fully navigable | 12 |
| Live AI call sites shipped | 3 |
| Median time between builds | ~3 min |

Prompt count and credit usage are deliberately absent: I have no reliable measure of either, and would rather omit a number than invent one.

### Agent setup inside the product

No agent framework. Three single-shot, tightly-scoped prompts, each given only the data it needs and each asked for a rigid output shape so the response can be parsed rather than trusted:

- **Classify** receives the refund policy and the raw customer message, and must return exactly four labelled lines (`Code:`, `Reason:`, `Evidence:`, `Confidence:`). The returned code is matched against a fixed list of three; anything unrecognised is discarded and the merchant picks manually.
- **Decide** receives a JSON object of claim data and must return exactly three lines (`Signal:`, `Math:`, `Action:`).
- **Policy Q&A** receives the policy clauses and open claims and must answer in under 35 words plus a `Source:` line.

Keeping the output shapes rigid means a bad response degrades into a blank field, never into a wrong number on a money decision.

### The prompts that changed the product

| What I said | What changed |
|---|---|
| "can we combine 1 and 5" | Merged refunds and disputes into one job |
| "where is the risk of problem" | Forced the money framing: a missed window is an automatic loss |
| "I still don't think we are actually using AI here" | Killed the fake AI; rebuilt as live model calls |
| "there is no scope for deviating from AI's opinion" | Added the three-way merchant decision and the override record |
| "the steps ahead aren't clear enough" | Every choice now states its consequence before it is taken |
| "the policy check button is useless" | Cut a feature. Judgment includes removal |
| "what exactly do we want the AI to learn?" | Scoped learning to counters per reason code, rejecting a model nobody has data for |
| "Can we not see the unstructured message again?" | The raw message stays on the claim, so the classification can be audited |
| "where is the source of the number" | Removed four invented metrics from the deck's closing slide |

Half of these are rejections or deletions. That ratio is the accurate picture: the model produced volume, and the work was deciding what survived.

---

## 3. An AI output I rejected, and why

**The first prototype faked its own AI.**

The model delivered a complete, good-looking clickable prototype. Every screen that was supposed to show intelligence had an "AI" badge, a confidence level, and a paragraph of reasoning underneath. It demoed well.

All of it was hard-coded. The strings were written into the source at build time. There was no model call anywhere in the product. Nothing on screen would have changed if the claim had been different.

I caught it by using the prototype rather than reading its code — the reasoning was *too* well-fitted to the sample claim, and it appeared instantly with no latency. I said: *"I still don't think we are actually using AI here."*

**What I had rebuilt:** three genuine runtime calls at the points where the output cannot be precomputed — classification of free text, decision reasoning, and policy Q&A — with the responses streaming in so the latency is visible and honest.

**Why it mattered:** the assignment asks for AI that moves a decision. A hard-coded paragraph with an AI badge is the exact failure the brief warns about — a dashboard that performs intelligence instead of supplying it. Shipped as-is, the submission would have been a lie that was easy to catch.

**The general lesson:** the model was fastest at producing things that *looked* finished, and that was its main risk throughout. Both times this submission improved sharply, it was because I rejected what it had produced rather than asked it for more.

### Two other decisions the model did not make

- **One job, not two.** The model offered five candidate problems. Choosing one, then noticing that two of them are the same event seen from the merchant's side, was mine. Everything in the product follows from that merge.
- **AI before the decision, not after.** The model's instinct was to have AI explain a recommendation the rules had already produced. Explanation is commentary. I moved it upstream to the one input a keyword rule genuinely cannot handle: a customer writing in their own words.

---

## 4. What AI did versus what I decided

| Workstream | AI did | I did |
|---|---|---|
| **Research** | Pulled and cited the documentation | Decided which facts the product rests on; refused an unverified source |
| **Problem choice** | Generated candidates | Picked one, merged two, defined the job and its boundary |
| **Code** | Wrote every line | Specified each screen, rejected two whole versions, called the interaction details |
| **AI design** | Implemented the calls | Decided where AI belongs, where rules must stay, and what "learning" means |
| **Writing** | Drafted the note, deck and this log | Set the argument, cut the invented numbers, rewrote anything that overclaimed |
| **Judgment** | — | All of it |

### Where the leverage actually came from

| Task | Without AI | What happened |
|---|---|---|
| Sourcing the domain | Days reading dispute documentation cold | Chargeback phases, reason codes, refund rules and RBI guidance pulled and cited in an afternoon — enough to design against real constraints rather than assumed ones |
| Iteration speed | Hours per UI change, so most ideas go untested | A new build every three minutes. I could reject a design by seeing it, not by imagining it. Two whole versions were thrown away on that basis |
| Ambition of the build | Static clickable mock | A product that calls a model live, classifies free text, and updates its own numbers from outcomes |
| Verification | Manual clicking | Browser automation drove the prototype and screenshotted each state, which is how the sort-menu and microphone bugs were actually found |

The honest summary: AI did not make me a better product thinker. It removed the cost of being wrong, so I could afford to be wrong faster and more often — which only pays if the wrong ones get caught.

---

## 5. Known limitations, risks, and verification steps

### Limitations of the prototype

- **All data is synthetic.** The merchant, orders, customer messages, documents and policy clauses are invented. The ₹450 handling cost attached to contesting is an assumption of mine with no source behind it; it is flagged in the product note.
- **Learning is session state.** The win-rate counters reset on reload. They demonstrate the mechanism, not a persisted ledger. The UI says so rather than implying otherwise.
- **Live AI depends on the viewer.** The in-product calls run on the viewer's own Claude session. On the public GitHub Pages build and the downloadable file there is no runtime, so classification falls back to a saved reading and policy Q&A to keyword matching over the real policy text. Both are labelled on screen as saved rather than live.
- **Counters, not a model.** One merchant has too few claims to train on. This is a deliberate scope decision, not an unimplemented feature.
- **No integration.** No Razorpay sandbox, no real dispute API, no auth. Approval limits and the second-approver rule are described in the note, not enforced in code.

### Risks in the design, and what holds them

| Risk | Control |
|---|---|
| Model misclassifies a claim | The reason code is a merchant confirmation step, not an automatic action. The raw message stays on screen so the classification can be audited against it |
| Model output drives a money decision | It doesn't. Deadlines, the expected-loss arithmetic and submission are deterministic code. A missed window must never depend on a model's judgment |
| Model returns malformed output | Responses are parsed into fixed fields and the code is matched against a fixed list. Unparseable output leaves the field blank rather than inventing a value |
| Merchant over-trusts the recommendation | Both costs are shown with the working, and the override is recorded as signal rather than error. Acceptance rate is the metric I would watch to detect over-trust |
| Invented figures read as findings | Removed. The deck's closing slide now argues from reasons; the note states plainly that no figures are claimed |

### Verification steps actually performed

- **Dispute windows cross-checked.** The T+3 / T+2 / T+1 response phases and the automatic loss on a missed window were first taken from a third-party blog. I flagged that as unverified and re-checked against Razorpay's own documentation before letting the product rest on it. The earlier unsourced figures were discarded.
- **The prototype was driven, not just read.** Browser automation clicked through the running build and screenshotted each state. This is how the sort-menu z-index bug and the microphone session bug were found — neither was visible in the code.
- **The public build was tested signed-out.** After deploying to GitHub Pages I opened it in a clean browser with no Claude session and walked the flow, to confirm a reviewer with no account sees a working product and an honest label rather than an error.
- **Generated documents were rendered and inspected.** Every PDF was rasterised and checked visually, which caught a clipped header band, misaligned screenshots and a two-page overflow.
- **Arithmetic was made self-consistent.** An early version displayed a reasoning paragraph quoting ₹703 while the cost row computed ₹885 from live values. The written text now derives from the same numbers it describes.

### Known-unfixed

- The classify screen's fallback caption and the live path produce slightly different wording for the same reading. Cosmetic, not corrected.
- Page-level AI failures surface as empty fields, not as an explicit "try again" affordance.

---

*AI assistance: Claude (Anthropic). This log was drafted by Claude from the working session and edited by me. The judgments it records are mine.*
