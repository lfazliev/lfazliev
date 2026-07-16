# lfazliev

LiveKit/WebRTC production ops is my lane: production audits, EU-jurisdiction
deployments and ops retainers, for EU and regulated teams (telehealth,
notarization, legal) that need media *and* telemetry to stay inside their own
jurisdiction, and for high-volume products where per-minute cloud pricing
stops making sense.

Where that comes from: two years of LiveKit/WebRTC in production (Cloud: app,
SIP, egress) on a video product with per-minute billing, plus a self-hosted
lab that every claim in my public repos is verified against.

**What I fix**

- **Sizing & scaling** — SFU capacity planning, load testing against real room
  shapes, Kubernetes that doesn't fight WebRTC (host networking, per-node pods,
  graceful drains)
- **Production incidents** — memory leaks (goroutine / agent worker buffers),
  SIP↔WebRTC latency, TURN/ICE failures on enterprise networks
- **Observability** — Prometheus alerts that page you *before* users notice:
  RSS slope, ICE/TURN failure rate, server-side join p95
  ([rules + metrics inventory](https://github.com/lfazliev/livekit-prometheus-alerts),
  promtool-tested against a live server)

**Work with me** — fixed-scope production audits, EU-jurisdiction deployments,
ops retainers with SLA → [fazliev.com](https://fazliev.com)

**Read** — [Self-Hosting LiveKit in Production: 2026 Ops Guide](https://fazliev.com/blog/livekit-production-guide)

Background: 3.5+ years building e-commerce and real-time SaaS
(Node/Go, Vue/React, WebRTC/LiveKit).

📫 lenar@fazliev.com · [Telegram](https://t.me/lfazliev)
