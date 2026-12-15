# Flea Circus — Participant & Admin Guide

Live interactive guide for **Flea Circus** (`fleacircus.dev`), the governed multi-agent theme park demo for QCon AI NY 2026 (*"Don't Build Agents, Summon Them"*).

- **Live Guide (GitHub Pages):** https://adityavkk.github.io/fleacircus/
  - [Participant Guide](https://adityavkk.github.io/fleacircus/#participant)
  - [Admin / Presenter Guide](https://adityavkk.github.io/fleacircus/#admin)
- **Join Live Park:** https://fleacircus.dev/join *(pre-DNS fallback: https://34.86.217.158.sslip.io/join)*

## Participant Quick Start
1. Open `/join` on your phone (no login required).
2. Enter your first name and choose a role (**Coaster Builder**, **Ride Builder**, **Concession Builder**, **Park Landscaper**, or **Park Guest**).
3. Tap a suggestion chip or type any build request — drag with 1 finger to pan, pinch with 2 fingers to zoom, and tap **Receipt** on any action to inspect its signed policy verdict.
4. Watch for highlighted **Mission** chips when Park Boss delegates an urgent fix directly to your phone.

## Admin / Presenter Quick Reference
- **Views:** `/broadcast` (40-ft stage screen), `/console` (operator control deck), `/join` (public audience view), `/park` (full-screen park). Presenter views use HTTP Basic Auth configured in `/opt/pier17/.env`.
- **Stage Hotkeys (`/broadcast`):** `1`–`4` slides, `F` failover demo, `Space`/`R` pause or rotate, `Esc` exit Grand Finale.
- **Park Boss Delegation:** Click **Delegate** on any Boss work order in `/broadcast` (or use `/console`) to assign a live attendee (`No lock`, `Lock agent`, or `Freeze park`) or click **Bot** to resolve immediately. Auto-delegation fires after 20s; agent locks auto-expire after 90s with 1-click **Unlock** / **Take over (Bot)**.
- **Switch Domain to `fleacircus.dev`:** Point `A @ -> 34.86.217.158` (DNS only / no proxy), then run `./deploy/gcp/set-domain.sh fleacircus.dev`.
