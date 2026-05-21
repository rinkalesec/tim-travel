# TIM.DIGITAL — POC Plan

## 1. Purpose

This document defines the scope, design, and acceptance criteria for a Proof of
Concept (POC) of TIM.DIGITAL.

The core of the POC is a **traditional, deterministic itinerary algorithm**
exposed as an HTTP API. It takes a traveller profile and trip parameters as
structured input and returns a day-by-day plan built from a venue database.

Around that core, the POC adds the minimum product surface needed to actually
demonstrate it: cross-platform user apps (Web + Android), email-OTP login, a
small observe-only admin dashboard, and venue data for up to 5 cities.

The AI / LLM layer (natural-language intent extraction) is explicitly **out of
scope for the POC** and is planned as a separate Phase 2 (see Section 16).

## 2. What the POC Is

- A backend **itinerary algorithm API** (FastAPI) that scores venues against a
  traveller profile and builds a day-by-day plan.
- A **user app on Web and Android** (one shared codebase) where a traveller
  logs in, sets their profile, requests a plan, and views the itinerary.
- An **admin app on Web and Android** that is **observe-only** — it shows what
  is happening in the system but cannot configure anything.
- **Email-OTP authentication** for multiple users.
- Venue data for **up to 5 cities**, ~200 venues each, uploaded manually.

## 3. What the POC Is Not

- Not a natural-language interface. Input is structured fields, not free text.
- Not a booking system. No reservations, no back-to-back booking, no payment.
- Not multi-tenant. It is multi-user, but all users share one logical tenant.
- Not an admin configuration tool. Admins observe; they do not edit data,
  tune the algorithm, or manage venues through the UI.
- Not production infrastructure. Single Railway service, no high availability.
- Not the full 50-city launch product. Up to 5 cities, to prove the algorithm.

## 4. POC Scope — Concrete Boundaries

| Item                | POC Scope                                               |
|---------------------|---------------------------------------------------------|
| Cities              | Up to 5 (e.g. London, Dubai, + 3 TBC)                   |
| Venues              | ~200 per city, real data, uploaded manually             |
| Users               | Multi-user; 1,000 dummy travellers + real OTP signups   |
| Tenancy             | Multi-user, NOT multi-tenant                            |
| Authentication      | Email OTP                                               |
| Itinerary length    | 1–3 days                                                |
| Categories          | Restaurant, attraction, activity (hotel = start point)  |
| Travel mode         | Walking + driving (Google Distance Matrix)              |
| Clients             | Web + Android (one shared codebase), user + admin       |
| Admin               | Observe-only (4 read-only views)                        |
| Booking             | Out of scope                                            |
| Hosting             | Railway, single service, no HA                          |
| Database            | Postgres + PostGIS                                      |
| AI / NL input       | Out of scope (Phase 2)                                  |

## 5. Architecture (Overview)

```
        ┌─────────────────────────────┐
        │  Shared frontend codebase    │
        │  (Expo: RN + react-native-web)│
        │  ┌────────────┐ ┌──────────┐ │
        │  │ User app   │ │ Admin app│ │   builds to:
        │  └────────────┘ └──────────┘ │     - Web
        └──────────────┬──────────────┘     - Android
                       │ HTTPS (JWT session)
                       ▼
        ┌─────────────────────────────┐
        │      API (FastAPI)           │
        │  auth / itinerary / admin    │
        └───┬───────────┬─────────┬────┘
            │           │         │
            ▼           ▼         ▼
   Postgres+PostGIS  Redis   External:
   (venues, users,  (Maps     - Google Distance Matrix
    itineraries)    cache,    - Email/OTP provider
                    OTP codes)
```

One shared frontend codebase produces both the Web build and the Android build,
and contains both the user app and the admin app (gated by role).

## 6. Authentication (Email OTP)

Flow:

1. `POST /auth/otp/request` with an email address.
2. Server generates a short-lived numeric code, stores it (Redis, with TTL),
   and emails it via the configured provider.
