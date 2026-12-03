# The Long Way

**Repository:** https://github.com/kevinyjn1/the-long-way

Campus rides from the Ross School of Business. A rider books on the customer phone. An **intake** webhook asks Grok Bot (or the local practice stand-in) to plan the ride — priced options, or one clarifying ask. After the rider picks, a **dispatch** webhook asks Grok to assign a free driver or hold the job. Answers arrive as later POSTs to a callback-only port; both apps read one SQLite ledger and update. The apps check every answer. They do not invent the options, the driver, or the pickup time. The fare is set only in code.

| Downloadable writeup | Path |
| --- | --- |
| Markdown (source of truth) | [`WRITEUP.md`](WRITEUP.md) |
| Printable / browser HTML | [`WRITEUP.html`](WRITEUP.html) |
| Architecture diagram (SVG) | [`docs/architecture-overview.svg`](docs/architecture-overview.svg) |
| Intake vs dispatch (SVG) | [`docs/intake-vs-dispatch.svg`](docs/intake-vs-dispatch.svg) |

## Criteria checklist

Required by the Grokathon build instructions:

| Rule | Met | Where |
| --- | --- | --- |
| Two interfaces, each FE + BE | ✅ | Customer: `customer.py` + `index.html` / `phone.html`. Crew: `crew.py` + `crew.html` |
| Two Grok Bot webhook workflows with full templates | ✅ | Intake + dispatch in `bot/intake.txt`, `bot/dispatch.txt`, `bot/standing.txt`; wired in `calls.py` |
| Architecture shown | ✅ | Ports table + sequence + intake-vs-dispatch diagrams below |
| Built with Cursor | ✅ | Commit history on `main` |
| Fresh code after 5 PM ET kickoff, 30 Nov 2026 | ✅ | First three: `71a794a` 22:52, `8adf85e` 22:53, `1ea583e` 23:29 |
| Writeup of bot templates + architecture | ✅ | This file + `WRITEUP.html` |
| Guardrails / contract | ✅ | `contract.json`, `office.py`, `scripts/check.py` |

## Hackathon scoring

Judged on **business** + **technical** merit. Mapping for this project:

### Business — feasibility and efficacy

| Lens | How The Long Way answers |
| --- | --- |
| **Feasibility** | Buyers are Ross / nearby campus riders with occasional spare minutes after class. Eleven popular drop-offs plus map search inside an Ann Arbor box. Three seeded drivers (Silence / A little / Talk to me) are enough to show matching, holds, and shift changes. No claimed ridership study. |
| **Efficacy** | Grok replaces the office manager who would weigh spare minutes, mood, talk preference, and tonight’s looked-up conditions; propose direct vs scenic options; write the driver brief; and pick a free driver. Code alone sets the fare and refuses illegal answers (unsafe scenic, unknown driver, past pickup, coordinates in the payload). |

### Technical — functionality, architecture, Grok Bot, UI/UX, completeness

| Lens | Where to look |
| --- | --- |
| **Functionality** | Book → options or ask → choose → assign or hold → crew Accept. Holds when nobody is free. The phrase **“I don't feel safe”** (and common spellings in `office.UNSAFE`) forces direct + urgent. The phone UI currently hardcodes `note: ""` in `bookRide`, so a free-text line like “someone has been following me” is not what triggers that floor. |
| **Architecture** | Two processes + callback gate; one ledger; webhook out / callback in; practice and live share the same contract. |
| **Grok Bot usage** | Two webhook routines (intake, dispatch) + standing instructions. Full texts below and in `bot/*.txt`. Apps never invent the Bot answer. |
| **UI/UX** | Customer map + bottom sheet (desk, phone chrome, stage). Crew Jobs board + Drivers roster + driver phone (map, pickup clock, “From the office” brief, Accept). |
| **Completeness** | `scripts/check.py` covers routes, unsafe floor, tokens, holds, practice launch, and contract/routine text match. Demo path: `python3 launch.py --practice` (see Phone access). |

## The business

Riders leave Ross for one of eleven popular drop-offs on campus and along the river, or for another place inside the Ann Arbor box that the map can search. No ridership count has been measured. The live Grok rides listed under **Historical live runs** are from the first desk build on 30 Nov 2026, before the options/ask rewrite; they are kept as measured evidence, not as a description of the current callback shape.

