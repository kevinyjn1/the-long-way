# The Long Way

Scenic campus rides from the Ross School of Business. When a rider has spare minutes, Grok sends them the long way — Kerrytown, the river, the Arb — instead of the shortest path. When they do not, they go direct. The fare is set by the app (`pricing.py`), never by Grok.

A customer books on the phone UI. Grok acts as the office manager: intake returns priced options (or one clarifying ask); after the rider picks, dispatch assigns a free driver or holds. The crew board and that driver's phone update from Grok's callbacks. The apps check the answer; they do not invent the options, the driver, or the pickup time.

## Run locally

```bash
cp .env.example .env   # fill GOOGLE_MAPS_KEY (and webhook lines for live Grok)
python3 launch.py
```

| Surface | URL / port |
| --- | --- |
| Customer | http://127.0.0.1:8642 |
| Crew | http://127.0.0.1:8643 |
| Callbacks (Grok POST target) | http://127.0.0.1:8644 |
| Both on one stage | http://127.0.0.1:8642/stage |
| Phone-shaped customer UI | http://127.0.0.1:8642/phone |

Practice mode (local pretend Grok, no live webhooks):

```bash
python3 launch.py --practice
```

Same ports. Ledger is a temporary practice SQLite file. Useful for UI demos when you do not want to spend Bot runs.

`python3 scripts/check.py` runs the contract suite with a pretend Grok on free ports. It can run while the real apps are up.

## Live Grok (not practice)

| | Practice (`--practice`) | Live (`python3 launch.py`) |
| --- | --- | --- |
| Grok | Local pretend server | Your real Grok Bot webhook routines |
| Ledger | Temporary `data/practice.sqlite` | Persistent ledger |
| Callbacks | Loopback only | HTTPS tunnel → port **8644** (`PUBLIC_BASE_URL`) |
| Spends Bot runs | No | Yes |

Live needs secrets in the gitignored `.env` on disk (never paste them into chat). Copy from `.env.example` if needed.

### Checklist — wire Kevin’s Bot, then start live

