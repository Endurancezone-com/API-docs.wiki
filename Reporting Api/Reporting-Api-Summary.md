# Reporting API End Points Summary

This page lists every endpoint in the EZ Loyalty Reporting API in one place, with what it does and a link to its full documentation. Use it to find the right endpoint quickly.

All endpoints except the token call need a Bearer token (see [Authentication](Reporting-Api-Authentication)). All data is limited to your own partner.

## Data you can query (OData)

These return lists of records in the form `{ "value": [ ... ] }`. You can filter, sort, page and select fields. See [OData Examples](Reporting-Api-OData-Examples) for how queries work.

| Endpoint | What it gives you | Source | Documentation |
|---|---|---|---|
| `GET /odata/Partners` | Your partner (organisation) record | Database | [Partners](Reporting-Api-Partners-Endpoints) |
| `GET /odata/PartnerCategories` | The reward categories your partner uses | Database | [Partner Categories](Reporting-Api-PartnerCategories-Endpoints) |
| `GET /odata/Rewards` | The rewards you offer (title, discount, validity, brand, locations) | Database | [Rewards](Reporting-Api-Rewards-Endpoints) |
| `GET /odata/RewardBrands` | The brands that supply rewards | Database | [Reward Brands](Reporting-Api-RewardBrands-Endpoints) |
| `GET /odata/RewardCountries` | Countries a reward can apply to | Database | [Reward Countries](Reporting-Api-RewardCountries-Endpoints) |
| `GET /odata/TrackingActivities` | What members did (for example clicked a reward), one record per action | Elasticsearch | [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints) |
| `GET /odata/TrackingLogins` | Member logins, one record per login | Elasticsearch | [Tracking Logins](Reporting-Api-TrackingLogins-Endpoints) |
| `GET /odata/TrackingImpressions` | Each time a reward was shown to a member | Database | [Tracking Impressions](Reporting-Api-TrackingImpressions-Endpoints) |
| `GET /odata/Users` | Your members and their status, dates and level | Database | [Users](Reporting-Api-Users-Endpoints) |
| `GET /odata/UsersElastic` | Members who have logged in at least once (built for very large exports) | Elasticsearch | [Users Elastic](Reporting-Api-UsersElastic-Endpoints) |

Every set above also has a single-record form, for example `GET /odata/Rewards(123)`, documented on the same page.

## Analytics (REST)

These return ready-made summaries rather than lists of records.

| Endpoint | What it gives you | Documentation |
|---|---|---|
| `GET /api/users/counts` | Totals: active, churned, renewed, cancelled and expired members | [User Analytics](Reporting-Api-User-Analytics-Endpoints) |
| `GET /api/users/cohorts` | Retention by join month, last 24 months | [User Analytics](Reporting-Api-User-Analytics-Endpoints) |
| `GET /api/users/segments` | Churn by country and member level | [User Analytics](Reporting-Api-User-Analytics-Endpoints) |
| `GET /api/users/elastic` | Bulk list of users with login data | [User Analytics](Reporting-Api-User-Analytics-Endpoints) |

For how to read these numbers, see the [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide).

## Authentication

| Endpoint | What it does | Documentation |
|---|---|---|
| `GET /api/authentication/getauthtoken` | Exchange your API key (`apikey` header) for a Bearer token valid for 24 hours | [Authentication End Points](Reporting-Api-Authentication-Endpoints) |
| `GET /api/authentication/partners` | Check your API key; returns your own partner record | [Authentication End Points](Reporting-Api-Authentication-Endpoints) |

## Cache

Data is cached for up to 30 minutes. These calls clear your partner's cache so you see fresh data immediately.

| Endpoint | What it does | Documentation |
|---|---|---|
| `DELETE /api/cache/clear` | Clear all cached data for your partner | [Cache End Points](Reporting-Api-Cache-Endpoints) |
| `DELETE /api/cache/clear/{cacheType}` | Clear one type: `users`, `logins`, `activities`, `impressions`, `orgunits` or `all` | [Cache End Points](Reporting-Api-Cache-Endpoints) |
| `DELETE /api/cache/clear-all` | Explains system-wide clearing (restart needed) | [Cache End Points](Reporting-Api-Cache-Endpoints) |

## Guides

- [Quick Start](Reporting-Api-Quick-Start) - make your first call
- [Field Query Guide](Reporting-Api-Field-Query-Guide) - every field and example query
- [OData Examples](Reporting-Api-OData-Examples) - filtering, sorting, paging and errors explained
- [Partner Filtering](Reporting-Api-Partner-Filtering) - how data is limited to your partner
- [Power BI Integration](Reporting-Api-Power-BI-Integration) - connect Power BI
