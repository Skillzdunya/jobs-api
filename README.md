# SkillzDunya Jobs API

Free, read-only JSON API for **government and private jobs in Pakistan**, from
[SkillzDunya](https://skillzdunya.com).

- No key needed for the first page (a few jobs; current limit shown at https://skillzdunya.com/api/v1), filters and single jobs
- Page 2+ (bulk use) needs a free key: request it at https://skillzdunya.com/api-access
- HTTPS, CORS-friendly JSON
- Rate limit: 60 requests per minute per IP
- Data updated daily; every government ad is checked against its official source

**Base URL:** `https://skillzdunya.com/api/v1`
**OpenAPI 3.1:** https://skillzdunya.com/api/v1/openapi.json
**Self-describing index:** https://skillzdunya.com/api/v1

## Access

| Use | Key? |
|---|---|
| First page of `/api/v1/jobs` (small page; limit shown at `/api/v1`), any filters | No |
| `/api/v1/jobs/{slug}`, `/api/v1/facets` | No |
| `page=2` and beyond (up to 100 per page) | Yes, free. Request at https://skillzdunya.com/api-access |

Send the key as a header: `X-Api-Key: sdk_...` (or `?api_key=` in the URL).
Without a key, lists are capped at a small page size (see `auth` in https://skillzdunya.com/api/v1). Until 10 January 2027 deep paging still works without a key, with an `X-SkillzDunya-Notice` header.


## Endpoints

| Method | Path | What it returns |
|---|---|---|
| GET | `/api/v1/jobs` | Paginated, filterable job list |
| GET | `/api/v1/jobs/{slug}` | One job in full: every post with its BPS grade, age limit, experience, qualifications and cities, plus FAQs and how to apply |
| GET | `/api/v1/facets` | Every accepted filter value (city, province, organization, category, qualification, testing agency) with live open-vacancy counts |

### Filters for `/api/v1/jobs`

| Parameter | Example | Notes |
|---|---|---|
| `q` | `q=lecturer` | Free-text search |
| `city` | `city=lahore` | Slug from `/facets` |
| `province` | `province=punjab` | Slug from `/facets` |
| `organization` | `organization=fpsc` | Slug from `/facets` |
| `category` | `category=private-jobs` | Slug from `/facets` |
| `qualification` | `qualification=bsc` | Slug from `/facets` |
| `testing_agency` | `testing_agency=nts` | Slug from `/facets` |
| `gender` | `gender=female` | |
| `government` | `government=1` | `1` = government only, `0` = private only |
| `international` | `international=1` | Overseas jobs |
| `bps_min`, `bps_max` | `bps_min=16` | Pay scale range (BPS) |
| `salary_min` | `salary_min=100000` | PKR per month |
| `experience_max` | `experience_max=0` | Years; `0` = fresh graduates |
| `status` | `status=open` | `open`, `expired` or `all` |
| `posted_since` | `posted_since=2026-11-01` | Date |
| `sort` | `sort=deadline` | `newest`, `deadline` or `popular` |
| `per_page` | `per_page=50` | Page size |

## Examples

Government jobs in Lahore for BSc graduates with no experience:

```bash
curl "https://skillzdunya.com/api/v1/jobs?city=lahore&qualification=bsc&government=1&experience_max=0"
```

Private jobs posted this month:

```bash
curl "https://skillzdunya.com/api/v1/jobs?government=0&posted_since=2026-11-01"
```

One job in full:

```bash
curl "https://skillzdunya.com/api/v1/jobs/{slug}"
```

More in [`examples/`](examples/) (Python and JavaScript).

## Response (shortened)

```json
{
  "data": [
    {
      "slug": "uet-lahore-jobs-2026",
      "title": "UET Lahore Jobs 2026",
      "url": "https://skillzdunya.com/job/uet-lahore-jobs-2026",
      "organization": { "title": "...", "slug": "..." },
      "is_government": true,
      "published_at": "2026-11-19",
      "deadline": "2026-12-05",
      "is_expired": false,
      "total_vacancies": 12,
      "source_url": "https://skillzdunya.com/job/uet-lahore-jobs-2026",
      "apply_url": "https://skillzdunya.com/job/uet-lahore-jobs-2026",
      "official_source_url": "https://www.njp.gov.pk/jobs/10781"
    }
  ]
}
```

## Link fields

| Field | What it is |
|---|---|
| `url` / `source_url` | The job's page on SkillzDunya. Use this as the source link when you show the job. |
| `apply_url` | The official online apply link when there is one, otherwise the SkillzDunya job page (which has the apply steps). |
| `official_source_url` | The official advertisement (department site, NJP, PPSC PDF…) when we have it, else `null`. For verification. |

## Attribution

Free to use, on one condition: when you show a job, credit SkillzDunya with a clickable link to
its `source_url`, for example `Source: <a href="{source_url}">SkillzDunya</a>`.
Plain-text credit is not enough. Rate limit is 60 requests per minute per IP; for more, write to
info@skillzdunya.com.

This repository holds documentation and examples only; the API is served by skillzdunya.com.
