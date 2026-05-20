# TIM.DIGITAL — POC Plan

## 1. Purpose

This document defines the scope, design, and acceptance criteria for a Proof of
Concept (POC) of the TIM.DIGITAL itinerary engine.

The POC is a **traditional, deterministic itinerary algorithm** exposed as an
HTTP API. It takes a traveller profile and trip parameters as structured input
and returns a day-by-day plan built from a venue database.

The AI / LLM layer (natural-language intent extraction) is explicitly **out of
scope for the POC** and is planned as a separate Phase 2 (see Section 12).

## 2. What the POC Is

A working API endpoint that:

1. Accepts a structured JSON request containing the traveller's profile, trip
   dates, hours-per-day, start location, and city.
2. Queries a venue database for that city.
3. Scores and selects venues against the traveller's preferences.
4. Sequences the selected venues into a day-by-day itinerary respecting
   opening hours, budget, and geography.
5. Returns the itinerary as structured JSON.

## 3. What the POC Is Not

- Not a frontend, mobile app, or booking system.
- Not a natural-language interface. Input is structured fields, not free text.
- Not multi-city (1 city only).
- Not multi-user / multi-tenant; no auth beyond a static API key.
- Not production infrastructure (single Railway service, no HA).
- Not the full 50-city launch product. Scope is a single city, ~200 venues,
  to prove the algorithm works.

## 4. POC Scope — Concrete Boundaries

| Item                    | POC Scope                                           |
|-------------------------|-----------------------------------------------------|
| Cities                  | 1 (recommend: London)                               |
| Venues                  | ~200 (real data, supplied by client)                |
| Traveller profiles      | 10 (drawn from the 1,000 dummy traveller dataset)   |
| Itinerary length        | 1–3 days                                            |
| Categories              | Restaurant, attraction, activity (hotel = start point only) |
| Travel mode             | Walking + driving (Google Distance Matrix)          |
| Output                  | JSON only                                           |
| Interface               | One HTTP endpoint                                   |
| Hosting                 | Railway, single service                             |
| Database                | Postgres + PostGIS                                  |

## 5. Inputs and Outputs (No AI)

### 5.1 Request

```json
POST /itinerary
{
  "city": "London",
  "trip": {
    "start_date": "2026-06-10",
    "end_date":   "2026-06-12",
    "hours_per_day": 8,
    "start_location": { "lat": 51.5074, "lng": -0.1278 }
  },
  "traveller": {
    "budget_per_day": 200,
    "budget_currency": "GBP",
    "group_type": "couple",
    "cuisines":  ["italian", "japanese"],
    "interests": ["museums", "architecture", "nightlife"],
    "price_tier": "mid",
    "accessibility": { "wheelchair": false }
  }
}
```

All fields are **structured enums or numeric values**. No free text. The
client's existing registration form already collects these — the POC reuses
that contract directly.

### 5.2 Response

```json
{
  "city": "London",
  "days": [
    {
      "date": "2026-06-10",
      "stops": [
        {
          "venue_id": "v_1023",
          "name": "Tate Modern",
          "category": "attraction",
          "arrive": "10:00",
          "depart": "12:00",
          "lat": 51.5076, "lng": -0.0994,
          "estimated_spend": 0,
          "travel_from_previous": { "mode": "walking", "minutes": 12 }
        }
      ],
      "total_spend": 145,
      "total_travel_minutes": 47
    }
  ],
  "currency": "GBP"
}
```

## 6. Data Requirements (Locked Before Build)

Per venue, the POC requires:

- `venue_id` (stable)
- `name`, `address`, `city`
- `category` (restaurant / hotel / attraction / activity)
- `sub_category` (cuisine type, museum type, etc.) — controlled vocabulary
- `price_tier` (budget / mid / luxury) — single scale across all cities
- `opening_hours` — structured per day-of-week, with closures
- `lat`, `lng`
- `rating` (0–5)
- `accessibility` (boolean flags)
- `estimated_visit_duration_minutes`
- `average_spend_per_person` (numeric, in city currency)

Per traveller (1,000 dummy dataset):

- All registration form fields, in the exact enums used by the live form.

**Data delivery is a precondition.** No build work starts until one sample
city file is delivered and field coverage is verified on 20 spot-checked rows.

## 7. Algorithm Design

### 7.1 Pipeline

