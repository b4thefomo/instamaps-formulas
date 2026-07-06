# InstaMaps — Location Formulas for Google Sheets

Free Google Sheets add-on providing **26 location formulas**: geocode addresses, measure distances, plan routes, split territories, and create live maps — as spreadsheet functions.

**Install:** [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/instamaps/103204565785) · **Site:** [get-instamaps.com](https://get-instamaps.com) · **Try without installing:** [free geocoder](https://get-instamaps.com/tools/geocoder) · **Cheat sheet (PDF):** [get-instamaps.com/cheatsheet](https://get-instamaps.com/cheatsheet)

Free tier: 100 lookups/day (1,000/day with free email unlock). No API key, no billing account.

## The 5-step workflow

```
=CLEAN_ADDRESS(A2:A50)      standardise messy addresses
=GEOCODE(A2:A50)            latitude + longitude spill in next to your data
=DISTANCE(A2, $F$1, "mi")   miles from a base point — sortable with native SORT/FILTER
=INSTAMAP(A2:D50, "My day") a live hosted map URL lands in the cell (updates when the sheet changes)
=ROUTE_LINK(A2:A11)         the whole route opens in Google Maps (max 11 stops)
```

Each formula reads the previous one's output — change an address and everything downstream recalculates, including the hosted map. The add-on's sidebar has a one-click **Build the workflow** button that writes this chain for any selection.

## Formula reference

### Clean & fill columns
| Formula | What it does |
|---|---|
| `=CLEAN_ADDRESS(A2:A50)` | standardise messy addresses |
| `=POSTCODE(A2)` / `=ZIP(A2)` | extract postcode / ZIP |
| `=CITY(A2)` / `=TOWN(A2)` | extract city |
| `=COUNTY(A2)` / `=REGION(A2)` | extract county / region |
| `=STATE(A2)` | extract state |
| `=COUNTRY(A2)` | extract country |
| `=REVERSE_GEOCODE(lat, lng)` | coordinates → address |
| `=COORD_CONVERT(A2, "dms")` | decimal ↔ degrees-minutes-seconds |
| `=GEOCODE_IP(A2)` | IP address → location |

### Measure & travel
| Formula | What it does |
|---|---|
| `=GEOCODE(A2:A50)` | address → latitude + longitude (spills two columns) |
| `=DISTANCE(A2, B2, "km")` | straight-line distance (km or mi) |
| `=TRAVEL_TIME(A2, B2)` | real driving minutes on the road network (`"walking"`, `"cycling"` too) |
| `=DISTANCE_MATRIX(A2:A9, B1:F1)` | every-to-every road distances |

### Find & plan
| Formula | What it does |
|---|---|
| `=CLOSEST_TO(B1, A2:A99)` | nearest item on a list to a point |
| `=WITHIN_RADIUS(B1, A2:A99, 5, "mi")` | everything inside a circle |
| `=SORT_BY_DISTANCE(A2:C50, $F$1)` | whole rows, nearest first |
| `=VISIT_ORDER(A2:A20)` | efficient stop order for a day of visits |
| `=TERRITORY(A2:A99, 4)` | split a list into N fair geographic zones |

### Map & navigate
| Formula | What it does |
|---|---|
| `=INSTAMAP(A2:D50, "Title")` | live hosted, shareable map URL — updates with the sheet |
| `=ROUTE_LINK(A2:A11)` | one Google Maps link through up to 11 stops |
| `=WAZE_LINK(A2)` | navigate with Waze |
| `=STREETVIEW_LINK(A2)` | Street View of the address |

## Notes & honest limits

- Formulas need the add-on installed — shared sheets show `#NAME?` for viewers who haven't installed it ([what that means](https://get-instamaps.com/blog/name-error-google-sheets))
- `=ROUTE_LINK` caps at 11 stops (Google Maps URL limit)
- No skip tracing, no multi-vehicle constrained routing
- Maps created with `=INSTAMAP` are unlisted: anyone with the link can view; nobody can find them without it

## Templates & demo

- [Ready-made templates](https://get-instamaps.com/templates) (comps tracker, farm list, delivery day…)
- [Demo sheet](https://docs.google.com/spreadsheets/d/1fDVnlpXTG_JLKdylYLbYPRxjy3u7OfnGvv3FucyIkG8) — File → Make a copy, install the add-on, watch it compute
