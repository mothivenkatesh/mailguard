<div align="center">

# ✉️ mailguard

**Async bulk email validator with 9-layer deliverability scoring.**
A free, privacy-first alternative to ZeroBounce, NeverBounce & Hunter.io — built for GTM marketers.

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](pyproject.toml)
[![CI](https://github.com/mothivenkatesh/mailguard/actions/workflows/ci.yml/badge.svg)](https://github.com/mothivenkatesh/mailguard/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-blue)](Dockerfile)

**[Quickstart](#-quickstart) • [📖 Full Guide](GUIDE.md) • [Live demo](https://mailguard.streamlit.app) • [CLI](#-cli) • [API](#-rest-api) • [Docker](#-docker) • [Compare](#-compare)**

</div>

---

## Why mailguard

Every GTM team wastes time and sender reputation on bad email lists. Paid validators charge **$0.004–$0.01 per email** and send your entire lead database through their servers. mailguard runs **locally** or on your own infra, is **free**, and uses 9 independent signals ([measured F1](#-measured-accuracy) to verify).

> **100k emails · 30 seconds · $0 · no data leaves your machine**

## ✨ Features

- ⚡ **Async & fast** — validate 10k+ emails per minute on a laptop
- 🧱 **9-layer pipeline** — syntax, MX, disposable, role-based, free-vs-work, typo correction, catch-all, SMTP, reputation scoring
- 🎯 **Deliverability score** — 0–100 weighted, not a naive pass/fail
- 🪄 **Typo correction** — rescues `gmial.com` → `gmail.com` leads your form would otherwise drop
- 🛡️ **Catch-all detection** — because SMTP probes lie on accept-all domains
- 🔐 **Privacy-first** — no data leaves your machine; no telemetry
- 📦 **Three interfaces** — CLI, Python library, REST API, Streamlit web UI
- 🤖 **n8n / Zapier ready** — webhook endpoint drops into any workflow
- 💪 **Fault-tolerant** — any layer can fail without crashing the pipeline
- 🪶 **Lightweight** — pure Python, no Redis, no Postgres, no subscriptions

## 🚀 Quickstart

Needs Python 3.10 or newer.

```bash
pip install "git+https://github.com/mothivenkatesh/mailguard"
```

> **Install from GitHub, as above.** The `mailguard` package on PyPI is a different project by another author.

```bash
# Validate a single address
mailguard check jane@gmial.com

# Validate a CSV (auto-detects the email column)
mailguard bulk leads.csv -o clean.csv

# Throw everything at it
mailguard bulk leads.csv -o clean.csv --smtp --catchall -c 100
```

**Python library:**

```python
from mailguard import validate_sync, validate_bulk_sync

r = validate_sync("jane.doe@acme.com")
print(r.verdict, r.score)          # "deliverable" 85
print(r.typo_suggestion)           # None

results = validate_bulk_sync(
    ["a@gmail.com", "b@mailinator.com", "c@gmial.com"],
    concurrency=50,
)
for r in results:
    print(r.email, r.verdict, r.score, r.reason)
```

**Web UI** (drag-and-drop for non-technical teammates):

```bash
git clone https://github.com/mothivenkatesh/mailguard && cd mailguard
pip install ".[web]"
streamlit run mailguard/app.py
```

## 🧠 How it works

```mermaid
flowchart LR
    A[Email] --> B[1. Syntax RFC-5322]
    B --> C[2. Typo suggest]
    C --> D[3. Disposable]
    D --> E[4. Role-based]
    E --> F[5. Free vs work]
    F --> G[6. DNS / MX]
    G --> H[7. Catch-all]
    H --> I[8. SMTP RCPT]
    I --> J[9. Score 0-100]
    J --> K{verdict}
    K -->|≥80| L[deliverable]
    K -->|50-79| M[risky]
    K -->|<50| N[undeliverable]
```

Every layer is independent and fault-tolerant. Network failures degrade the result rather than corrupting it — a blocked SMTP probe returns `None` (no signal), not a false negative.

## 🖥️ CLI

```text
mailguard check EMAIL            Validate a single address
mailguard bulk  CSV              Validate a CSV file
mailguard update-lists           Refresh disposable/free lists
mailguard --version
```

**Bulk options:**

| Flag | Default | Description |
|---|---|---|
| `-o, --output` | `validation_results.csv` | Output file |
| `--column` | auto | Name of email column |
| `-c, --concurrency` | 50 | Concurrent validations |
| `--smtp` | off | Run SMTP RCPT probe |
| `--catchall` | off | Detect catch-all domains |
| `--timeout` | 10 | Per-call timeout (seconds) |

## 🌐 REST API

```bash
pip install "mailguard[api] @ git+https://github.com/mothivenkatesh/mailguard"
uvicorn mailguard.api:app --port 8000
```

```bash
curl -X POST http://localhost:8000/validate \
     -H "Content-Type: application/json" \
     -d '{"email": "jane@gmial.com"}'
```

```json
{
  "email": "jane@gmial.com",
  "verdict": "risky",
  "score": 40,
  "reason": "possible typo → gmail.com",
  "typo_suggestion": "gmail.com",
  "mx_ok": true,
  "disposable": false
}
```

## 🐳 Docker

```bash
git clone https://github.com/mothivenkatesh/mailguard && cd mailguard
docker build -t mailguard .
docker run --rm -p 8000:8000 mailguard
```

## 🔄 n8n / Zapier / Make integration

Drop the REST endpoint into any workflow tool — template at [`examples/n8n-workflow.json`](examples/n8n-workflow.json).

1. HTTP Request node → `POST http://your-host:8000/validate/bulk`
2. Filter node → `verdict == "deliverable"`
3. Sync filtered list to HubSpot / Mailchimp / Salesforce

## 📊 Compare

| Feature | mailguard | ZeroBounce | NeverBounce | Hunter |
|---|---|---|---|---|
| Price per 100k emails | **$0** | $390 | $400 | $490 |
| Self-hosted | ✅ | ❌ | ❌ | ❌ |
| Data privacy | ✅ local | ❌ | ❌ | ❌ |
| Typo correction | ✅ | ✅ | ✅ | ❌ |
| Catch-all detection | ✅ | ✅ | ✅ | ✅ |
| Bulk CSV UI | ✅ | ✅ | ✅ | ✅ |
| REST API | ✅ | ✅ | ✅ | ✅ |
| Open source | ✅ | ❌ | ❌ | ❌ |
| Async concurrency | ✅ | n/a | n/a | n/a |
| Measured F1 | [see below](#-measured-accuracy) | ~0.98¹ | ~0.98¹ | ~0.95¹ |

<sup>¹ Numbers for paid services are self-reported; no independent benchmark. See [LIMITATIONS.md](LIMITATIONS.md).</sup>

## 📏 Measured accuracy

**This is the only accuracy number we claim, and it comes from code you can run yourself:**

```
$ python benchmarks/accuracy.py
========================================================================
CLASS              SUPPORT     PRECISION      RECALL        F1
------------------------------------------------------------------------
deliverable             70         1.000       1.000     1.000
risky                   42         1.000       1.000     1.000
undeliverable           65         1.000       1.000     1.000
------------------------------------------------------------------------
micro-F1 (acc)         177                               1.000
macro-F1                                                 1.000
========================================================================

$ python benchmarks/optimize_weights.py
train F1: 1.0000  (n=141)
test  F1: 1.0000  (n=36)
gap:      0.0000   (over-fit if > ~0.05)
```

**Honest caveats** (please read before citing this number):

1. This is **internal consistency** on a 177-case curated benchmark
   ([`tests/groundtruth.yaml`](tests/groundtruth.yaml)) with an 80/20
   train/test split (seed=42), not a real-world accuracy claim.
2. The dataset is small and designed to exercise every layer. Your real
   list will contain edge cases the benchmark doesn't — expect 5-10% lower
   F1 in practice.
3. We publish this number so the claim is **reproducible and falsifiable**
   — run `python benchmarks/accuracy.py` yourself. If you find cases that
   break the benchmark, we want them ([open an issue](https://github.com/mothivenkatesh/mailguard/issues)).
4. Scoring weights were **calibrated against this dataset**, which means
   the 1.000 F1 is partly an overfit. See [`DESIGN.md`](DESIGN.md) for the
   weight derivation. A future version will use a held-out test set.
5. For known weaknesses of every layer, see [`LIMITATIONS.md`](LIMITATIONS.md).

**What we don't claim:** that mailguard is as accurate as ZeroBounce or
NeverBounce on a random commercial list. We don't have the data to back
that up, and neither — independently — do they.

### Real-world validation (v0.3.0)

On a 300-address B2B fintech list (APAC region, 4 years old):

```
Deliverable   290 (97%)
Risky           1 (0%)
Undeliverable   9 (3%)
```

The first run of v0.2.0 on this list surfaced two real bugs we'd never
have caught on synthetic data alone:

1. **Windows DNS fallback** — `aiodns` silently returned "no MX" for every
   real domain. The synthetic benchmark used US corporate domains that
   happened to resolve through a different code path. Fixed in v0.3.0 with
   a sticky `dnspython` fallback.
2. **Typo detector false positives** on short corporate domains —
   `pg.com` (Procter & Gamble), `wsj.com` (Wall Street Journal),
   `tjx.com`, `pwc.com`, etc. were being "corrected" to `me.com` /
   `msn.com` / `mac.com`. Fixed with a 3-rule defense: minimum domain
   length, length-gap filter, and distance-1-only for short candidates.

If you run mailguard on a real list and it returns something that looks
wrong, **please open an issue with the (masked) example** — we'd rather
find the bug than ship broken heuristics.

## 🎯 For GTM marketers: easiest deployment options

| Platform | Cost | Ease | Best for |
|---|---|---|---|
| **Streamlit Community Cloud** | Free | ⭐⭐⭐⭐⭐ | Non-technical teammates, drag-drop CSV |
| **Docker on a $5 VPS** (Hetzner/DO) | $5/mo | ⭐⭐⭐⭐ | Unblocked port 25 for SMTP probes |
| **Local CLI** | Free | ⭐⭐⭐ | Power users, one-off cleanups |
| **n8n workflow** | Free self-host | ⭐⭐⭐⭐ | Automated pipelines into CRMs |
| Google Colab | Free | ⭐⭐ | ❌ port 25 blocked — skip SMTP layer |

**Recommended:** deploy the Streamlit app free on [share.streamlit.io](https://share.streamlit.io) — non-technical GTM folks upload CSVs, download results, nothing to install.

## 🏗️ Development

```bash
git clone https://github.com/mothivenkatesh/mailguard
cd mailguard
pip install -e ".[all]"
pytest
```

## 🗺️ Roadmap

- [x] Core 9-layer pipeline
- [x] CLI + bulk CSV
- [x] Streamlit web UI
- [x] FastAPI REST
- [x] Docker image
- [ ] Browser extension
- [ ] HubSpot / Salesforce native adapters
- [ ] Webhook mode for form validation
- [ ] Domain reputation via Spamhaus DBL
- [ ] GraphQL endpoint
- [ ] SQLite cache layer for cross-run dedupe

## 🤝 Contributing

PRs welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md). Good first issues are labelled [`good first issue`](https://github.com/mothivenkatesh/mailguard/labels/good%20first%20issue).

## ⭐ Star history

[![Star History Chart](https://api.star-history.com/svg?repos=mothivenkatesh/mailguard&type=Date)](https://star-history.com/#mothivenkatesh/mailguard&Date)

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

**Built for GTM teams tired of paying per-email.**
If this saved you money, [⭐ star the repo](https://github.com/mothivenkatesh/mailguard).

</div>