1. Open these local files: `bot/standing.txt`, `bot/intake.txt`, `bot/dispatch.txt`, and `.env`.
2. In the Grok Bot UI, paste `bot/standing.txt` into standing instructions.
3. Create or update two webhook routines from `bot/intake.txt` and `bot/dispatch.txt` (one routine at a time; see [Changing a routine](#changing-a-routine)).
4. From each routine, copy the POST URL and bearer/key into `.env` as `GROK_INTAKE_WEBHOOK_URL` / `GROK_INTAKE_BEARER` and `GROK_DISPATCH_WEBHOOK_URL` / `GROK_DISPATCH_BEARER`.
5. Stop practice if it is holding 8642–8644 (`python3 launch.py --practice` must not be running for live).
6. Start live: `python3 launch.py` (no `--practice`). It brings up customer **8642**, crew **8643**, callbacks **8644**, and writes an https `PUBLIC_BASE_URL` tunnel aimed at **8644**.
7. Confirm: `python3 scripts/live_check.py` (exits 2 if any of those five env values are empty or `PUBLIC_BASE_URL` is not https).

Phone URL for live is still `http://127.0.0.1:8642/phone` locally. For a phone over the internet, tunnel **8642** separately (same Cloudflare pattern as practice); that customer tunnel is not the same as the callback `PUBLIC_BASE_URL` on **8644**.

If the five live env lines are empty, live cannot start — fill `.env` on disk first. Do not invent webhook URLs.

## Try it on a phone

**Easiest path for judges / demos (no Tailscale on the phone):** run practice on the Mac, put a Cloudflare quick tunnel in front of port 8642, open `https://<tunnel>/phone` in Safari. The Mac must stay awake.

### 1. Practice + Cloudflare (recommended)

Terminal A — start the local pretend-Grok apps (customer on 8642):

```bash
python3 launch.py --practice
```

Terminal B — public HTTPS tunnel to that customer port (`http2` is more reliable on some networks):

```bash
cloudflared tunnel --protocol http2 --url http://127.0.0.1:8642
```

Cloudflared prints a URL like `https://<random-words>.trycloudflare.com`. On the phone (any network), open:

```
https://<random-words>.trycloudflare.com/phone
```

That URL changes every time you restart the tunnel. Leave both terminals running for the demo.

Do **not** commit a live `*.trycloudflare.com` hostname. Anyone with that URL can hit `/api/config` and read your Maps key while the tunnel is up. Paste the printed URL into Messages / Notes for the demo, not into git.

### 2. Tailscale alternative (same tailnet)

Mac and iPhone must be on the **same Tailscale account / tailnet**, with Tailscale connected (MagicDNS) on the phone. Otherwise Safari often shows “server can’t be found.”

1. Start practice: `python3 launch.py --practice`
2. Official HTTPS phone mode:

   ```bash
   python3 launch.py --phone
   ```

   This fails on accounts that cannot mint Tailscale TLS certs (*“your Tailscale account does not support getting TLS certs”* / `CertDomains None`). Use HTTP serve instead:

   ```bash
   tailscale serve --bg --http=80 http://127.0.0.1:8642
   # optional crew board:
   tailscale serve --bg --http=8080 http://127.0.0.1:8643
   ```

3. On the iPhone (Tailscale connected), open:

   ```
   http://<your-tailscale-magicdns-name>/phone
   ```

   Crew (optional): `http://<your-tailscale-magicdns-name>:8080/`  
   Use the MagicDNS name Tailscale shows for this Mac — do not commit that hostname to git.

4. Tear down: `python3 launch.py --phone-off`, or `tailscale serve reset`.

### Caveats

- Keep the **Mac awake** (and both practice + tunnel / serve processes running).
- `--practice` uses a **pretend Grok** and a temporary practice ledger — fine for UI demos, not live Bot webhooks.
- Maps need `GOOGLE_MAPS_KEY` in a gitignored `.env` (copy from `.env.example`). For Cloudflare or Tailscale hosts, add those origins to the key’s HTTP referrers if the map is blank. Never commit secrets.
- Cloudflare quick-tunnel hostnames are ephemeral; do not treat any printed `*.trycloudflare.com` URL as permanent.

## Hackathon criteria

| Rule | Where it is met |
| --- | --- |
| Two interfaces (customer + employee), each FE + BE | Customer: `customer.py` + `index.html` / `phone.html`. Crew: `crew.py` + `crew.html` |
| Two full Grok Bot workflows via webhooks | Intake + dispatch: `bot/intake.txt`, `bot/dispatch.txt`, wired in `calls.py` |
| Built with Cursor | Commit history |
| Fresh code after kickoff | Post-kickoff commits on this repo |
| Submit video + writeup (bot templates + architecture) | Demo video + [`WRITEUP.md`](WRITEUP.md) / [`WRITEUP.html`](WRITEUP.html). Recording order: [`SHOTLIST.md`](SHOTLIST.md) |

## Docs

- [`WRITEUP.md`](WRITEUP.md) — scoring map, business, architecture, Live vs practice, full bot templates, measured runs, guardrails
- [`WRITEUP.html`](WRITEUP.html) — printable browser writeup (Mermaid diagrams, Print → PDF)
- [`docs/architecture-overview.svg`](docs/architecture-overview.svg) · [`docs/intake-vs-dispatch.svg`](docs/intake-vs-dispatch.svg) — downloadable diagrams
- [`SHOTLIST.md`](SHOTLIST.md) — suggested demo recording order

## Changing a routine

One routine at a time. Wait for done before the next. Put this sentence on the clipboard, then a blank line, then the file (`bot/intake.txt`, `bot/dispatch.txt`, or `bot/standing.txt`):

```
Replace the whole instruction of this routine with the text below. Keep its webhook trigger, address and key exactly as they are, keep it active, and do not create a second routine.
```

Then in the Bot chat: name at the top → Details → the routine → Edit → click at the end of the instruction text → paste → send.
