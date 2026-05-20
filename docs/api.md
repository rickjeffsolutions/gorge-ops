# GorgeOps REST API Reference
**v2.4.1** — last updated sometime around March? idk check git blame

> ⚠️ **NOTE**: The `/v1/rankings/certified` endpoint changed in 2.4 — if you're still on the old export format you will get a 422 and Petra has already been told about this three times. Update your client.

---

## Base URL

```
https://api.gorge-ops.io/v2
```

Staging is `https://staging.gorge-ops.io/v2` but it's been flaky since we migrated to the new VPC, ask Tomás if it's down.

Auth is Bearer token in the header. All of it. No exceptions. Don't even ask about API key in query params, that was v1 and v1 is dead.

```
Authorization: Bearer <your_token>
```

---

## Authentication

### POST /auth/token

Exchange credentials for a session token. Tokens expire in 8 hours because of some compliance thing Dmitri insisted on. CR-2291.

**Request body:**
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "scope": "leaderboard:read events:write rankings:export"
}
```

**Response:**
```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 28800,
  "scope": "leaderboard:read events:write rankings:export"
}
```

Scopes are additive. You won't get a scope you didn't request. If your integration is getting 403s on judge endpoints make sure you have `judging:write` — this is separate from `events:write` and yes that is confusing and no we're not changing it right now.

---

## Leaderboard Endpoints

### GET /leaderboard/{event_id}

Returns the current live leaderboard for a gorge event. "Live" means within ~4 seconds of judge tablet submission due to the Kafka lag we haven't fixed since JIRA-8827.

**Path params:**
- `event_id` (string, required) — UUID of the event

**Query params:**
- `division` (string) — filter by division slug. See division list below. If omitted returns all divisions.
- `discipline` (string) — `slalom`, `boaterX`, `freestyle`, `extreme` — defaults to all
- `limit` (integer) — max results per division. Default 50, max 200. Nobody needs more than 200 I don't care what they say.
- `offset` (integer) — for pagination
- `include_dns` (boolean) — include Did Not Start entries. Default false.
- `include_dnf` (boolean) — include Did Not Finish entries. Default false.

**Example request:**
```
GET /v2/leaderboard/a3f82c1d-9e44-4b7a-bc33-f012ae89d340?division=u18m&discipline=slalom&limit=25
Authorization: Bearer eyJ...
```

**Example response:**
```json
{
  "event_id": "a3f82c1d-9e44-4b7a-bc33-f012ae89d340",
  "event_name": "Upper Gauley Open 2025",
  "discipline": "slalom",
  "division": "u18m",
  "generated_at": "2025-09-21T14:32:07Z",
  "is_final": false,
  "entries": [
    {
      "rank": 1,
      "bib": "14",
      "athlete_id": "ath_0029fca1",
      "display_name": "Jonas Feldmann",
      "club": "Augsburg KC",
      "nationality": "DEU",
      "runs": [
        {
          "run_number": 1,
          "gross_time_ms": 142330,
          "penalties_ms": 4000,
          "net_time_ms": 146330,
          "gate_count": 25,
          "touches": 2,
          "missed": 0
        }
      ],
      "best_net_ms": 146330,
      "status": "OK"
    }
  ],
  "pagination": {
    "total": 38,
    "limit": 25,
    "offset": 0
  }
}
```

Penalty values are always in milliseconds. Two-second penalty per touch, 50-second per missed gate. Yes this is standard. No I'm not adding a `penalty_in_seconds` field, just divide by 1000, it's not hard.

---

### GET /leaderboard/{event_id}/splits

Returns intermediate split times per gate. Only populated if the timing system is integrated — check `event.timing_provider` before calling this or you'll get an empty `splits` array and file a bug report that wastes everyone's time.

**Path params:**
- `event_id` (string, required)

**Query params:**
- `bib` (string) — filter to single athlete by bib number
- `run_number` (integer) — 1 or 2, defaults to best run

**Response:** (abbreviated)
```json
{
  "bib": "14",
  "run_number": 1,
  "splits": [
    { "gate": 1, "split_ms": 8440, "cumulative_ms": 8440 },
    { "gate": 5, "split_ms": 22190, "cumulative_ms": 47200 }
  ]
}
```

Gates without timing sensors just won't appear in the array. We interpolate nothing. No apologies.

---

## Event Management

### GET /events

List events. Supports filtering. Paginated.

**Query params:**
- `status` — `upcoming`, `active`, `completed`, `cancelled`
- `discipline`
- `country` — ISO 3166-1 alpha-3
- `season` — e.g. `2025`
- `sanctioning_body` — e.g. `ICF`, `ACA`, `BCU`, `FKS`
- `limit`, `offset`

### POST /events

Create a new event. Requires `events:write` scope.

```json
{
  "name": "Futaleufú Classic 2026",
  "discipline": "extreme",
  "start_date": "2026-03-14",
  "end_date": "2026-03-17",
  "venue": {
    "name": "Futaleufú River, Puente Vilcún Section",
    "country": "CHL",
    "lat": -43.1892,
    "lon": -72.3801
  },
  "sanctioning_body": "ICF",
  "divisions": ["open_m", "open_w", "u23_m"],
  "max_bib": 80,
  "timing_provider": null
}
```

`timing_provider` can be null if you're doing manual timing entry via judge tablets (the normal case for 90% of our users tbh).

### PATCH /events/{event_id}

Partial update. Only send what you're changing. If you send `divisions` it replaces the whole list, not appends — this has caused incidents. JIRA-9103.

### DELETE /events/{event_id}

Soft delete. Sets status to `cancelled`. We don't hard delete anything, ever. Yuki made me add this note specifically.

---

## Judge Tablet Ingestion

This is the protocol used by the GorgeOps tablet app and any third-party timing integrations. If you're building a custom judging interface, read this carefully. If you're getting `409 Conflict` responses, scroll down to the idempotency section.

### POST /ingest/gate-score

Submit a gate judgment for a single athlete run.

**Requires scope:** `judging:write`

```json
{
  "event_id": "a3f82c1d-9e44-4b7a-bc33-f012ae89d340",
  "bib": "14",
  "run_number": 1,
  "gate_number": 7,
  "judge_id": "jdg_0091bc",
  "verdict": "touch",
  "submitted_at": "2025-09-21T13:45:22.441Z",
  "idempotency_key": "a3f82c1d-14-1-7-jdg0091bc-1727873122441"
}
```

`verdict` values: `clean`, `touch`, `missed`, `not_attempted`

`idempotency_key` is required. If we receive the same key twice we return the original response and don't double-score. Tablets resend on network failure. This is why you need idempotency keys. Format is up to you but the example above (`{event_id}-{bib}-{run}-{gate}-{judge}-{unix_ms}`) works well.

### POST /ingest/finish-time

Submit the raw finish time from timing system or manual entry.

```json
{
  "event_id": "a3f82c1d-9e44-4b7a-bc33-f012ae89d340",
  "bib": "14",
  "run_number": 1,
  "gross_time_ms": 142330,
  "entry_method": "manual",
  "judge_id": "jdg_0091bc",
  "submitted_at": "2025-09-21T13:45:55.003Z",
  "idempotency_key": "finish-a3f82c1d-14-1-jdg0091bc-1727873155003"
}
```

`entry_method`: `transponder`, `manual`, `photocell`

### POST /ingest/dnf

Mark a run as Did Not Finish.

```json
{
  "event_id": "...",
  "bib": "14",
  "run_number": 1,
  "reason": "swim",
  "judge_id": "jdg_0091bc",
  "submitted_at": "...",
  "idempotency_key": "..."
}
```

`reason` values: `swim`, `missed_start`, `disqualified`, `withdrew`, `equipment_failure`, `other`

If `reason` is `other` you can include a `notes` string up to 500 chars. These notes are visible to the athlete on their results page. Please tell your judges to be professional. We've seen things. 

### Tablet Session Management

Tablets register a session before judging begins:

**POST /ingest/sessions**
```json
{
  "event_id": "...",
  "judge_id": "jdg_0091bc",
  "assigned_gates": [6, 7, 8],
  "device_id": "tablet_ipad_F2CA...",
  "app_version": "3.1.2"
}
```

Response includes a `session_token` that the tablet uses for all subsequent ingest calls on that session. Session tokens are separate from API tokens. Yes there are two kinds of tokens. No it's not great. It's on the roadmap, see #441.

---

## Certified Ranking Export

This is the big one. Federations use this endpoint to pull results for official record keeping, points allocation, athlete licensing, etc. The format is versioned and strictly validated on import. Do not try to hand-edit certified export files. Oksana had to manually fix three of them last year and she's still upset about it.

### GET /rankings/certified/{event_id}

**Requires scope:** `rankings:export`

The event must be in `completed` status and have had its results locked by an event administrator. You'll get a 403 with `error: "results_not_locked"` if you try before that step.

**Query params:**
- `format` — `json` (default) or `csv`
- `division` — single division slug, or omit for full export
- `include_splits` — boolean, default false. Adds split data if available. Makes the file big.

**Response (JSON format):**

```json
{
  "export_schema_version": "2.4.0",
  "generated_at": "2025-09-22T08:00:00Z",
  "event": {
    "id": "a3f82c1d-9e44-4b7a-bc33-f012ae89d340",
    "name": "Upper Gauley Open 2025",
    "discipline": "slalom",
    "start_date": "2025-09-20",
    "end_date": "2025-09-21",
    "venue_country": "USA",
    "sanctioning_body": "ACA",
    "results_locked_at": "2025-09-21T18:34:11Z",
    "results_locked_by": "usr_admin_0044"
  },
  "divisions": [
    {
      "slug": "open_m",
      "display_name": "Open Men",
      "athlete_count": 34,
      "results": [
        {
          "rank": 1,
          "bib": "3",
          "athlete_id": "ath_0029fca1",
          "ica_id": "ICF-1029384",
          "display_name": "Jonas Feldmann",
          "nationality": "DEU",
          "club": "Augsburg KC",
          "date_of_birth": "2001-04-17",
          "runs": [
            {
              "run_number": 1,
              "gross_time_ms": 142330,
              "penalties_ms": 4000,
              "net_time_ms": 146330,
              "gate_scores": [
                { "gate": 1, "verdict": "clean", "penalty_ms": 0 },
                { "gate": 7, "verdict": "touch", "penalty_ms": 2000 }
              ]
            },
            {
              "run_number": 2,
              "gross_time_ms": 139100,
              "penalties_ms": 2000,
              "net_time_ms": 141100,
              "gate_scores": []
            }
          ],
          "counting_run": 2,
          "final_net_ms": 141100,
          "points_awarded": 1000,
          "status": "OK"
        }
      ]
    }
  ],
  "export_checksum": "sha256:e3b0c44298fc1c149afb..."
}
```

The `export_checksum` covers the `divisions` array only (not the metadata) and is sha256 hex. Federations should verify this before importing. The checksum algorithm won't change within a schema version.

`ica_id` may be null if the athlete hasn't linked their federation profile. This is the athlete's problem, not ours, but you will get calls about it.

`points_awarded` is calculated by GorgeOps according to the sanctioning body's published formula. If the formula is wrong in our system open a ticket, don't just patch the export file and import it — that breaks the audit trail and Yuki will find out.

---

## Division Slugs

This list is not exhaustive. Custom divisions can be created per-event. These are the standard ICF/ACA codes we ship with:

| Slug | Description |
|------|-------------|
| `open_m` | Open Men |
| `open_w` | Open Women |
| `u23_m` | Under 23 Men |
| `u23_w` | Under 23 Women |
| `u18_m` | Under 18 Men (Juniors) |
| `u18_w` | Under 18 Women (Juniors) |
| `u15_m` | Under 15 Men (Cadets) |
| `u15_w` | Under 15 Women (Cadets) |
| `masters_m` | Masters Men (35+) |
| `masters_w` | Masters Women (35+) |
| `paracanoe_kl1` | Paracanoe KL1 |
| `paracanoe_kl2` | Paracanoe KL2 |
| `paracanoe_kl3` | Paracanoe KL3 |
| `paracanoe_va_a` | Paracanoe Va'a A |

---

## Error Responses

All errors follow this shape:

```json
{
  "error": "results_not_locked",
  "message": "Event results must be locked by an administrator before certified export is available.",
  "request_id": "req_7f4a2c...",
  "docs_url": "https://docs.gorge-ops.io/errors/results_not_locked"
}
```

Common errors:

| Code | HTTP | Meaning |
|------|------|---------|
| `unauthorized` | 401 | Bad or expired token |
| `forbidden` | 403 | Valid token, wrong scope |
| `event_not_found` | 404 | Event doesn't exist or you don't have access |
| `results_not_locked` | 403 | Export attempted before admin lock |
| `invalid_idempotency_key` | 400 | Malformed or missing idempotency key |
| `gate_already_judged` | 409 | Different verdict submitted for same gate (not a duplicate, an actual conflict — check your judges) |
| `run_complete` | 409 | Attempting to add gate scores after run is finalized |
| `schema_version_mismatch` | 422 | Your import client doesn't understand this schema version |
| `rate_limited` | 429 | You're going too fast |

Rate limits: 1000 req/min per token for read endpoints, 200 req/min for write/ingest. Tablet sessions get a separate budget (10k/min pooled per event) because they burst during run finishes. If you're hitting rate limits on the judge ingest and you're not a tablet with 80 athletes crossing the finish line simultaneously, something is wrong with your implementation.

---

## Webhook Events

TODO: document webhooks. they work, i just haven't written this section yet. Nadia is waiting on this apparently (sorry Nadia). The events are `leaderboard.updated`, `run.finalized`, `event.results_locked`, `event.status_changed`. Hit the `/webhooks` CRUD endpoints to register. Payload structure is the same shape as the corresponding GET responses. Secret is HMAC-SHA256 in `X-GorgeOps-Signature` header.

---

## Changelog

**v2.4.1** — fixed pagination bug in `/leaderboard` where `total` count was wrong when `include_dnf=false`. only off by like 2 entries but still.

**v2.4.0** — certified export format overhaul. `counting_run` field added. `best_time_ms` renamed to `final_net_ms` (breaking). Schema version bumped to 2.4.0. Petra if you're reading this: you need to redeploy your import script.

**v2.3.x** — judge tablet session tokens, paracanoe divisions, split times endpoint.

**v2.2.x** — this was a mess, don't ask.

---

*si hay algo roto, abre un ticket — no me mandes un DM a las 3am*