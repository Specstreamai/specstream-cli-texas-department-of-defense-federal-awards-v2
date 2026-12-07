# Texas Department of Defense Federal Awards v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Federal Contract and Grant Awards v2 Directory** (1,999,890 total rows across US federal procurement and award lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Texas Department of Defense Federal Awards v2 2026"
```

## Sample Schema

Columns: `recipient`, `uei`, `agency`, `sub_agency`, `naics_code`, `naics_desc`, `amount_display`, `award_type`, `award_date`, `state`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-federal-award-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