3. `POST /auth/otp/verify` with email + code.
4. On success, server issues a short-lived session token (JWT) plus refresh.

Notes:

- The same flow serves both **user** and **admin** roles. Admin is a `role`
  flag on the user record, **not** a separate tenant or separate login system.
- No passwords in the POC.
- Admin accounts are provisioned manually (ops sets the role flag).
- Email/OTP provider is pluggable (e.g. Amazon SES, SendGrid, or Resend);
  the specific choice is an open question (Section 18).

## 7. User App (Web + Android)

Screens:

- **Login** — enter email, receive OTP, verify.
- **Profile** — structured fields only, reusing the existing registration form
  schema: budget per day, group type, cuisines, interests, price tier,
  accessibility flags.
- **Plan request** — city (from the list of loaded cities), trip start/end
  dates, hours per day, start location.
- **Itinerary view** — day-by-day plan as both a list and a map, showing each
  stop, arrival/departure, estimated spend, and travel time between stops.
- **History** — previously generated itineraries for the logged-in user.

## 8. Admin App (Observe-Only)

The admin app is strictly read-only. It cannot edit data, configure the
algorithm, or manage venues. Data is uploaded manually by ops (Section 10).

Four views:

1. **Itinerary requests / results** — every generated itinerary: who requested
   it, the input parameters, the plan returned, timestamp, and latency.
2. **User list** — registered users and their profiles (read-only).
3. **Venue / data browse** — the venue data per city that was uploaded, so an
   admin can see what the algorithm is drawing from.
4. **System metrics** — counts (users, requests, venues per city),
   success/failure rates, API response times, and Google Maps API usage.

## 9. Inputs and Outputs (No AI)

### 9.1 Request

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
that contract directly. The `traveller` block can also be taken from the
logged-in user's saved profile.

### 9.2 Response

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

## 10. Data Requirements (Locked Before Build)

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

**Manual upload at this stage.** Venue and traveller data are loaded by ops via
CSV import scripts / direct database load — not through the admin UI. Each
city's file must match the agreed schema. No build work starts until at least
one city file is delivered and field coverage is verified on 20 spot-checked
rows.

## 11. Algorithm Design

### 11.1 Pipeline

```
Request
  -> 1. Candidate selection (filter by city, category, open hours, radius)
  -> 2. Scoring (weighted match against traveller profile)
  -> 3. Day segmentation (morning / lunch / afternoon / dinner / evening)
  -> 4. Greedy itinerary build per day with constraints
  -> 5. Travel-time routing between stops (Google Distance Matrix)
  -> 6. Validate (budget, hours, no duplicates) and return
```

### 11.2 Candidate selection

- Restrict to venues in the requested city.
- Restrict to venues open on the requested date.
- Apply a search radius from the start location.
  - Radius is configured per city (London 5km, Dubai 5–7km, …).
  - Stored in a `city_config` table covering all loaded cities; not hardcoded.

### 11.3 Scoring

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

### 11.4 Day segmentation

Each day is split into time blocks based on `hours_per_day`:

- Morning activity
- Lunch (restaurant, lunch hours)
- Afternoon activity
- Dinner (restaurant, dinner hours)
- Optional evening activity if hours remain

Restaurant slots only accept `category = restaurant`. Activity slots only
accept attractions/activities. Meals are mandatory when the day length crosses
the meal window.

### 11.5 Itinerary build (greedy)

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

### 11.6 Geographic clustering

To avoid criss-crossing the city, candidates for a day are pre-clustered by
neighborhood (k-means on lat/lng, k chosen per city). The day stays within one
cluster unless no viable candidate remains.

### 11.7 Travel times

Google Distance Matrix is called only for the final selected sequence (not the
full candidate set). Results are cached per `(origin, dest, mode)` in Redis to
keep cost bounded.

### 11.8 Validation

Before returning, the itinerary is checked for:

- No venue scheduled outside its opening hours.
- Total day spend ≤ budget.
- Total day duration ≤ requested hours.
- No venue appears twice in the trip.

