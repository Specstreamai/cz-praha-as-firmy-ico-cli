# Czech a.s. Joint Stock Companies in Prague ARES ICO (2026 Sample)

Zero dependency MIT Python CLI and 50 row zero PII open sample extracted from the live SpecStream dataset (13,226 verified records as of December 2026). Every row includes a verifiable public source URL with zero personal emails or phone numbers.

Download the full 13,226 row CSV and Excel dataset on SpecStream:

* Full verified dataset: [https://specstream.ai/data/cz-firmy-lists/a-s-firmy-v-praha](https://specstream.ai/data/cz-firmy-lists/a-s-firmy-v-praha)
* Full vertical directory: [https://specstream.ai/data/cz-firmy-lists](https://specstream.ai/data/cz-firmy-lists)
* Ready CSV dataset catalog: [https://specstream.ai/data/lists](https://specstream.ai/data/lists)
* Live API and MCP documentation: [https://specstream.ai/docs/api](https://specstream.ai/docs/api)

## Usage

```bash
git clone https://github.com/Specstreamai/cz-praha-as-firmy-ico-cli.git
cd cz-praha-as-firmy-ico-cli
python3 cli.py --limit 10
python3 cli.py --search "a" --json
python3 cli.py --live
```

## Schema

| Column | Description |
|---|---|
| `Název firmy` | Verified field from the live SpecStream cz firmy lists dataset |
| `IČO` | Verified field from the live SpecStream cz firmy lists dataset |
| `Právní forma` | Verified field from the live SpecStream cz firmy lists dataset |
| `Město` | Verified field from the live SpecStream cz firmy lists dataset |
| `Rejstříkový soud` | Verified field from the live SpecStream cz firmy lists dataset |
| `Stav` | Verified field from the live SpecStream cz firmy lists dataset |
| `Datum zápisu` | Verified field from the live SpecStream cz firmy lists dataset |
| `Source` | Verified field from the live SpecStream cz firmy lists dataset |

## Coverage

* Sample rows included: 50
* Total verified rows in full dataset: 13,226
* Sample license: MIT (code) and CC BY 4.0 (sample data, attribution to SpecStream at https://specstream.ai/data/cz-firmy-lists)