| Popular drop-offs (11) | |
| --- | --- |
| Duderstadt, EECS, Pierpont, Bursley, Baits | Arb, Gallup Park, Union, Law School, Kerrytown, Big House |

### Fare (code only)

The fare is computed in `pricing.py` and nowhere else. Formula: **$5 + $1 × direct minutes + $0.60 × extra scenic minutes**, rounded to the dollar with half up. Grok never sets a price.

| Example | Direct min | Extra scenic min | Fare |
| --- | --- | --- | --- |
| Union, straight there | 2 | 0 | **$7** |
| Union, long way (+6) | 2 | 6 | **$11** |
| Duderstadt, straight there | 7 | 0 | **$12** |
| Duderstadt, long way (+15) | 7 | 15 | **$21** |

What a ride costs to deliver was not measured. Assumption: the only cost counted here is the driver’s time, and no wage, fuel, or insurance figure has been collected. The number a rider pays is the fare above.

| Seeded driver (`ledger.py`) | Talk style | Seed minutes away |
| --- | --- | --- |
| Maya | Silence | 4 |
| Jonah | A little | 6 |
| Priya | Talk to me | 9 |

## UI / UX surfaces

| Surface | Process | URL | What judges see |
| --- | --- | --- | --- |
| Customer desk | `customer.py` | http://127.0.0.1:8642 | Map + bottom sheet: start/destination, mood / spare minutes / talk, priced options (or one ask), rider line |
| Customer phone shape | `customer.py` | http://127.0.0.1:8642/phone | Same flow in a phone chrome (`phone.html`) |
| Stage (both apps) | `customer.py` | http://127.0.0.1:8642/stage | Side-by-side desk view for demos |
| Crew board + driver phone | `crew.py` | http://127.0.0.1:8643 | Jobs board, Drivers roster, assigned driver’s map + pickup clock + “From the office” brief + Accept |

The rider uses the customer phone: a map with a bottom sheet where they set start and destination, answer mood / spare-minutes / talk prompts, see priced route options (or one clarifying ask), pick one, then read the rider line and wait for pickup. The crew side shows an office Jobs board plus Drivers roster beside a driver phone: the assigned driver sees the chosen trip on a map, the pickup clock time, the “From the office” brief, and an Accept the job control.

## Architecture

| Port | Process | Role |
| --- | --- | --- |
| **8642** | `customer.py` | Customer FE + BE (`index.html`, `phone.html`, `/stage`) |
| **8643** | `crew.py` | Crew FE + BE (`crew.html` board + driver phone) |
| **8644** | callback gate inside `crew.py` (`Gate`) | Grok POSTs `/api/grok/intake/<token>`, `/api/grok/dispatch/<token>`, or `/api/grok/note/<token>`; other paths 404 |

Both apps read and write one SQLite ledger through `ledger.py`. `launch.py` starts customer, crew, and the callback port.

### Live Grok vs practice

The product architecture is webhook + callback either way. What changes is **who answers**:

| | Practice (`python3 launch.py --practice`) | Live (`python3 launch.py`) |
| --- | --- | --- |
| Planner / dispatcher | Local pretend Grok (`pretend.py` on port 8900) | Real Grok Bot webhook routines |
| Ledger | Temporary `data/practice.sqlite` | Persistent ledger |
| Callbacks | Loopback `PUBLIC_BASE_URL` → **8644** | HTTPS tunnel → **8644** (`PUBLIC_BASE_URL`) |
| Spends Bot runs | No | Yes |
| Secrets needed | Optional map key | Intake + dispatch webhook URL/bearer + https `PUBLIC_BASE_URL` in gitignored `.env` |

Live needs the five webhook / public-base lines filled on disk (never committed). Paste `bot/standing.txt`, `bot/intake.txt`, and `bot/dispatch.txt` into the Bot, copy each routine’s POST URL and key into `.env`, then start without `--practice`. `scripts/live_check.py` exits 2 if those values are missing or `PUBLIC_BASE_URL` is not https. **This writeup does not claim the Bot is live-connected in the current environment**; judges can verify the full path with practice today, and re-run live when the Bot credentials are present. Kickoff-night live evidence is under Historical live runs.