If validation fails, the offending stop is dropped and the next-best candidate
is substituted.

## 12. API Contract

Auth:

- `POST /auth/otp/request` — request an OTP code by email.
- `POST /auth/otp/verify` — verify code, receive session token.

User:

- `POST /itinerary` — generate a plan (request/response in Section 9).
- `GET /itineraries` — history for the logged-in user.
- `GET /cities` — cities the engine has data for.

Admin (read-only, role-gated):

- `GET /admin/itineraries` — all generated itineraries.
- `GET /admin/users` — registered users + profiles.
- `GET /admin/venues` — venue data per city.
- `GET /admin/metrics` — counts, success/failure, latency, Maps usage.

System:

- `GET /healthz` — liveness.

Auth is via session/JWT (issued by the OTP flow), not a static API key. Full
OpenAPI spec is the first deliverable, **before** algorithm code is written.

## 13. Tech Stack

| Layer            | Choice                                                |
|------------------|-------------------------------------------------------|
| Language         | Python 3.12                                           |
| Web framework    | FastAPI                                               |
| Database         | Postgres 16 + PostGIS                                 |
| Cache            | Redis (Distance Matrix cache, OTP codes)             |
| Hosting          | Railway (single service, no HA)                       |
| External API     | Google Maps Distance Matrix + Geocoding              |
| Email / OTP      | Pluggable provider (SES / SendGrid / Resend)         |
| Frontend         | Expo (React Native + react-native-web), one codebase → Web + Android |
| Auth             | Email OTP → JWT session                               |
| Testing          | pytest (backend) + fixture city dataset              |
| Config           | YAML for weights, per-city radii                      |

Flutter is an acceptable alternative to Expo if the team prefers it; the
requirement is one shared codebase for Web + Android. No LLM provider account
is required for the POC.

## 14. Success Criteria for the POC

The POC is accepted when, for the loaded cities and selected traveller
profiles:

**Algorithm**

1. The API returns a valid itinerary for every request within 5 seconds.
2. No venue is ever scheduled outside its opening hours (100%).
3. Total spend per day is within the stated budget for ≥ 95% of generated days.
4. ≥ 80% of selected venues match at least one stated preference
   (cuisine, interest, or sub-category).
5. Average straight-line distance between consecutive stops within a day is
   under the city's configured radius.
6. The algorithm works across **all loaded cities** (up to 5), not just one.

**Product surface**

7. A user can sign in via email OTP on both Web and Android, set a profile,
   request a plan, and view the itinerary.
8. The admin can observe all four read-only views (itineraries, users, venues,
   metrics) on both Web and Android.
9. On a manual review of 10 generated itineraries by the named client sign-off
   person, at least 8 are judged "reasonable and usable".

These are POC criteria — narrower than the full launch criteria in the client
questionnaire, scoped to prove the algorithm and demonstrate it end-to-end.

## 15. POC Timeline

| Phase                                   | Duration | Output                              |
|-----------------------------------------|----------|-------------------------------------|
| Data delivery + field verification      | 1 week   | Up to 5 city files in agreed schema |
| API contract + algorithm spec           | 1 week   | OpenAPI spec, scoring formula signed off |
| Database + ingestion (multi-city)        | 1 week   | Venues loaded for all cities, indexed |
| Auth (email OTP) + user accounts         | 1 week   | OTP login, JWT sessions, roles      |
| Scoring + itinerary builder              | 2 weeks  | End-to-end happy path               |
| Google Maps integration + caching        | 1 week   | Real travel times in output         |
| Shared frontend — user app (Web+Android) | 2 weeks  | Login, profile, request, itinerary view |
| Admin app — observe-only (Web+Android)   | 1 week   | Four read-only views                |
| Internal testing + tuning                | 1 week   | Weight tuning, edge cases           |
| Client review window                     | 1 week   | 10 itineraries reviewed, sign-off   |
| **Total**                                | **12 weeks** |                                 |

The clock starts only when:

- Data for the agreed cities is delivered and verified.
- Railway, Google Cloud, and the email/OTP provider accounts are live with keys
  shared.
