# Vinayak procurement agent

**A procurement agent that lives in chat. A site engineer sends a requirement as text or a voice note; the agent asks what is missing, matches the item code, sends RFQs, reads vendor replies in any format, chases and clarifies, ranks vendors on price and a real track record with plain-words reasons, and brings the HOD one message to decide. It recommends; it never selects, orders or pays.**

Built for the Vinayak Group problem statement "AI-assisted procurement: from site requirement to vendor comparative", Vibe Coders Hackathon Edition 3 (Calcutta AI Club, 21 Nov 2026).

- **Deployed link:** https://vinayak-procurement-agent.onrender.com (free tier: the first load after a quiet spell can take about a minute; data resets on redeploy)
- **Demo video (2 min):** _to be added_
- **Eval:** item-code matching 36 / 36 statuses right, 0 confidently wrong, on 36 requests (the 14 from the Step 2 spec plus our own; written by us, so a small friendly set). Quote extraction 360 / 360 fields correct across 12 quotes in 4 layouts (clean table, letterhead, email-style, handwritten scan), and 12 / 12 landed-cost totals matching a hand calculation. See [limits](#known-limitations).

## Screenshots

All screens show the synthetic demo data (Demo Heights, Tower B waterproofing). Captured from a real run of the agent through to the HOD stage.

### Live flow: a requirement turning into a recommendation

Nine stages fill in from what the agent actually did; it stops only where a person must decide. Click any stage to inspect it. The WhatsApp thread sits beside it.

![Live flow](docs/screenshots/live-flow.png)

### Comparative statement and recommendation

Every quote re-priced on one like-for-like landed cost, then ranked on price, vendor track record and terms, with the reasons for each vendor. The HOD decides; the agent only recommends.

![Comparative statement](docs/screenshots/comparative.png)

### Case timeline

Everything the agent did for one requirement, with the private chats it had with the site engineer and the HOD.

![Case detail](docs/screenshots/case-detail.png)

### Quotes read and normalised

Four vendors, four layouts, one table. Anything the agent had to interpret (unit conversion, GST basis, missing terms) is flagged, never hidden.

![Quotes](docs/screenshots/quotes.png)

<table>
<tr>
<td width="50%"><b>Vendor performance ledger</b><br><img src="docs/screenshots/vendors.png" alt="Vendors"></td>
<td width="50%"><b>Stock and usage from the master workbook</b><br><img src="docs/screenshots/stock.png" alt="Stock"></td>
</tr>
<tr>
<td width="50%"><b>The agent on two phones (engineer and HOD)</b><br><img src="docs/screenshots/simulator.png" alt="Phone simulator"></td>
<td width="50%"><b>WhatsApp group connection</b><br><img src="docs/screenshots/whatsapp.png" alt="WhatsApp group"></td>
</tr>
<tr>
<td width="50%"><b>Evidence: extraction and item-matching accuracy</b><br><img src="docs/screenshots/evidence.png" alt="Evidence"></td>
<td width="50%"><b>Cases list</b><br><img src="docs/screenshots/cases.png" alt="Cases"></td>
</tr>
</table>

<p align="center"><b>On a phone</b><br><img src="docs/screenshots/mobile-live-flow.png" alt="Live flow on a phone" width="300"></p>

## Why an agent, not a form

Today every step is a manual handoff: engineer to HOD, item code, RFQ emails, quote collection, comparative, selection. This agent removes the handoffs. The human is asked only for decisions the agent cannot make:

| Step | Who does it here |
|---|---|
| Capture requirement (text, WhatsApp-style message, voice note) | Agent. Asks the engineer a follow-up in the same chat if something is missing. |
| Item code | Agent runs the Step 2 matcher (below). It proceeds alone only on an exact, conflict-free match, logs it, and otherwise asks: the engineer for missing detail, or the HOD with the top 3 and one tap. |
| RFQs | Agent picks vendors by category and sends (test inboxes only). |
| Collecting quotes | Agent watches the inbox, reads each reply, asks vendors for missing GST, payment terms, unclear rates or unit mismatches, and chases silent vendors after 24 h. |
| Comparative | Agent re-prices every quote at the tender quantities on a like-for-like landed cost. |
| Ranking | Agent scores price + vendor track record + terms and risk, with reasons for every vendor. |
| Final call | **HOD**, with one chat message and Approve / Send back / Reject buttons. |
| Vendor record | Agent builds it: it observes behaviour in every RFQ round, then asks the site engineer three one-tap questions after the work (on time? quality? rework or dispute?). |

## The calling agent (voice, any Indian language)

A site engineer can **speak** a requirement in Hindi, Bengali, Tamil, Telugu, Kannada, Malayalam, Marathi, Gujarati, Punjabi, Odia, English or Hinglish. Sarvam speech-to-text detects the language; the agent understands it, asks what is missing, **reads the requirement back and waits for a yes** (the engineer confirms before anything proceeds), and answers in the caller's language with Sarvam text-to-speech. Corrections ("no, it is for the floor") are merged and read back again.

- **Browser call page** at `/call` (tap to speak; works on localhost or https). Latency is about 6 to 12 seconds a turn because each turn is speech-to-text, a model call and speech-to-text back; fine for a demo, slow for a real call.
- **Telegram:** send a voice note; the bot replies with text and a voice note in your language.
- **Real phone calls (not demonstrated):** webhook adapters for Twilio (`/telephony/voice`), Plivo and Vonage (the agent calling the engineer's phone) are in the code. A simulated Twilio and Plivo call and a stubbed Vonage call pass, but **no live call was completed**: Twilio's account had no credit, Plivo asked for company KYC, and Vonage's free trial rejected the outbound call as `restricted` (it needs a paid account). So the voice flow is shown through the browser call page and Telegram voice notes.

## WhatsApp group (the agent as a group member)

The agent can sit in a WhatsApp group, **track every message**, and act on its own: it notices a requirement without being addressed (text or voice, any Indian language), asks the sender what is missing, reads voice requests back for a yes, checks stock in the master workbook, matches item codes, sends RFQs, reads the quotes and brings the **group admins** (the HOD role) one recommendation. An admin answers with a number or a word like "approve". Replies go back into the group in the sender's language, with a voice note for voice senders. Ask it "how much cement is left at Demo Heights?" and it answers from the workbook. Something addressed to it that is not a requirement gets one polite reply, not a case.

**Honest status:** WhatsApp does not allow bots in ordinary groups, so this uses an **unofficial WhatsApp Web login** (Baileys, `whatsapp/`) on a spare number scanned by QR. That is against WhatsApp's terms and the number can be banned, so it is demo-only. It runs on a laptop, not on the hosted site. It was exercised live with one group, text and voice, a stock transfer decision by an admin, and Hindi replies.

## Master workbook and stock

`data/demo/vinayak_master.xlsx` is the editable source of truth (items, materials, stock by site and store, usage, vendors, vendor history). Edit it, upload it on `/master`, and the agent reloads it; bad rows are reported, never fatal, and vendor addresses can only be test addresses. Before buying, the agent checks whether the material is already held at another site and recommends a transfer request (it never moves stock). The `/stock` page shows what is held and used where.

## No manual work

Step pages are views of what the agent did; nothing needs pressing. In the synthetic demo there are no real vendors, so an autopilot (`DEMO_AUTOPILOT`, on by default for the demo data) plays them and the clock: it sends the vendor quote emails, lets the agent chase and clarify, then moves time on. The only humans in the loop are the ones the agent asks.

## Where it lives

- **Telegram bot** (live): one bot, two roles. Everyone is a site engineer by default; `/hod` registers a chat as the HOD. Text and voice notes (Sarvam speech-to-text). Buttons are inline.
- **Two-phone simulator** at `/sim`: the same conversation as seen from the engineer's and the HOD's phones, with a case timeline at `/cases`, so it can be watched without installing anything.
- WhatsApp needs Meta business approval, so it is not used; the channel is an adapter (`app/telegram_bot.py`) and could be swapped.

## Run locally

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env   # add OPENROUTER_API_KEY, SARVAM_API_KEY, TELEGRAM_BOT_TOKEN
.venv/bin/uvicorn app.main:app --port 8000
```

Open http://localhost:8000 for the live flow (or /sim for the two-phone view). Run [Mailpit](https://mailpit.axllent.org) (`mailpit`, inbox UI at :8025) to see real RFQ, follow-up and vendor-reply emails; without it the app falls back to injecting replies directly. Only one process may poll a Telegram bot at a time, so set `TELEGRAM_BOT_TOKEN` on one host only.

## Item-code matching (Step 2, built to the Step 2 spec)

`app/itemmatch.py`, deterministic and explainable. It cleans the ERP list at load (typos, stars, brackets, long specifications cut to a title), groups it, and flags the mess a real export has: repeated rows, one code with two meanings, one work under many codes, look-alike codes, a site-sheet code that means something else in the ERP. A request is cleaned (Hinglish and site words via an editable synonym table, typos), split into parts (area, surface, side, height cues) and every ERP group is scored on word overlap, fuzzy spelling and part agreement. Result: top 3 with confidence and a reason, one of five statuses (`matched_high`, `needs_back_office_confirm`, `needs_more_info`, `suggest_new_code`, `conflict_in_erp`), flags, and either a question back or a draft new code (never created, numbering follows the list's own pattern).

- **Auto on exact:** the agent proceeds without a person only when the code is exact and conflict-free (for example a site-sheet code that agrees with the ERP). Everything else goes to a person. Floor versus wall can never swap.
- **Memory and audit:** the back office's picks are saved and used first next time; every run is logged append-only (who asked, ERP load date, candidates, flags, who approved which code). `/erp-cleanup` lists every duplicate and conflict sorted by how often requests hit it, with a CSV, and has the synonym editor.
- **Never writes to Farvision.** It reads an exported list and recommends.
- **Out of category** (road, steel, cement): says "no code list loaded for this category" and does not invent a code. Adding a category means dropping in one more list.

## Architecture and flow

### End to end: from site message to HOD decision

The agent works through every step on its own. Orange boxes are the only places a person is asked to do something.

```mermaid
flowchart TD
    A["Site engineer posts a requirement<br/>text or voice, any Indian language"] --> B{"Anything missing?"}
    B -- yes --> C["Agent asks in the same chat"]
    C --> A
    B -- no --> D["Read the requirement back"]
    D --> E{"Engineer confirms?"}
    E -- "no, correction" --> C
    E -- yes --> F["Match the item code"]
    F --> G{"Exact and conflict-free?"}
    G -- yes --> H["Proceed alone, logged"]
    G -- no --> I["HOD picks from the top 3, one tap"]
    I --> H
    H --> J{"Already in stock?"}
    J -- "yes, on site" --> K["Close: use existing stock"]
    J -- "yes, other site" --> L["HOD decides on a transfer"]
    J -- no --> M["Send RFQs to vendors chosen by category"]
    L --> M
    M --> N["Read each reply: PDF, scan, email"]
    N --> O["Ask vendors about gaps: GST, terms, unit, validity"]
    O --> P["Chase silent vendors after 24 h"]
    P --> Q["Re-price every quote at tender quantities<br/>like-for-like landed cost"]
    Q --> R["Rank on price, track record, terms and risk<br/>with a reason for every vendor"]
    R --> S["HOD gets one message with the recommendation"]
    S --> T{"HOD decision"}
    T -- approve --> U["Work proceeds, ordering stays with Vinayak"]
    T -- "send back" --> M
    T -- reject --> V["Case closed"]
    U --> W["Three one-tap check-ins with the site engineer"]
    W --> X["Vendor record updated"]

    classDef human fill:#FEF3E2,stroke:#B25E09,color:#7A4106
    classDef agent fill:#FCEDEE,stroke:#AF1117,color:#8E0D12
    class I,L,S,T,E human
    class C,D,F,H,M,N,O,P,Q,R,X agent
```

### Case life cycle

Each requisition is one case. The control flow is a plain state machine; the AI is only used for judgement inside a step (reading a message or a quote, writing the HOD note).

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> CLARIFY: detail missing
    NEW --> CONFIRM: complete
    CLARIFY --> CONFIRM: engineer replies
    CONFIRM --> MATCH: engineer says yes
    CONFIRM --> CLARIFY: correction
    MATCH --> STOCK: exact code
    MATCH --> MATCH_ASK: needs detail
    MATCH --> ITEM_REVIEW: ambiguous
    MATCH_ASK --> MATCH: engineer answers
    ITEM_REVIEW --> STOCK: HOD picks a code
    STOCK --> RFQ: nothing usable in stock
    STOCK --> STOCK_REVIEW: stock at another site
    STOCK --> DECIDED: covered by site stock
    STOCK_REVIEW --> RFQ: HOD says buy
    STOCK_REVIEW --> DECIDED: HOD says transfer
    RFQ --> QUOTING: RFQs sent
    QUOTING --> COMPARE: all replied or deadline passed
    COMPARE --> AWAITING_HOD: ranked, HOD messaged
    AWAITING_HOD --> IN_WORK: approve
    AWAITING_HOD --> QUOTING: send back for re-quote
    AWAITING_HOD --> DECIDED: reject
    IN_WORK --> CHECKIN: work period over
    CHECKIN --> DECIDED: vendor record updated
    DECIDED --> [*]
```

### One requirement in the WhatsApp group

```mermaid
sequenceDiagram
    autonumber
    actor Eng as Site engineer
    participant Grp as WhatsApp group
    participant Ag as Procurement agent
    participant V as Vendors
    actor HOD as Group admin (HOD)

    Eng->>Grp: "Demo Heights Tower B toilet and balcony waterproofing, by 20 Dec"
    Grp->>Ag: Message tracked, requirement noticed
    Ag->>Grp: Reads it back, asks for anything missing
    Eng->>Grp: Confirms
    Ag->>Ag: Match item code, check stock
    Ag->>V: RFQ to six vendors (test inboxes only)
    V-->>Ag: Quotes: PDF, scan, email
    Ag->>V: Questions on GST, payment terms, validity
    Ag->>V: Chaser to anyone silent after 24 h
    V-->>Ag: Answers
    Ag->>Ag: Re-price at tender quantities, score, write reasons
    Ag->>HOD: Private message: ranked recommendation with options
    Ag->>Grp: Notice only: recommendation sent to admins
    HOD->>Ag: "approve" (or a number)
    Ag->>Eng: Approved. Ordering stays with Vinayak
    Note over Ag,HOD: The agent never selects, orders or pays
```

### Components

```mermaid
flowchart LR
    subgraph Channels
        WA["WhatsApp group<br/>Baileys bridge"]
        TG["Telegram bot"]
        VC["Voice call<br/>browser, LiveKit, phone"]
        SIM["Two-phone simulator"]
    end

    subgraph App["FastAPI app"]
        ENG["Case manager<br/>engine.py, state machine"]
        MATCH["Item matcher<br/>itemmatch.py"]
        STK["Stock check<br/>stock.py"]
        RFQ["RFQ and inbox<br/>rfq.py, mailer.py, inbox.py"]
        NORM["Quote reading and normalising<br/>extract.py, normalise.py"]
        SCORE["Scoring, no AI<br/>scoring.py"]
        REC["Recommendation<br/>recommend.py"]
        UI["Web UI<br/>live flow, cases, compare, vendors, stock"]
    end

    subgraph Data
        DB[("SQLite<br/>cases, events, quotes, ledger")]
        XL[("Master workbook<br/>items, stock, vendors")]
    end

    subgraph External["External services"]
        LLM["Claude via OpenRouter<br/>parse, read quotes, write note"]
        STT["Sarvam<br/>speech to text and back"]
        MAIL["Test inboxes only<br/>recipient allowlist"]
    end

    WA --> ENG
    TG --> ENG
    VC --> ENG
    SIM --> ENG
    ENG --> MATCH
    ENG --> STK
    ENG --> RFQ
    ENG --> NORM
    NORM --> SCORE
    SCORE --> REC
    REC --> ENG
    ENG --> DB
    MATCH --> XL
    STK --> XL
    NORM --> LLM
    ENG --> LLM
    VC --> STT
    RFQ --> MAIL
    DB --> UI
```

### How a vendor is scored

Ranking is arithmetic, with weights that can be changed on the comparative page. The AI-written HOD summary is checked so it cannot quote a number that is not in the data.

```mermaid
pie showData
    title Score out of 100
    "Price (landed cost)" : 50
    "Vendor track record" : 30
    "Terms and risk" : 20
```

## How the agent works

- **Case manager** (`app/engine.py`): one case per requisition, a deterministic state machine, and an event log of everything the agent does (shown as the timeline). Claude is used for judgment (parse a message, read a quote, merge a vendor's reply, write the HOD note); control flow is plain code, so behaviour is predictable.
- **Quote reading**: Claude reads PDFs, scans and images; code then normalises units (SQM vs SQFT), GST inclusive vs extra, freight, advance and credit days, quote validity, and re-prices at the **tender** quantities (vendors often quote different quantities). Every interpretation is flagged.
- **Ranking** (`app/scoring.py`): pure arithmetic, no AI. Price 50 + vendor performance 30 + terms and risk 20 (weights adjustable on the compare page). Reasons are generated from the numbers, and the AI-written HOD summary is checked so it cannot cite a number that is not in the data.
- **Vendor ledger** (`/vendors`): job record (quality, delivery, disputes) with recent jobs weighted more, plus observed buying-process behaviour (answer rate, chasers, quote completeness, price discipline). Thin evidence pulls toward a neutral score and says so. One bad recorded job visibly changes the next recommendation.
- **Guardrails**: every outgoing email is checked against a recipient allowlist before sending, so only test inboxes can be reached; there is no order, award or payment code path; the agent labels what it assumed.

## Real vs mocked

| Real | Mocked / assumed |
|---|---|
| Telegram bot, Sarvam speech-to-text, LLM quote reading, normalisation, scoring, item matching, email send and inbox watching (Mailpit), chasers, follow-ups, post-job check-ins, signed HOD links | **All data in this repo is synthetic** (project, vendors, rates, item master, vendor history). No Vinayak data is included. |
| | Vendors are simulated by buttons on the case page ("Vendors email their quotes", "Vendors answer follow-ups", "Fast-forward"), which send real emails into the test inbox. |
| | The demo vendor history is invented to show the mechanism. Vinayak records none today. Vendors with no record get a neutral half-score and are marked unverified. |
| | New item-code numbering and the Excel column names are **ASSUMED**; Farvision's import format is not public. No live Farvision calls. |
| | The four headline quotes are served from cached extractions (fixture mode) so the demo is instant; uploading a new quote runs the live extractor. |
| | On a hosted instance with no Mailpit, vendor replies are injected directly and emails show as "logged only". |

**Positioning:** [Farvision](https://farvisionerp.com/farvision-module-materials-p2p) already describes RFQ, a weighted comparative and L1 recommendation. This agent is the layer in front of it: it turns unstructured quotes into comparable data, runs the chasing, and builds the vendor history. It does not replace Farvision.

## Assumptions you can change

`app/normalise.py`: GST 18% when unstated (works-contract rate), 12% cost of capital, advance outstanding for about half of a 19-month project, 30-day baseline credit, quotes older than 90 days with no validity treated as stale. `app/engine.py`: 24 h chaser, 48 h deadline, 60-day work period before the check-in.

## Data and tests

- `data/demo/`: synthetic tender, item master, vendor list, synthetic history and RFQ behaviour, 12 generated quote files with ground truth. `python scripts/make_demo_data.py` regenerates them and `python scripts/extract_demo.py` re-runs the extractor.
- `python -m pytest tests` covers the allowlist, unit conversion, re-pricing, the full agent flow (clarify, RFQ, quotes, chasers, HOD, check-in), ledger recency and evidence weighting, and Telegram routing.
- Local use with real documents: `data/private/` is gitignored and `DATA_DIR=data/private` points the app at it.

## AI tools used

Claude (via OpenRouter) for quote reading, requirement structuring, merging vendor replies and the HOD note; Sarvam for speech-to-text; Claude Code for writing the code.

## Known limitations

- The WhatsApp group bridge is unofficial, needs a spare number, and runs only on a local machine. Speech recognition can mishear numbers ("two hundred" came back as "friends" once); the read-back and confirm step is what catches that.

- The phone-network adapters have never carried a live call (see above). Voice quality and language detection are as good as Sarvam's; heavy code-mixing or noisy sites will cause misreadings, which the read-back and confirm step is there to catch.

- Item matching is scored on a synthetic item list that carries the same kinds of mess as a real export; the cases were written by us. It covers one category (waterproofing); other categories need their own list, and Bengali needs a larger word table.
- Open-request duplicates are checked on project, wording and quantity within 7 days (the test of the spec flag list is covered). A message with several items is split by the matcher, but the agent flow processes one item (or one BOQ package) per case.

- The agent reads quotes and compares only for packages where it holds a BOQ. For a single-item requirement without a BOQ (for example the road-work demo) it stops after sending RFQs; generic quote reading is not built.
- The eval set is small and generated, with clean layouts and one handwriting style. Real quotes will be messier; low-confidence reads are flagged and sent back to the vendor as questions instead of being trusted.
- Client-supplied materials (cement, sand, scaffolding) are listed per vendor but not priced.
- The cost-of-capital model for advances is a simple stated assumption.
- Vendor categories for the contractor list are inferred, not recorded.
- Time is simulated in the demo (fast-forward buttons); production would use real timers.
- Single-user demo: no login, SQLite, state resets on redeploy.
