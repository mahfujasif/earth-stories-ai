# Architecture

Use a single local Python process with a command-line entry point, SQLite and ordinary files. One operator runs one production job at a time. Add components as their phases arrive. A separate service, task queue and vector database would add maintenance without solving a pilot requirement.

## Proposed layout

```text
src/earth_stories/
  cli.py             local commands and human decisions
  settings.py        environment parsing and limits
  models.py          Pydantic contracts
  workflow.py        stage order, resume and release gates
  storage.py         SQLite transactions and artifact paths
  editorial.py       evidence, duplicate and script checks
  providers/         voice, discovery, LLM, stock and publishing adapters
  render.py          timeline, FFmpeg and ffprobe
  dashboard.py       later Streamlit client
tests/
  fixtures/          small original or synthetic examples
var/                 ignored default data root
  catalog.sqlite3
  media/             independently configurable
    stories/<story_id>/<revision>/
    tmp/<run_id>/
```

Keep custom storage outside the repository or under ignored paths. Resolve paths against configured roots, reject traversal and escaping symlinks, and store portable relative references. Keep ledger and review records outside temporary storage.

## Pilot workflow

1. Enter a candidate, identify possible duplicates and document the editorial decision. Attach source notes and review claims.
2. Save an original script, scene list and cleared stills. Validate IDs and rights before processing. For the first pilot these records can be hand-authored.
3. Synthesize by segment or import cleared speech. Measure PCM samples to derive segment boundaries. Adjust writing and regenerate if timing fails. Review caption breaks manually.
4. Build the timeline, render to a temporary file, probe and play the master. Create a manifest with input and output hashes.
5. Prepare each platform package, review evidence, rights, disclosures and playback, then record approval or requested changes. Stop at local export in the pilot.
6. In Phase 10 revalidate approval, news freshness, permissions and platform rules at dispatch. Log manual or API delivery. Hold ambiguous outcomes for reconciliation.

A revision progresses through draft, verified, assembled and rendered. Each platform package separately moves from pending to approved, then published or held. A rejection records feedback. Changes create a new revision or package and invalidate affected approvals. A failed stage records its error and leaves the last successful checkpoint intact. Reuse a stage only when its input hashes, settings and tool versions match and its outputs still validate.

## Contracts and persistence

Pydantic validates imports and provider results. SQLite owns status, relations, decisions and spending. Enable foreign keys and unique constraints. Use UUIDs, UTC timestamps, integer milliseconds for exported timing and integer GBP pence for budgets. Store versioned UTF-8 JSON snapshots with a schema version. Use explicit migrations when a persisted schema changes.

| Record | Minimum fields and relationships |
| --- | --- |
| Story | ID, category, title, event date, normalized fingerprint, duplicate candidates and decision |
| Source, claim | Source ID and bibliographic details from [requirements](REQUIREMENTS.md), claim ID, statement, evidence links with locators, independence assessment, verdict, reviewer and checked time |
| Revision, segment | Story ID, revision number, language, ordered segment IDs, narration, claim IDs, voice settings and measured boundaries |
| Asset, rights | ID, relative path, SHA-256, origin, creator, acquisition date, AI involvement, licence or permission evidence path and hash, scope, credit, releases, expiry and review status |
| Scene | Segment ID, asset ID, crop, motion, start and end frame, caption text |
| Run, stage, artifact | Run ID, revision, stage, attempt, status, input digest, provider and version, elapsed time, error, output path, size and hash |
| Budget entry | Run, attempt, service, billing month, reserved and settled pence, outcome |
| Package, approval | Revision, destination, master and evidence hashes, copy, credits, disclosure review, package digest, decision, reviewer and timestamp |
| Delivery, metrics | Unique package and destination key, dispatch state, remote ID or receipt, published time, metric name, value and observation time |

For duplicate screening, normalize case, whitespace and punctuation, strip known tracking parameters from URLs and compare text hashes. Review keyword overlap and dates against prior stories. Preserve meaningful query parameters. A human resolves similar events and legitimate follow-ups.