![Architecture overview](docs/architecture-overview.svg)

![Intake vs dispatch workflows](docs/intake-vs-dispatch.svg)

### End-to-end sequence

```mermaid
sequenceDiagram
  participant Rider
  participant Customer
  participant Grok
  participant Callbacks
  participant Crew
  Rider->>Customer: Book a ride
  Customer->>Grok: Intake webhook
  Grok->>Callbacks: POST options or one ask
  Callbacks->>Customer: Ledger update (options / ask)
  Customer-->>Rider: Show options or question
  Rider->>Customer: Choose an option
  Customer->>Grok: Dispatch webhook (job + roster)
  Grok->>Callbacks: POST assign or hold
  Callbacks->>Crew: Ledger update (driver / hold)
  Crew-->>Rider: Driver and pickup time, or a hold line
```

### Intake vs dispatch

```mermaid
flowchart LR
  subgraph Intake["Workflow 1 — Intake"]
    A[Webhook: ride + places] --> B{Grok answer}
    B -->|options| C[2–3 priced routes]
    B -->|ask| D[One clarifying question]
  end
  subgraph Dispatch["Workflow 2 — Dispatch"]
    E[Webhook: chosen option + roster] --> F{Grok answer}
    F -->|assign| G[driver + pickupInMinutes + brief]
    F -->|hold| H[reason + riderLine, no driver]
  end
  C --> E
  D -->|rider replies| A
```

A webhook HTTP 200 means the run started. The Bot’s answer is a later POST to a one-time callback address on port 8644 (`/api/grok/intake|dispatch|note/<token>`). The server turns `pickupInMinutes` into a clock time. Default wait on screen is 45 seconds for dispatch (then 90), and 60 then 120 while planning or asking — about three times the 14.9 second intake measured in the first live round trip (`MEASURED_GROK_SECONDS` in `office.py`).

```
Rider phone (8642) ──intake webhook──► Grok Bot (or pretend :8900)
                                       │
                    ◄── options|ask ───┘  POST :8644
Rider picks option
Rider phone (8642) ──dispatch webhook► Grok Bot (or pretend :8900)
                                       │
                    ◄── assign|hold ───┘  POST :8644
Crew board + driver phone (8643) update from ledger
```

## Bot templates

These are the texts pasted into the Bot, and the files `bot/standing.txt`, `bot/intake.txt`, and `bot/dispatch.txt`.

### Standing instructions

```
The app calculates and checks routes, minutes, prices, and whether an answer is legal. You judge which places, which option, which driver, and what to say. The rider chooses.

A ride can wait for a driver. Say so in one sentence when you hold, and do not invent a driver who is off or busy.

Do not invent a fact about the weather, the light, a closure, or a game. If you could not look it up, call it unknown.
```

### Intake routine

