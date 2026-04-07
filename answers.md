# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields

| Field | Type of PII | Action | Justification |
|------|-------------|--------|--------------|
| full_name | Direct PII | Drop or Pseudonymize | Directly identifies an individual; not required for analysis |
| email | Direct PII | Drop | Highly sensitive and uniquely identifying; no analytical value |
| date_of_birth | Indirect PII | Mask | Replace with age or age group to reduce re-identification risk |
| zip_code | Indirect PII | Mask | Partial zip code prevents location-based identification |
| job_title | Indirect PII | Generalize | Can reveal identity in small datasets; generalization reduces risk |
| diagnosis_notes | Sensitive Data (Indirect PII) | Pseudonymize | May contain hidden identifiers; must remove personal references |

---

## Task 2 — Ethical Issues in API Script

### Issue 1: Hardcoded API Key

**Problem:**  
The API key is hardcoded in the script, which is insecure and may violate the API provider's Terms of Service. If the code is shared publicly, the key can be misused.

**Solution:**  
Store the API key securely using environment variables.

```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")
```

### Issue 2: Excessive Data Collection & No Rate Limiting

**Problem:** The script fetches 100 pages without checking necessity or API limits. This violates:

Data minimization principle
API rate limits / Terms of Service

**Solution:**
Add stopping conditions, rate limiting, and collect only required data.

```python
import requests
import os
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")
records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    if response.status_code != 200:
        break
    data = response.json()
    if not data.get("results"):
        break
    # Data minimization: store only required fields
    for item in data["results"]:
        records.append({
            "zip_code": item.get("zip_code"),
            "job_title": item.get("job_title"),
            "diagnosis_notes": item.get("diagnosis_notes")
        })
    time.sleep(1)  # Respect API rate limits
save_to_database(records)
```