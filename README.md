# DPX ESG Oracle

[![Live](https://img.shields.io/badge/live-esg.untitledfinancial.com-brightgreen)](https://esg.untitledfinancial.com)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

**Built by Victoria Lee Case** — founder, creator, and sole technical builder of DPX and Untitled_ LuxPerpetua Technologies, Inc.

**Live:** `https://esg.untitledfinancial.com`  
**License:** BSD 3-Clause — © 2024-2026 Victoria Case / Untitled_ LuxPerpetua Technologies, Inc.

---

## What it does

The DPX ESG Oracle aggregates sustainability data from authoritative, data-driven sources to produce real-time ESG scores. Those scores determine the ESG component of DPX settlement fees — good actors pay less, bad actors pay more, with fees redistributed to industry-specific regenerative design.

```
High ESG score (95) →  5bp fee    ✅ rewarded
Low ESG score  (30) → 70bp fee   ❌ penalized → fees fund regenerative design
```

---

## Part of the DPX product suite

| Service | Domain | Role |
|---------|--------|------|
| [Stability Oracle](https://github.com/untitledfinancial/dpx-stability-oracle) | `stability.untitledfinancial.com` | FX rates · peg defense signals |
| **ESG Oracle** | `esg.untitledfinancial.com` | ESG scores → settlement fees |
| [Compliance Oracle](https://github.com/untitledfinancial/dpx-compliance-public) | `compliance.untitledfinancial.com` | VoP · FATF R16 · AML |
| [DPX MCP Server](https://github.com/untitledfinancial/dpx-mcp) | `mcp.untitledfinancial.com` | 113 MCP tools for AI agents |

---

## Signal coverage

| Pillar | Signal type | Update frequency |
|--------|------------|-----------------|
| Environmental | Carbon emissions per capita — national and sector-level | Quarterly |
| Environmental | Atmospheric gas concentrations, temperature anomaly vs baseline | Real-time |
| Environmental | Energy production mix — renewable vs fossil share | Monthly |
| Social | Education access and attainment | Annually |
| Social | Population health outcomes | Annually |
| Governance | Inflation control and monetary stability | Monthly |
| Governance | Economic growth trajectory | Quarterly |
| Governance | Corporate regulatory disclosures and compliance filings | Real-time |

Signals drawn from authoritative, data-driven regulatory and governmental datasets. Coverage across 190+ countries. All signals fall back gracefully — scores always return, payments never block.

---

## API

**Base URL:** `https://esg.untitledfinancial.com`

### `GET /esg-score` — Current ESG scores + fee

```bash
curl https://esg.untitledfinancial.com/esg-score
```

```json
{
  "scores": {
    "environmental": 78,
    "social":        85,
    "governance":    72,
    "average":       78
  },
  "fee":        0.0022,
  "feeBps":     22,
  "updatedAt":  1747267200,
  "confidence": 0.84
}
```

### `GET /esg-score?address=0x...` — Per-entity ESG score

Used for counterparty due diligence. Also available via the Intelligence API at `intelligence.untitledfinancial.com/intelligence/esg/:address` (pay-per-call, $0.25 USDC via x402).

### `GET /health` — Health check

```json
{ "status": "ok", "lastUpdate": 1747267200 }
```

---

## Score calculation

### Three pillars

| Pillar | What it measures |
|--------|-----------------|
| Environmental (E) | Carbon emissions, atmospheric gas concentrations, temperature anomaly vs baseline, energy production mix |
| Social (S) | Education access and attainment, population health outcomes |
| Governance (G) | Monetary stability and inflation control, economic growth trajectory, corporate regulatory disclosure quality |

All raw values are normalized to 0–100. Lower-is-better metrics (emissions, inflation) are inverted. The composite ESG score is a weighted average across the three pillars.

### Fee formula

```
fee (%) = (100 − avgScore) / 100

Score 95 → 0.05% ( 5 bp)
Score 80 → 0.20% (20 bp)
Score 50 → 0.50% (50 bp)
Score 30 → 0.70% (70 bp)
```

---

## Self-calibrating architecture

The ESG Oracle uses the same adaptive architecture as the Stability Oracle:

- **Signal fingerprints** — ESG state vectors stored for scenario memory and pattern matching
- **Score ledger** — resolved predictions tracked and fed into automatic confidence calibration
- **Adaptive weights** — category weights shift automatically over time based on predictive accuracy; no manual tuning required
- **Hourly updates** — scores recompute at the top of every hour

---

## Fee redistribution

ESG fees collected from DPX settlements are redistributed:

| Destination | Share |
|-------------|-------|
| Industry-specific regenerative design | 60% |
| DPX stability reserve | 30% |
| Protocol operations | 10% |

This creates a regenerative value loop: the more a high-carbon industry uses DPX, the more it funds its own regenerative design.

---

## Integration with DPX MCP

AI agents access ESG scoring via the [DPX MCP server](https://github.com/untitledfinancial/dpx-mcp):

```
esg.score address=0x...  → live E/S/G breakdown + fee tier
```

Every settlement quote automatically incorporates the ESG fee. Agents can also call `intelligence.untitledfinancial.com/intelligence/esg/:address` directly via x402.

---

## Compliance

EU SFDR/CSRD (transaction-level ESG documentation) · GENIUS Act · MiCA · Basel III

---

## Links

- **Live API**: [esg.untitledfinancial.com](https://esg.untitledfinancial.com)
- **Per-address (x402)**: [intelligence.untitledfinancial.com/intelligence/esg/:address](https://intelligence.untitledfinancial.com)
- **MCP server**: [mcp.untitledfinancial.com](https://mcp.untitledfinancial.com)
- **Docs**: [docs.untitledfinancial.com](https://docs.untitledfinancial.com)

---

## License

BSD 3-Clause. Copyright (c) 2024-2026 Victoria Case / [Untitled_ LuxPerpetua Technologies, Inc.](https://untitledfinancial.com)