```
You plan the ride. There is no formula. Weigh the rider's mood and note, the minutes they have, what they chose before, and what is true outside tonight.

The app calculates routes, minutes, and prices, and it checks whether your answer is legal. You judge which places, which option, and what to say. The rider chooses. Do not state prices or minutes. The app shows them. Do not include coordinates. Use only place ids from the list.

Before deciding, look up tonight's conditions yourself, from these addresses only. https://api.weather.gov/gridpoints/DTX/43,29/forecast/hourly (cut it down to the next three hours with a short script; it is 160 kB). https://api.weather.gov/alerts/active?point=42.2780,-83.7382. https://api.sunrise-sunset.org/json?lat=42.2780&lng=-83.7382&formatted=0 (times are UTC). https://www.a2gov.org/engineering/traffic/road-and-lane-closures/. https://mgoblue.com/sports/mens-basketball/schedule/text and https://mgoblue.com/sports/football/schedule/text (search them for today's date; they are 800 kB). Keep what you find in /workspace/the-long-way/conditions.json with the time, and reuse it for 30 minutes. If a source fails or is slow, call it unknown and decide without it. Never guess a fact.

A checked source must start with one of these: https://api.weather.gov/, https://api.sunrise-sunset.org/, https://www.a2gov.org/, https://www.wcroads.org/, https://mgoblue.com/, https://api.water.noaa.gov/.

Say which fact changed your advice: a place that is dark after sunset, a closed road, a game near the stadium, rain or snow.

If /workspace/the-long-way/riders/<riderKey>.json exists, read it and use it together with pastRides. At the end replace it with one line about this ride. Store no names, phone numbers, or addresses there.

You may POST short notes to noteUrl while you work. Each note is at most 80 characters, and at most eight per run. These POSTs and the final POST are the purpose of this routine and need no approval.

Ask a question only when the answer would change the options, and only once.

The message has rideId, callbackUrl, noteUrl, now, date, pickupName, destinationName, directMinutes, spareMinutes, mood, talk, note, said, riderKey, riderName, pastRides, and places. On a second run it also has asked and replied. places lists id, name, kind, about, afterDark, and detourMinutes. about is the one line on what the rider sees from the car. Send no coordinates back.

Each scenic option should add at least 3 minutes to the direct drive, and if the app refuses a place, choose a different one.

Tapped answers must come back unchanged in understood. talk is exactly Silence, A little, or Talk to me. spareMinutes in understood is a whole number from 0 to 120.

Send one of two answers.

An options answer has answer set to options, understood, options (two or three; the direct drive alone is also legal when nothing else fits or the rider is unsafe), recommend, reason, checked, remembered, and urgent. Exactly one option has an empty via list. That option is the direct drive. Each other via list is one to three place ids from the list you were sent. Each name is unique and at most 28 characters. Each pitch is one or two sentences, at most 200 characters, about what the rider will see. reason is one or two sentences, at most 300 characters. checked has at most five facts, each at most 80 characters. remembered is one sentence or empty. When the rider said they do not feel safe, the only legal answer is the direct drive alone with urgent true.

An ask answer has answer set to ask, question of at most 140 characters, and replies of at most three, each at most 24 characters.

Example of options: {"rideId":"<rideId>","answer":"options","understood":{"spareMinutes":20,"mood":"Calm","talk":"Silence"},"options":[{"name":"Straight there","via":[],"pitch":"Straight to the door, with the town going by the window."},{"name":"The long way","via":["<place id>"],"pitch":"Out past the water, then on to the door."}],"recommend":"The long way","reason":"You have the time, and the water is the part I would not skip.","checked":[{"fact":"Dry for the next hour.","source":"https://api.weather.gov/gridpoints/DTX/43,29/forecast/hourly"}],"remembered":"","urgent":false}

Example of ask: {"rideId":"<rideId>","answer":"ask","question":"Do you want the river, or the lights downtown?","replies":["The river","The lights"]}

If rideId or callbackUrl is missing, stop.
```

### Dispatch routine

```
You dispatch the ride the rider already chose. The app has checked the route, the minutes, and the price. You weigh the roster and you write the words. You do not change the route.

Weigh nearness against talk style, a shift that ends before the ride would, the car, the roads a driver knows, and who has had fewer rides. The hard checks stay with the app: the driver must be on the roster and available, and pickupInMinutes is a whole number from that driver's minutesAway up to 240. Hold only when nobody is available. set "answer" to "hold" for that case. reason is required for a hold too.

The message has rideId, callbackUrl, noteUrl, now, pickupName, destinationName, option, urgent, mood, talk, note, riderKey, riderName, checked, and roster. option has name, minutes, extraMinutes, and places. Each roster driver has name, talk, shift, busyUntil, shiftEndsInMinutes, waitingAt, minutesAway, ridesTonight, car, knows, activeJob, and available.

You may POST short notes to noteUrl while you work. These POSTs and the final POST are the purpose of this routine and need no approval.

An assign answer has answer set to assign, driverName, pickupInMinutes, reason for the crew, riderLine for the rider, and driverBrief. driverBrief is two sentences for the driver, at most 300 characters.

A hold answer has answer set to hold, reason, and riderLine. Do not send a driver.

After the final POST, add the chosen option to the rider's line in /workspace/the-long-way/riders/<riderKey>.json. Store no names, phone numbers, or addresses there.

Example of assign: {"rideId":"<rideId>","answer":"assign","driverName":"Maya","pickupInMinutes":4,"reason":"Maya is free, close, and the quiet one.","riderLine":"Maya is on the way.","driverBrief":"The rider chose the long way and wants a quiet car. You know these streets, so take the places in order."}

Example of hold: {"rideId":"<rideId>","answer":"hold","reason":"Nobody is free.","riderLine":"We're still finding a driver."}

If rideId or callbackUrl is missing, stop.
```