```
Request
  -> 1. Candidate selection (filter by city, category, open hours, radius)
  -> 2. Scoring (weighted match against traveller profile)
  -> 3. Day segmentation (morning / lunch / afternoon / dinner / evening)
  -> 4. Greedy itinerary build per day with constraints
  -> 5. Travel-time routing between stops (Google Distance Matrix)
  -> 6. Validate (budget, hours, no duplicates) and return
```

### 7.2 Candidate selection

- Restrict to venues in the requested city.
- Restrict to venues open on the requested date.
- Apply a search radius from the start location.
  - Radius is configured per city (London 5km, Dubai 5–7km, …).
  - Stored in a `city_config` table; not hardcoded.

### 7.3 Scoring

A weighted linear score per venue:

```
score(venue, traveller) =
    w_cat        * category_match(venue, traveller.interests)
  + w_subcat     * subcategory_match(venue, traveller.cuisines + interests)
  + w_price      * price_tier_match(venue, traveller.price_tier)
  + w_rating     * normalized_rating(venue)
  + w_access     * accessibility_match(venue, traveller.accessibility)
  - w_distance   * distance_penalty(venue, current_position)
```

Weights are stored in a config file and tunable without code changes. Initial
weights are agreed with the client before build.

### 7.4 Day segmentation

Each day is split into time blocks based on `hours_per_day`:

- Morning activity
- Lunch (restaurant, lunch hours)
- Afternoon activity
- Dinner (restaurant, dinner hours)
- Optional evening activity if hours remain

Restaurant slots only accept `category = restaurant`. Activity slots only
accept attractions/activities. Meals are mandatory when the day length
crosses the meal window.

### 7.5 Itinerary build (greedy)

For each day, for each time block:

1. Take top-N scoring candidates that:
   - are open during the block,
   - are within the per-day remaining budget,
   - are within the radius of the current position,
   - have not already been visited on this trip.
2. Pick the highest-scoring candidate.
3. Update current position, remaining budget, time cursor.
4. Move to the next block.

Greedy is sufficient for the POC. A constraint solver (OR-tools) is an
optimization for a later phase, only if greedy produces visibly poor plans.

### 7.6 Geographic clustering

To avoid criss-crossing the city, candidates for a day are pre-clustered by
neighborhood (k-means on lat/lng, k chosen per city). The day stays within
one cluster unless no viable candidate remains.

### 7.7 Travel times

Google Distance Matrix is called only for the final selected sequence
(not the full candidate set). Results are cached per `(origin, dest, mode)`
in Redis or a Postgres table to keep cost bounded.

### 7.8 Validation

Before returning, the itinerary is checked for:

- No venue scheduled outside its opening hours.
- Total day spend ≤ budget.
- Total day duration ≤ requested hours.
- No venue appears twice in the trip.

If validation fails, the offending stop is dropped and the next-best
candidate is substituted.

## 8. API Contract

- `POST /itinerary` — main endpoint (request/response above).
- `GET /healthz` — liveness.
- `GET /cities` — list of cities the engine has data for.
- Auth: static API key in `Authorization: Bearer …` header.

Full OpenAPI spec is the first deliverable, **before** any algorithm code is
written. Once the client signs off on the contract, the build starts.

## 9. Tech Stack

| Layer            | Choice                                     |
|------------------|--------------------------------------------|
| Language         | Python 3.12                                |
| Web framework    | FastAPI                                    |
| Database         | Postgres 16 + PostGIS                      |
| Cache            | Redis (Distance Matrix cache)              |
| Hosting          | Railway                                    |
| External API     | Google Maps Distance Matrix + Geocoding    |
| Testing          | pytest + a fixture city dataset            |
| Config           | YAML for weights, per-city radii           |

No LLM provider account is required for the POC.

## 10. Success Criteria for the POC

The POC is accepted when, for the chosen city and 10 selected traveller
profiles:

1. The API returns a valid itinerary for every request within 5 seconds.
2. No venue is ever scheduled outside its opening hours (100%).
3. Total spend per day is within the stated budget for ≥ 95% of generated days.
4. ≥ 80% of selected venues match at least one stated preference
   (cuisine, interest, or sub-category).
5. Average straight-line distance between consecutive stops within a day is
   under the city's configured radius.
6. On a manual review of 10 generated itineraries by the named client
   sign-off person, at least 8 are judged "reasonable and usable".

These are POC criteria. They are **narrower** than the launch criteria in
the client questionnaire and are scoped solely to prove the algorithm works.

## 11. POC Timeline

