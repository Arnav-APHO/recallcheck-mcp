# RecallCheck — US Product Recall & Safety Verification API

Check whether any US consumer product, food, supplement, drug, or medical device has an official **openFDA** or **CPSC** recall before you list, ship, or buy it.

- **Live API Marketplace:** https://rapidapi.com/ArnavPardeshi/api/recallcheck-us-product-recalls
- **Official Data Sources (Auto-Synced Every 12 Hours):**
  - openFDA Food Enforcement (food & dietary supplements)
  - openFDA Drug Enforcement (prescription & OTC medicines)
  - openFDA Device Enforcement (medical & wellness devices)
  - CPSC SaferProducts (consumer goods, toys, electronics, home products, UPC barcodes)

## Key Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/check?query=swing&upc=...` | Instant `risk_level` (`high`, `medium`, or `clear`) with UPC barcode matching & official proof links |
| `GET` | `/v1/search?query=allergen&source=openfda_food` | Full-text search across products, brands, firms, hazards, and recall numbers |
| `GET` | `/v1/recent?days=30` | Latest published recalls feed |
| `GET` | `/v1/recalls/{source}/{recall_number}` | Full structured record for a single recall |
| `GET` | `/v1/stats` | Record counts and `data_as_of` freshness timestamp |

## Quickstart (Python)

```python
import requests

url = "https://recallcheck-us-product-recalls.p.rapidapi.com/v1/check"
headers = {
    "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
    "x-rapidapi-host": "recallcheck-us-product-recalls.p.rapidapi.com",
}
resp = requests.get(url, headers=headers, params={"query": "baby swing"})
print(resp.json())
```

## Quickstart (cURL)

```bash
curl "https://recallcheck-us-product-recalls.p.rapidapi.com/v1/check?query=allergen&source=openfda_food" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -H "x-rapidapi-host: recallcheck-us-product-recalls.p.rapidapi.com"
```

## Example Response

```json
{
  "query": "baby swing",
  "upc": null,
  "risk_level": "high",
  "match_count": 8,
  "matches": [
    {
      "source": "cpsc",
      "recall_number": "27137",
      "severity": "CPSC Recall",
      "hazard": "Fall hazard",
      "source_url": "https://www.cpsc.gov/..."
    }
  ],
  "data_as_of": "2026-12-30 06:52:32"
}
```

## Pricing

- **BASIC (Free):** 100 checks/month
- **PRO ($19/month):** 5,000 checks/month
- **ULTRA ($49/month):** 25,000 checks/month

Subscribe in 1 click at [RapidAPI](https://rapidapi.com/ArnavPardeshi/api/recallcheck-us-product-recalls).

## Disclaimer

Data is aggregated from official public US government feeds (openFDA and CPSC). Informational only—always verify against `source_url` before compliance decisions.