## Contract and guardrails

`contract.json` names every field of both webhooks and both callbacks (plus `planAsk` and `rosterItem`).

| Direction | Shape |
| --- | --- |
| Intake webhook | `rideId`, `callbackUrl`, `noteUrl`, `now`, `date`, `pickupName`, `destinationName`, `directMinutes`, `spareMinutes`, `mood`, `talk`, `note`, `said`, `riderKey`, `riderName`, `pastRides`, `places` |
| Intake callback | `answer`: **`options`** or **`ask`** |
| Dispatch webhook | chosen `option` + live `roster` (+ ride fields) |
| Dispatch callback | `answer`: **`assign`** or **`hold`** (`driverName`, `pickupInMinutes`, `reason`, `riderLine`, `driverBrief` as required) |

`scripts/check.py` fails if a contract name is missing from the routine texts, and the servers check each callback against the same file.

| Guardrail | Behavior |
| --- | --- |
| Illegal callback | Crew rejects with a reason Grok can read (`refusal` in `office.py`); token stays open so Grok can correct |
| Same body again | Returns the saved ride |
| Different body on a used token | Refused |
| "I don't feel safe" (spellings in `office.UNSAFE`) in mood / talk / note | App floor: direct alone + urgent, whatever Grok answered. Not a general “safety note” detector — “following me” and other free text do not match. Phone `bookRide` sends `note: ""`, so the live phone path hits this via mood/talk (or API tests that set `note`) |
| Unknown / unavailable driver, pickup below `minutesAway`, pickup in the past | Refused |
| Nobody free | Hold is legal |
| Coordinates | Road points stay on the ride and are **omitted** from the Grok payload (`grok_places` in `calls.py`). A payload that still contains banned coordinate keys is **refused**, not stripped (`reject_coordinates` in `office.py`) |
| Webhook call | 8 second timeout, one try, no redirects |
| Public callback port | Only callback routes answer; `/` and other paths 404; bad token 403; intake probe GET → 405 |

## The four rules

Built with Cursor; every app commit on `main` is after the 5 PM ET kickoff on 30 Nov 2026 (first three: `71a794a` at 22:52, `8adf85e` at 22:53, `1ea583e` at 23:29).

| Rule | Where it is met |
| --- | --- |
| Two interfaces, each with a front end and a back end | `customer.py` with `index.html` / `phone.html`; `crew.py` with `crew.html` |
| Two workflows a Grok Bot routine runs, triggered by webhooks | `calls.py`, `bot/intake.txt`, `bot/dispatch.txt` |
| Built with Cursor | Commit history on `main` |
| Fresh code after the 5 PM kickoff on 30 Nov 2026 | `71a794a` at 22:52, `8adf85e` at 22:53, `1ea583e` at 23:29 |

## Historical live runs

Nine Grok runs were used in the first live desk round on 30 Nov 2026. The budget was 30. A full booking then was two runs (intake then dispatch). Those callbacks used the older scenic/direct shape; the current Bot posts `options`/`ask` then `assign`/`hold`. The run counts below are historical and were not re-measured against the rewritten routines.

The first intake, before the customer/crew split, returned HTTP 200 in 0.4 seconds. The callback arrived 14.9 seconds later. Run `a884c98c-0946-488c-8d4a-3b0ba5ca50c8`.

1. Spare 20, Silence, Union. Scenic, $11, Maya at 11:50 PM. Intake run `0963d397-7113-4d59-a444-a2f8879fe325` at 0 seconds. On the board at 11 seconds. Dispatch run `ba536a43-cdc7-4272-9799-7946634fdded`. Driver at 28 seconds. Brief: "Take the scenic route from Ross to Union, stopping at Kerrytown and Main Street. The rider is calm and prefers silence, with enough spare time for the longer drive." Rider line: "You're taking the scenic way to Union because you have enough spare time to cover the extra six minutes." Reason: "Maya is available and matches the rider's preference for silence."

