# lfazliev

I run self-hosted **LiveKit** and **Jitsi** deployments in production — for EU and
regulated teams (telehealth, notarization, legal) that need media *and* telemetry
to stay inside their own jurisdiction, and for high-volume products where
per-minute cloud pricing stops making sense.

**What I fix**

- **Sizing & scaling** — SFU capacity planning, load testing against real room
  shapes, Kubernetes that doesn't fight WebRTC (host networking, per-node pods,
  graceful drains)
- **Production incidents** — memory leaks (goroutine / agent worker buffers),
  SIP↔WebRTC latency, TURN/ICE failures on enterprise networks
- **Observability** — Prometheus alerts that page you *before* users notice:
  RSS slope, join-time p95 from synthetic probes, ICE/TURN failure rate

**Work with me** — fixed-scope production audits, EU-jurisdiction deployments,
ops retainers with SLA → [fazliev.com](https://fazliev.com)

**Read** — [Self-Hosting LiveKit in Production: 2026 Ops Guide](https://fazliev.com/blog/livekit-production-guide)

Background: 3.5+ years building e-commerce and real-time SaaS
(Node/Go, Vue/React, WebRTC/LiveKit).

📫 lenar@fazliev.com · [Telegram](https://t.me/lfazliev)
