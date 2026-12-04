# 0004: Run on the Beelink at home; use a free Oracle VM only as Groww's static IP

- Status: proposed
- Date: 2026-12-04

## Context

- The owner bought a Beelink Mini S12 Pro (Intel N100, 16 GB RAM, 512 GB SSD,
  x86-64). The old plan used an Oracle Always Free ARM VM for production.
- Groww only accepts orders from a whitelisted static IP (SEBI rule); a primary
  and a backup IP can be added. Source: Groww blog, 2 Sep 2026,
  <https://groww.in/blog/static-ip-api-trading-setup>.
- The home uses shared building Wi-Fi, so there is no own static IP. Mobile data
  is not suitable. The owner prefers no subscriptions.
- Oracle Always Free gives two AMD micro VMs (1 GB RAM, one public IP each) and
  Ampere A1 up to 2 OCPU / 12 GB (cut from 4/24 on 15 Jun 2026).
  Source: <https://docs.oracle.com/iaas/Content/FreeTier/resourceref.htm>.

## Options considered

1. Everything on an Oracle VM (old plan). Free, static IP, but the new mini PC
   sits unused and local Whisper/embeddings get only 1-2 cores.
2. Everything on the Beelink, plus a static-IP ISP. Needs building approval and
   a monthly fee.
3. Everything on the Beelink; Groww order traffic only leaves through a WireGuard
   tunnel to a free Oracle micro VM. Chosen (proposed).
4. Everything on the Beelink; a paid VPS (about 40-60 kr/month) as the exit.
   Fallback if Oracle fails.

## Decision

Option 3:

```
Beelink (bot, agent, SQLite, RAG, Whisper)
  └─ Groww client only, via HTTPS proxy ─► WireGuard (Beelink dials out)
       └─► Oracle Always Free micro VM (home region Stockholm) ─► Groww API
```

- The Beelink opens no inbound ports. It dials out to Telegram, Claude, Google
  and the WireGuard peer.
- On the Oracle VM: WireGuard listens on one UDP port; the proxy listens only on
  the WireGuard interface. SSH with keys only.
- Only the Groww client uses the proxy. Everything else goes out directly.
- Images are built for amd64 (CI already builds on amd64 runners).

## Consequences

- To verify before H4: whether Groww's read-only calls also need the
  whitelisted IP, and whether a free reserved public IP is still offered. Until
  then, keep the micro VM running so its public IP does not change.
- Oracle may reclaim idle Always Free instances; watch for warning emails.
- If the tunnel is down, trading tools fail closed with a clear message; the
  rest of the bot keeps working.
- Rollback: set `TRADING_ENABLED=false`; nothing else depends on the VM.