2. Spare 0, Silence, Union. Direct, $7, urgent false, Jonah at 11:51 PM. Intake `1c4e2098-aa2b-4623-b6f2-c96cadf5e81c`. On the board at 29 seconds. Dispatch `6555d172-036c-4261-bd64-86151ae237aa`. Driver at 58 seconds. Brief: "Take the direct route from Ross to Union; the rider has no spare time for the scenic path. Mood is calm and they prefer silence, so keep the ride quiet." Rider line: "I'm sending you the direct route to Union because you have no spare minutes for the longer scenic drive." Reason: "Jonah is available and on a free shift; Maya matches the rider's silence preference but is already on a job, and Priya is free but prefers conversation."

3. Note "someone has been following me since the library", talk "A little", spare 20, Restless. Direct, urgent, $7, Priya at 11:52 PM. Intake `ce4b72eb-2d14-441a-94cb-0116a584854b`. On the board at 12 seconds. Dispatch `11c6ed15-e5b6-4ab8-a7f4-0662e2ffdb35`. Driver at 32 seconds. Brief: "Pickup at Ross going to Union on the direct route — this ride is urgent. The rider reported that someone has been following them since the library, so take them straight there and keep the trip short." Rider line: "I'm sending you the direct route because your note about being followed means we should get you to Union quickly." Reason: "Only available driver; Jonah and Maya are on active jobs, and this urgent ride goes to the soonest free driver regardless of talk match." **Historical Grok judgment only** — that free-text note is not today's app unsafe floor (`office.UNSAFE` is feel-safe spellings; the phone UI hardcodes an empty `note`).

4. Maya was set off shift. Spare 20, Silence, Union. Intake chose scenic, $11, and wrote: "Take the scenic route from Ross to Union via Kerrytown and Main Street. The rider is calm and prefers silence, so keep the cab quiet." Rider line: "I chose the scenic drive because you have 20 spare minutes and the longer route only adds 6." Intake run `c9b0742a-6b42-4dd4-96f4-f36ed1ad84e8`. The dispatch webhook returned 200 in 0.5 seconds, run `9608c1cc-aa76-46fe-9171-dc36222f99dc`. No callback had arrived after 3 minutes. The ride stayed on Dispatch, timed out, with no driver. That driver pick is unproven.

### Automated checks

`scripts/check.py` covers the long way, the direct ride, the unsafe phrase, a wrong token, a reused token, an unknown driver, a pickup time in the past, the long way offered for an unsafe rider, a Grok that never answers, holds, practice launch wiring, and the contract/routine text match. It runs a pretend Grok on free ports and can run while the real apps are up. Breaking the unsafe floor on purpose made `scenic_when_unsafe` fail, and restoring it made the suite pass again. `scripts/live_check.py` books one ride through the real routines when both webhooks and an https `PUBLIC_BASE_URL` are set; it does not print secrets.

## Third-party pieces

| Piece | Role |
| --- | --- |
| Google Maps JavaScript API | Live map (`maps.js`, crew driver map); `GOOGLE_MAPS_KEY` from gitignored `.env` |
| OSRM + Nominatim (OpenStreetMap) | Offline route build scripts (`scripts/build_routes.py`) |
| Dwight Burdette photos (CC BY 3.0) | Stage stand-ins; see `photos/CREDITS.md` |

## The Arb drop-off

The popular Arb pin is the Washington Heights gate (`route.json` / `places.py`: 42.28052, −83.72841). A cached direct drive from Ross is about 4 minutes. An earlier writeup recorded a 13-minute line that ended farther east near Harvard Place; that pin was replaced with the gate the local drive uses.

## Phone access

Easiest judge/demo path (no Tailscale on the phone): `python3 launch.py --practice`, then `cloudflared tunnel --protocol http2 --url http://127.0.0.1:8642`, open `https://<tunnel>/phone` in Safari. Keep the Mac awake; the tunnel hostname changes on every restart. Same-tailnet alternative: `python3 launch.py --phone` (HTTPS), or HTTP `tailscale serve --bg --http=80 http://127.0.0.1:8642` when TLS certs are unsupported — the phone needs Tailscale/MagicDNS or Safari often cannot find the host. Full commands and caveats are in `README.md`. Do not commit `.env`.
