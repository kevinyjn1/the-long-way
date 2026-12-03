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

## Try it on a phone

Mac and iPhone must be on the **same Tailscale account / tailnet**. Keep the Mac awake.

1. Start practice (or a full launch) so the customer app is on 8642 and crew on 8643:

   ```bash
   python3 launch.py --practice
   ```

2. Official phone mode tries HTTPS Tailscale certs:

   ```bash
   python3 launch.py --phone
   ```

   On some Tailscale accounts that fails with *“your Tailscale account does not support getting TLS certs”* / `CertDomains None`. If so, skip HTTPS and serve HTTP instead:

   ```bash
   tailscale serve --bg --http=80 http://127.0.0.1:8642
   # optional crew board on the phone:
   tailscale serve --bg --http=8080 http://127.0.0.1:8643
   ```

3. On the iPhone (Tailscale connected), open:

   ```
   http://<your-tailscale-dns>/phone
   ```

   Example on this machine: **http://kevins-macbook-pro.tail51ca87.ts.net/phone**

   Crew (optional): `http://<your-tailscale-dns>:8080/`

4. If the map is blank, add the Tailscale host to the Google Maps key HTTP referrers (e.g. `http://kevins-macbook-pro.tail51ca87.ts.net/*`). Put `GOOGLE_MAPS_KEY` in a gitignored `.env` copied from `.env.example`. Never commit secrets.

5. Turn proxies off when done: `python3 launch.py --phone-off`, or `tailscale serve reset`.

**Optional public fallback:** if Tailscale HTTPS is unavailable and you need a link outside the tailnet, a Cloudflare quick tunnel can front the same local ports. Those tunnels are flaky (DNS / 530). Prefer the Tailscale HTTP path above for phone demos.

## Hackathon criteria

| Rule | Where it is met |
| --- | --- |
| Two interfaces (customer + employee), each FE + BE | Customer: `customer.py` + `index.html` / `phone.html`. Crew: `crew.py` + `crew.html` |
| Two full Grok Bot workflows via webhooks | Intake + dispatch: `bot/intake.txt`, `bot/dispatch.txt`, wired in `calls.py` |
| Built with Cursor | Commit history |
| Fresh code after kickoff | Post-kickoff commits on this repo |
| Submit video + writeup (bot templates + architecture) | Demo video + [`WRITEUP.md`](WRITEUP.md) / [`WRITEUP.html`](WRITEUP.html). Recording order: [`SHOTLIST.md`](SHOTLIST.md) |

## Docs

- [`WRITEUP.md`](WRITEUP.md) — business, architecture, full bot templates, measured runs, guardrails
- [`WRITEUP.html`](WRITEUP.html) — printable browser writeup (Mermaid diagrams, Print → PDF)
- [`docs/architecture-overview.svg`](docs/architecture-overview.svg) · [`docs/intake-vs-dispatch.svg`](docs/intake-vs-dispatch.svg) — downloadable diagrams
- [`SHOTLIST.md`](SHOTLIST.md) — suggested demo recording order

## Changing a routine

One routine at a time. Wait for done before the next. Put this sentence on the clipboard, then a blank line, then the file (`bot/intake.txt`, `bot/dispatch.txt`, or `bot/standing.txt`):

```
Replace the whole instruction of this routine with the text below. Keep its webhook trigger, address and key exactly as they are, keep it active, and do not create a second routine.
```

Then in the Bot chat: name at the top → Details → the routine → Edit → click at the end of the instruction text → paste → send.