- The API contract and scoring formula are signed off in writing.

## 16. Phase 2 — Adding AI / LLM Intent Extraction

The AI layer is **deliberately deferred**. It is a thin wrapper around the POC
algorithm, not a replacement for it. Adding it later does not require
rebuilding the algorithm.

### 16.1 What Phase 2 adds

A new endpoint, `POST /itinerary/from-text`, that accepts a plain-English
description (e.g. *"3 days in London with my partner, love Italian food and
museums, budget around £200 a day, no nightlife"*) and internally:

1. Calls an LLM (OpenAI or Gemini) with a fixed prompt + JSON schema.
2. Receives a structured object matching the existing `/itinerary` request
   schema.
3. Validates the LLM output against the same enums the registration form uses.
4. Forwards it to the existing `/itinerary` algorithm — **unchanged**.

### 16.2 Why this works

Because the POC algorithm consumes structured JSON, the LLM is purely a
text → JSON translator. The algorithm doesn't know or care whether the JSON
came from a form or from the LLM. Phase 2 is additive, not invasive.

### 16.3 Phase 2 work items

- Prompt engineering and JSON-schema-enforced output (structured outputs /
  function calling).
- Validation layer that rejects malformed LLM responses and falls back to the
  structured form.
- Token-cost budgeting and per-request cost cap.
- Caching of identical prompts.
- Logging of `(text, extracted_json)` pairs for offline review and prompt
  regression testing.
- A free-text entry point in the user app that calls the new endpoint.

### 16.4 Phase 2 success criteria

- ≥ 90% of test prompts produce a structured object the algorithm accepts
  without manual correction.
- LLM cost per request under a defined ceiling.
- Median latency added by the LLM call under 2 seconds.

### 16.5 Phase 2 estimated duration

2 weeks, starting only after the POC is signed off.

## 17. Out of Scope (POC)

- Natural-language input (until Phase 2).
- Booking, reservations, payment, or back-to-back booking.
- Multi-tenancy (the POC is multi-user, single tenant).
- Admin configuration of any kind (algorithm tuning, venue editing, data
  management through the UI).
- Production high availability / scaling / multi-region.
- Real-time venue availability (table reservations, ticket inventory).
- Personalization across past trips / user history.
- Image processing of venue photos.

Any of the above is a separate engagement.

## 18. Open Questions to Resolve Before Build Starts

1. Which 5 cities are used for the POC?
2. Email / OTP provider choice (SES, SendGrid, Resend, other).
3. Android distribution for the POC — direct APK vs Play Store internal track.
4. Session lifetime and refresh policy for the JWT.
5. How are admin accounts provisioned (which emails get the admin role)?
6. Confirm controlled vocabulary for `sub_category`, `cuisines`, `interests`.
7. Confirm `price_tier` scale is identical across all cities.
8. Confirm exact opening-hours format in the supplied data.
9. Initial weights for the scoring formula — agree starting values.
10. Hard or soft budget enforcement? (Recommend: hard cap per day.)
11. Hotel handling — is the start location always the hotel, or user-supplied
    independently?
12. Caching policy for Google Distance Matrix — validity window.

## 19. Preconditions Checklist

Work does not start until all of the following are confirmed:

- [ ] Venue data for the agreed cities (up to 5) delivered in the agreed schema.
- [ ] 20-row spot check on field coverage passed (per city).
- [ ] Dummy traveller dataset delivered (or a representative sample).
- [ ] Registration form field list confirmed and matched to API schema.
- [ ] Named technical point of contact on the client side.
- [ ] Named sign-off person on the client side.
- [ ] POC success criteria (Section 14) agreed in writing.
- [ ] Railway account live, billing attached.
- [ ] Google Cloud account live, Maps API key issued.
- [ ] Email / OTP provider account live, sending domain verified.
- [ ] API contract (OpenAPI) reviewed and signed off.
- [ ] Initial scoring weights agreed.
- [ ] 50% upfront payment received.
