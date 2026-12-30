# FakturLint GitHub Action & CLI

Validate **EN 16931**, **XRechnung 3.0.2 (`BR-DE-*`)**, **ZUGFeRD 2.3 (Factur-X)**, and **Peppol BIS 3.0** e-invoices directly in GitHub Actions CI/CD or locally from the command line — zero runtime dependencies, instant deterministic checks, bilingual **EN/DE** diagnostics, and **SARIF 2.1.0** output for GitHub Code Scanning.

Built for teams preparing for **Germany's mandatory B2B e-invoicing issuance (§ 14 UStG) taking effect January 1, 2027**.

- **Web Validator (Zero-Storage):** https://fakturlint-web.fakturlint-api.workers.dev
- **Error Code Reference (e.g. `BR-DE-15`):** https://fakturlint-web.fakturlint-api.workers.dev/errors/BR-DE-15
- **Compliant Invoice Generator:** https://fakturlint-web.fakturlint-api.workers.dev/generator
- **REST API & MCP Docs:** https://fakturlint-api.fakturlint-api.workers.dev/docs
- **Pricing & Managed API Plans:** https://fakturlint-web.fakturlint-api.workers.dev/pricing

---

## Quick Start (GitHub Action)

```yaml
name: Validate E-Invoices
on: [push, pull_request]

jobs:
  fakturlint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate XRechnung 3.0.2 XML
        uses: Codesensitive/fakturlint-action@v0.1.0
        with:
          file: fixtures/invoice.xml
          profile: xrechnung-3.0
          format: pretty
          lang: en
```

### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `file` | Yes | — | Path to XML or ZUGFeRD PDF/A-3 invoice file |
| `profile` | No | `xrechnung-3.0` | `en16931`, `xrechnung-3.0`, `zugferd-en16931`, `zugferd-xrechnung`, `peppol-bis-3.0` |
| `format` | No | `sarif` | `pretty`, `json`, or `sarif` |
| `lang` | No | `en` | `en` or `de` (applies to `pretty` output) |

### Outputs

| Output | Values | Description |
| --- | --- | --- |
| `verdict` | `ALLOW` \| `BLOCK` | Exits `0` on `ALLOW`, `1` on `BLOCK` |

---

## GitHub Code Scanning (SARIF 2.1.0)

```yaml
jobs:
  einvoice-sarif:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - name: Run FakturLint (SARIF)
        id: lint
        continue-on-error: true
        run: |
          node path/to/dist/bin.cjs check fixtures/invoice.xml \
            --profile xrechnung-3.0 \
            --format sarif > fakturlint.sarif
      - name: Upload SARIF report
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: fakturlint.sarif
```

---

## Standalone CLI Usage

The bundled `dist/bin.cjs` runs on Node.js 20+ with zero `npm install`:

```bash
# Validate an invoice (English or German output)
node dist/bin.cjs check invoice.xml --profile xrechnung-3.0 --format pretty --lang de

# Auto-repair supported issues and write output XML
node dist/bin.cjs check broken.xml --profile xrechnung-3.0 --repair fixed.xml

# Explain any EN 16931 / XRechnung / Peppol / ZUGFeRD rule
node dist/bin.cjs explain BR-DE-15 --lang de

# Convert between UBL, CII, ZUGFeRD PDF/A-3, and canonical JSON
node dist/bin.cjs convert invoice.xml --to cii --out invoice-cii.xml --profile xrechnung-3.0
```

---

## Deutsch — Kurzübersicht (§ 14 UStG E-Rechnungspflicht ab 01.01.2027)

Mit der **FakturLint GitHub Action** prüfen Sie **XRechnung 3.0.2 (`BR-DE-*`)**, **ZUGFeRD 2.3 (Factur-X)**, **EN 16931** und **Peppol BIS 3.0** automatisch in jeder CI/CD-Pipeline:

- **Keine externen Laufzeit-Abhängigkeiten** (`dist/bin.cjs` gebündelt für Node.js 20+)
- **Zero-Storage-Validierung** — Rechnungsdaten verlassen Ihren CI-Runner nicht
- **Zweisprachige Fehlermeldungen (DE/EN)** inkl. XPath, `BT-*`-Referenz und Korrekturhinweis
- **Direkte Verlinkung zu allen 100 Fehlercode-Referenzseiten**, z. B. [`BR-DE-15` (Leitweg-ID)](https://fakturlint-web.fakturlint-api.workers.dev/errors/BR-DE-15)

Weitere kostenlose Online-Werkzeuge:
- Web-Validator: https://fakturlint-web.fakturlint-api.workers.dev
- Rechnungsgenerator: https://fakturlint-web.fakturlint-api.workers.dev/generator
- REST-API & OpenAPI/MCP-Dokumentation: https://fakturlint-api.fakturlint-api.workers.dev/docs
- Tarife für Managed API & Auto-Repair: https://fakturlint-web.fakturlint-api.workers.dev/pricing

## License

MIT — see [LICENSE](./LICENSE).