| Phase                                | Duration | Output                                  |
|--------------------------------------|----------|-----------------------------------------|
| Data delivery + field verification   | 1 week   | One city CSV in agreed schema           |
| API contract + algorithm spec        | 1 week   | OpenAPI spec, scoring formula signed off|
| Database + ingestion                 | 1 week   | Venues loaded, queryable, PostGIS index |
| Scoring + itinerary builder          | 2 weeks  | End-to-end happy path                   |
| Google Maps integration + caching    | 1 week   | Real travel times in output             |
| Internal testing + tuning            | 1 week   | Weight tuning, edge cases               |
| Client review window                 | 1 week   | 10 itineraries reviewed, sign-off       |
| **Total**                            | **8 weeks** |                                       |

The clock starts only when:

- One real city dataset is delivered and verified.
- Railway and Google Cloud accounts are live with keys shared.
- The API contract and scoring formula are signed off in writing.

## 12. Phase 2 — Adding AI / LLM Intent Extraction

The AI layer is **deliberately deferred**. It is a thin wrapper around the
POC algorithm, not a replacement for it. Adding it later does not require
rebuilding the algorithm.

### 12.1 What Phase 2 adds

A new endpoint, `POST /itinerary/from-text`, that accepts a plain-English
description from the user (e.g. *"3 days in London with my partner, love
Italian food and museums, budget around £200 a day, no nightlife"*) and
internally:

1. Calls an LLM (OpenAI or Gemini) with a fixed prompt + JSON schema.
2. Receives a structured object matching the existing `/itinerary` request
   schema.
3. Validates the LLM output against the same enums the registration form uses.
4. Forwards it to the existing `/itinerary` algorithm — **unchanged**.

### 12.2 Why this works

Because the POC algorithm consumes structured JSON, the LLM is purely a
text → JSON translator. The algorithm doesn't know or care whether the
JSON came from a form or from the LLM. Phase 2 is additive, not invasive.

### 12.3 Phase 2 work items

- Prompt engineering and JSON-schema-enforced output (function calling /
  structured outputs).
- Validation layer that rejects malformed LLM responses and falls back to
  asking the user to fill the form.
- Token-cost budgeting and per-request cost cap.
- Caching of identical prompts.
- Logging of `(text, extracted_json)` pairs for offline review and
  prompt regression testing.

### 12.4 Phase 2 success criteria

- ≥ 90% of test prompts produce a structured object that the algorithm
  accepts without manual correction.
- LLM cost per request under a defined ceiling.
- Median latency added by the LLM call under 2 seconds.

### 12.5 Phase 2 estimated duration

2 weeks, starting only after the POC is signed off.

## 13. Out of Scope (POC and Phase 2)

- Frontend / mobile / web UI.
- User accounts, auth beyond a static API key.
- Payment, booking, or reservation integrations.
- Multi-city support beyond the cities whose data has been delivered.
- Real-time venue availability (e.g. table reservations, ticket inventory).
- Personalization across past trips / user history.
- Recommender-style "users like you also enjoyed" logic.
- Image processing of venue photos.

Any of the above is a separate engagement.

## 14. Open Questions to Resolve Before Build Starts

1. Which single city is used for the POC? (Recommend: London.)
2. Confirm controlled vocabulary for `sub_category`, `cuisines`, `interests`.
3. Confirm `price_tier` scale is identical across all cities.
4. Confirm exact opening-hours format in the supplied data.
5. Named client sign-off person for the POC review window.
6. Initial weights for the scoring formula — agree starting values.
7. Hard or soft budget enforcement? (Recommend: hard cap per day.)
8. Hotel handling — is the trip's start location always the hotel, or
   user-supplied independently?
9. Caching policy for Google Distance Matrix — how long is a cached
   travel time considered valid?
10. Data ownership and re-distribution rights for the venue dataset
    (relevant if Google data is mixed in).

## 15. Preconditions Checklist

Work does not start until all of the following are confirmed:

- [ ] One city's venue data delivered in the agreed schema.
- [ ] 20-row spot check on field coverage passed.
- [ ] Dummy traveller dataset delivered (or a sample of 10).
- [ ] Registration form field list confirmed and matched to API schema.
- [ ] Named technical point of contact on the client side.
- [ ] Named sign-off person on the client side.
- [ ] POC success criteria (Section 10) agreed in writing.
- [ ] Railway account live, billing attached.
- [ ] Google Cloud account live, Maps API key issued.
- [ ] API contract (OpenAPI) reviewed and signed off.
- [ ] Initial scoring weights agreed.
- [ ] 50% upfront payment received.
