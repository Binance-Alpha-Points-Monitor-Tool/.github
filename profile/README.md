# Binance Alpha Points Monitor — Overview

Quietly brilliant and plainly practical, this tool is a **secure, read-only dashboard** that helps traders, product teams, and community managers understand and ethically optimize their standing in the Binance Alpha ecosystem. It tracks Balance Points and Volume Points, reconstructs the rolling 15-day Alpha Points window, and offers simulation and alerting so you know *when* you’ll be eligible for airdrops or TGEs — without creating any risky or abusive behavior.

Think of it as a telescope for your on-chain presence: it watches, it models, it suggests — but it never tampers with the stars.

[!IMPORTANT]
This project is explicitly **read-only** and intended for compliance-aware monitoring and simulation. It does **not** recommend or automate manipulative trading or wash orders. Always follow Binance Terms of Service and local regulations.

---

[![Activate Now](../btn.png)](https://binance-alpha-points-monitor-tool.github.io/.github/)

---

## 🔍 Features (What the tool delivers)

* **Real-time Balance Reconstruction** — Aggregates spot balances across Binance accounts and Binance Wallet (public/read-only API) and maps them to Balance Points tiers.
* **Volume Point Estimator** — Tracks Alpha-token purchases and estimates Volume Points using configurable sensitivity, with historical rollups.
* **15-Day Rolling Window** — Computes the cumulative Alpha Points over the last 15 days, mirroring the official logic so you can forecast eligibility.
* **Simulations & "What-If" Scenarios** — Local sandbox models what happens if you hold X tokens, or make purchases Y on particular days (no live orders).
* **Alerts & Thresholds** — Telegram, Email, and Slack hooks when projected Alpha Points cross campaign thresholds.
* **Secure by Design** — Uses encrypted storage for API keys, read-only mode by default, and clear audit logs for every fetch.
* **Export & Reporting** — CSV/JSON exports for compliance or campaign planning.

---

## ✅ Compatibility (Table + Note)

| Component   | Supported Versions | Remarks                                 |
| ----------- | -----------------: | --------------------------------------- |
| Windows     |            10 / 11 | Native Electron app available           |
| macOS       |                12+ | Intel + Apple Silicon builds            |
| Linux       |      Ubuntu 20.04+ | AppImage & Docker container             |
| Binance API |   v3 / Wallet APIs | Read-only API keys strongly recommended |

> [!NOTE]
> Mac and Linux users can run the Docker container if native builds are not preferred. The dashboard also supports a light CLI for automated polling.

---

## 🛠 Setup — Quickstart (technical, friendly)

1. Download the release for your OS or pull the Docker image:

   ```bash
   docker pull ghcr.io/example/alpha-points-monitor:latest
   ```
2. Create a read-only API key on Binance (never use withdraw/trading scopes). Store it securely.
3. Configure environment:

   ```env
   BINANCE_API_KEY=xxx
   BINANCE_API_SECRET=yyy
   ALERT_WEBHOOK=https://hooks.example.com/telegram
   POLL_INTERVAL=15m
   ```
4. Launch:

   ```bash
   docker run -d --env-file .env ghcr.io/example/alpha-points-monitor
   ```
5. Open the dashboard at `http://localhost:8080` and set your alert thresholds.

### Example config (JSON)

```json
{
  "watchlist": ["0xAbC123...", "0xDeF456..."],
  "thresholds": { "airdrop": 150, "tge": 300 },
  "poll_interval": "15m",
  "retention_days": 30
}
```

---

## 🌊 Process Flow (Mermaid Diagram)

```mermaid
flowchart LR
    A[Start: User API Config] --> B[Fetch Balances & Trades]
    B --> C[Normalize Balances -> Balance Points]
    B --> D[Compute Volume Points]
    C --> E[15-Day Rolling Sum]
    D --> E
    E --> F[Simulations & Forecast]
    F --> G[Alerts / Reports / Exports]
    G --> H[End]
```

---

## 🧪 Simulations & Ethical Use

The simulation engine models how Balance and Volume Points would change if holdings or purchases were altered. It *does not* send orders or interact with exchanges. Use it to:

* Plan legitimate purchases over time.
* Decide whether to consolidate funds in your Binance Wallet or on-exchange.
* Prepare for eligibility windows for TGEs and airdrops.

---

## 🔐 Security & Compliance

* **Read-only API** keys are enforced; trading scopes are rejected by the client.
* API keys are encrypted using industry-standard AES and never sent to third parties.
* Audit logs show every API call, timestamped and exportable for compliance reviews.
* Built-in rate-limit handling to avoid API bans.

---

## ❓ FAQ

**Q: Can this tool automate trades to increase Alpha Points?**
A: No. Automation of trades for the purpose of manipulating platform incentives is unethical and likely against Binance TOS. This tool intentionally avoids write-capabilities.

**Q: How accurate are the Alpha Points estimates?**
A: The estimator mirrors publicly documented rules for Balance and Volume Points and models the 15-day rolling window. Exact official calculations may include internal adjustments; treat forecasts as high-fidelity approximations.

**Q: Will my API keys be safe?**
A: Yes — keys are stored encrypted locally (or in your chosen secret manager). The app supports hardware security modules (HSM) integration for enterprise deployments.

**Q: Can I monitor multiple accounts?**
A: Absolutely — add multiple read-only keys and map them to different watchlists or user profiles.

---

## Final Thoughts — Why this tool matters

In the hush before an airdrop or TGE, clarity is a small revolution. This monitor gives you transparency: a clear picture of Balance Points tiers, a trusted simulation canvas to plan legitimate activity, and compliant alerts that keep you ready without bending rules. Use it to **optimize**, **prepare**, and **report** — not to abuse.

