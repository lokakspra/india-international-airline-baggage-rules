# India and International Airline Baggage Rules

A neutral, MIT-licensed reference dataset comparing generalized India (BCAS/CISF) and International (IATA/TSA) cabin and checked-baggage rules for 53 commonly researched items.

## Dataset structure

`data/baggage-rules.json` contains `schema_version`, a UTC `last_updated` timestamp, region labels, and an `items` array. Each item has an ID, name, category, aliases, and nested `rules.india` and `rules.international` objects. Regional rule objects use `cabin`, `checkIn`, and `note` fields.

`data/baggage-rules.csv` contains the same records in flattened form. Metadata is repeated on every row, aliases are semicolon-separated, and fields are RFC-4180 escaped with CRLF record endings.

| Column | Definition |
| --- | --- |
| `schema_version` | Dataset schema version. |
| `last_updated` | UTC ISO-8601 export timestamp. |
| `id` | Stable item identifier. |
| `name` | Human-readable item name. |
| `category` | Dataset category. |
| `aliases` | Search aliases; an array in JSON and semicolon-separated text in CSV. |
| `india_cabin` | India BCAS/CISF cabin status: `allowed`, `conditional`, or `banned`. |
| `india_checked` | India BCAS/CISF checked-baggage status. |
| `india_note` | Conditions, limits, and context for the India rules. |
| `international_cabin` | International IATA/TSA cabin status: `allowed`, `conditional`, or `banned`. |
| `international_checked` | International IATA/TSA checked-baggage status. |
| `international_note` | Conditions, limits, and context for the International rules. |

In JSON, the checked-baggage fields are named `rules.india.checkIn` and `rules.international.checkIn`.

## Disclaimer

This dataset is a generalized planning reference, not legal advice or a security-clearance decision. Rules vary by route, airline, airport, destination, and item specification. Travelers should verify the latest airline and regulator advisories before departure; airport security and the operating carrier make the final decision.

## Resources

- [Interactive prohibited-items checker](https://devpouch.in/business/airline-prohibited-items-checker/)
- [Companion carry-on checker](https://devpouch.in/business/airline-carry-on-checker/)
- [Detailed Indian airport guide](https://devpouch.in/guides/indian-airport-prohibited-items-cisf/)