Hash canonical sorted JSON of the package contents, excluding the digest and approval itself. Include the manifest hash and all destination copy. Recompute hashes from disk before dispatch. Only a human action can approve. Record a dispatch attempt transactionally before sending. Use provider idempotency keys where available. Never blindly retry an uncertain publication.

## Artifact contract

| File under a revision | Format |
| --- | --- |
| story.json, script.json | Source and claim snapshot, ordered original narration and claim references |
| assets/ and rights.json | Immutable input copies, dated permission evidence and asset records |
| narration.wav | Proposed mono 24 kHz 16-bit PCM working audio, converted explicitly if needed |
| timeline.json, captions.srt | Ordered frame ranges and UTF-8 timed captions derived from the same segment boundaries |
| master.mp4 | Proposed H.264, yuv420p, constant 30 fps, 1080×1920, AAC audio and burned-in captions |
| manifest.json | Revision, settings without secrets, versions, input and output hashes, durations and probe results |
| packages/<destination>/<digest>.json | Immutable release copy, credits, disclosure and manifest reference |

The manifest excludes itself and downstream packages. Keep private evidence out of public uploads. For rendering, use fixed frame counts, explicit crop and scale, pinned cleared fonts, stable ordering and explicit encoder settings. Round cumulative boundaries once to avoid drift. Require contiguous scenes covering 1,950–2,700 frames, audio sync within one frame and final measured duration within limits. Check local encoder and subtitle filter availability before implementation. Pass argument arrays without a shell and keep untrusted text in escaped data files.

## Provider boundaries

Define small Python protocols when first used. The workflow supplies validated inputs, a deadline and a run context. Adapters return validated results with provider identity, version, usage and provenance. They never mutate workflow state or grant approval.

| Interface | Input → result |
| --- | --- |
| Voice.synthesize | English segment, voice ID, speed, temporary path → audio reference, sample rate and sample count |
| Discovery.search | Topic, date window, limit → candidate records and source URLs |
| LLM.generate | Task, prompt version, evidence, output schema and token limit → structured draft and usage |
| Stock.search / fetch | Query and filters → previews and terms, then selected ID → local file and rights metadata |
| Publisher.publish / lookup | Approved package and request key → receipt, then request key or remote ID → delivery status |
| Analytics.read | Remote ID and interval → dated metric observations |

Manual file imports use the same validation. Keep LLM access disabled by default. No automatic provider fallback. Later LangGraph nodes and Streamlit actions call the same workflow operations. SQLite remains authoritative across restarts.

## Resource controls

- Validate [.env.example](.env.example) settings at startup. Reject negative limits, monthly budgets over 5,000 pence and invalid provider selections. Zero spend permits only known free operations. Paid use requires explicit enablement and sufficient run and monthly balances.
- Use UTC calendar months. Include subscriptions, taxes and conservative conversion allowances. Reserve worst-case costs in a SQLite transaction before each attempt. Reject unknown cost bounds. Reconcile actual charges and retain unresolved reservations. Account for outstanding liabilities across month boundaries.
- Default to ten external attempts per run including retries, one retry per operation and a 900-second stage deadline including backoff. Retry only safe transient failures with bounded backoff. Disable hidden SDK retries. Stop on validation, permission, quota or uncertain side effects. Log sanitized errors.
- Count managed media and temporary files in decimal GB. Estimate peak working space before each stage, enforce limits during writes and check free space on both data and media volumes. Stop safely if capacity is insufficient. Use a same-volume temporary file, validate, rename atomically and then register in SQLite. Reconcile orphan outputs on restart.
- Clean run-owned temporary files on exit. On startup remove only inactive temporary runs older than the configured threshold. Never automatically delete source evidence, masters or approvals. Pause for operator archiving when full. Back up SQLite consistently with referenced files and verify restoration by hash before removing originals.
