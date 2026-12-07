# ParityKite — EU Pay Transparency (Directive 2023/970) CLI & GitHub Action

Offline, zero-upload gender pay gap calculator and Directive (EU) 2023/970 Article 9 & 10 reporting workbench for HR/People Analytics teams and CI pipelines.

- **Web Workbench (Zero-Upload, No Signup)**: https://paritykite.cairnkithq.com/
- **Sample HTML Filing Report (180 Workers)**: https://paritykite.cairnkithq.com/sample-report
- **Sample A4 Filing Pack PDF**: https://paritykite.cairnkithq.com/sample-filing-pack.pdf
- **Sample Article 7 Response Letter PDF**: https://paritykite.cairnkithq.com/sample-article7-letter.pdf
- **EU 27 Member State 2027 Reporting Guides**: https://paritykite.cairnkithq.com/eu
- **Article 9 Metric Calculation Guides**: https://paritykite.cairnkithq.com/metrics
- **Employer Compliance Guides (Articles 5, 7 & 10)**: https://paritykite.cairnkithq.com/guides
- **npm Package**: https://www.npmjs.com/package/@cairnkithq/paritykite-cli

## Quick Start (Zero-Dependency CLI)

Requires Node.js 20 or later. Runs 100% locally with zero network uploads.

```bash
npx --yes @cairnkithq/paritykite-cli init-sample payroll.xlsx
npx --yes @cairnkithq/paritykite-cli analyze payroll.xlsx --format json --out report.json
npx --yes @cairnkithq/paritykite-cli analyze --sample --format markdown --fail-on-5pct
```

## GitHub Action Usage

Use the built-in 180-worker synthetic sample dataset or a locally decrypted/staged payroll file inside a private runner:

```yaml
name: EU Pay Gap Audit
on: [workflow_dispatch]
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run ParityKite Article 9 & 10 Audit
        id: paritykite
        uses: chikuwa-ai/paritykite@v1
        with:
          sample: "true"
          format: markdown
          out: paritykite-report.md
          min-cell: "3"
          fail-on-5pct: "false"
```

> **Privacy note:** Never commit real employee payroll spreadsheets to a public repository. For real payroll files, run the CLI offline on a local workstation or inside an isolated private workflow with restricted artifact access.

## Action Inputs & Outputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `file` | No* | `""` | Path to `.csv` or `.xlsx` payroll file (*provide either `file` or `sample: "true"`) |
| `sample` | No | `"false"` | Set to `"true"` to run against the built-in 180-worker EU sample dataset |
| `format` | No | `json` | Output format: `json`, `markdown`, `html`, or `csv` |
| `out` | No | `""` | Optional file path to write the report output |
| `min-cell` | No | `"3"` | Minimum per-sex headcount per category before small-cell privacy masking |
| `fail-on-5pct` | No | `"false"` | Set to `"true"` to exit with code `2` when any visible category reaches the 5.00% mean-gap threshold |
| `cli-version` | No | `1.0.0` | npm version of `@cairnkithq/paritykite-cli` |

| Output | Description |
| :--- | :--- |
| `report-file` | Path to the written report file when `out` is provided |

## Payroll Input & Calculation Method

- **Accepted formats**: UTF-8 CSV (with optional BOM; comma, semicolon, or tab delimited) and Excel `.xlsx` (first worksheet).
- **Required columns**: `employee_id`, `gender`, `base_pay`, and `job_category`.
- **Optional columns**: `variable_pay`, `fte`, `country`, `department`, `hourly_rate`, and `hours_per_year` (common aliases such as `sex`, `annual_base_salary`, `bonus`, and `fte_ratio` are supported).
- **Deterministic math**: Uses annual gross FTE-normalized pay rounded to exact integer cents (half-even rounding) and compares exact ratios before rounding percentages.
- **Privacy masking**: Default minimum cell size is `3` women and `3` men per category (`--min-cell <n>`).
- **Article 10 threshold (`--fail-on-5pct`)**: Writes the report and returns exit code `2` if any unmasked worker category reaches the exact `5.00%` absolute mean-gap screen. Under Article 10 of [Directive (EU) 2023/970](https://eur-lex.europa.eu/eli/dir/2023/970/oj/eng), a mandatory joint pay assessment also requires the absence of objective, gender-neutral justification and an unremedied difference six months after reporting.
- **EU baseline deadlines**: Annual reporting for 250+ workers from 7 June 2027, every three years for 150–249 workers from 7 June 2027, and every three years for 100–149 workers from 7 June 2031.

## Plans & Hosted Web Workbench

- **Free Core ($0)**: Unlimited 100% browser-local CSV/XLSX Article 9 calculations, Article 10 5% threshold screen, interactive sample exports, CLI, and 1 free AI Article 5 job-ad audit.
- **Starter 2027 Filing Pass ($49 one-time, no auto-renewal)**: One company for the 2026–2027 filing cycle with full A4 PDF/CSV/HTML/Markdown/JSON filing packs, Article 10 memo PDF, 10 Article 7 employee response letter PDFs, and 10 AI Article 5 job-ad audits.
- **Pro Annual ($149/year, 5 seats)**: Unlimited legal entities and reporting cycles, unlimited Article 7 employee response letters, unlimited AI Article 5 job-ad audits, and AI Article 10 joint pay assessment outlines.

Secure checkout & 14-day money-back guarantee handled by Freemius, Inc. (Official Merchant of Record). CairnKit never sees or stores your payment card details.

## Support & Disclaimer

- Support: `support@cairnkithq.com`
- ParityKite is an engineering and documentation aid; not legal advice or a guarantee of regulatory compliance. Confirm national transposition rules for your Member State before filing.
