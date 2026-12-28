# Requirements

The operator is a solo creator. These requirements describe the intended system. The [plan](IMPLEMENTATION_PLAN.md) identifies when each becomes testable.

## Functional requirements

| ID | Required behaviour | Evidence |
| --- | --- | --- |
| F1 | Accept manual stories first and discovered candidates later. Classify each as evergreen or recent news. | Count distinct released stories once across platforms. Aim for 14 evergreen and 6 news per rolling 20 stories. Show deviations without forcing weak stories. |
| F2 | Detect repeats before production. | Block matching canonical source URL or identical normalized story text pending review. Flag similar subjects and event dates. Record reasons for updates or overrides. |
| F3 | Link factual claims to evidence and original English narration. | Every material claim has reviewed references. Unresolved claims block release. |
| F4 | Map script segments to ordered scenes and manually supplied images, later to approved stock. | Every scene references a cleared asset and narration segment. Record generated or altered elements. |
| F5 | Generate local English speech and aligned captions. | Operator checks pronunciation, pacing, names, caption accuracy and sync. Revise script if measured duration misses target. |
| F6 | Render a reusable vertical master and review package. | Probe confirms 1080×1920, square pixels, 65–90 seconds inclusive, video and audible narration verified by playback. Include captions, credits and provenance. |
| F7 | Prepare destination-specific copy, attribution and disclosure decisions for all four channels. | Unknown policy or disclosure status blocks that destination. Human explicitly approves each exact package before publication. |
| F8 | Track production, failures, publication outcomes and later analytics. | Resume completed work safely. Record remote IDs or manual receipts and prevent repeated deliveries. |

## Editorial and rights gates

- Prefer first-hand records. Record author or organisation, title, locator, publication and access dates, event date, supporting passage locator and assessment. Distinguish reporting dates from event dates. Treat model output as a draft.
- Proposed editorial rule for news, disputed or consequential claims requires two independent reliable sources, preferably including primary evidence. Syndicated copies count once. Recheck news immediately before release and after delays. Resolve conflicts, qualify uncertainty or remove the claim. Pause a queued release if evidence changes.
- Write a fresh narrative and compare against sources for copied phrasing, misleading omissions and unsupported hooks. Identify illustrative imagery where viewers could mistake it for footage of the event. Log corrections and review affected releases.
- Require recorded commercial use, editing and distribution permissions for each intended use, including manually supplied materials, fonts, synthetic voices and any future audio. Retain dated terms or permission evidence, restrictions, expiry, attribution and applicable releases. Missing, expired or incompatible rights block use. Do not assume a free download grants permission.
- Record AI involvement by component and review each destination's current requirements before release. Preserve the decision, rationale, review date, required label and actual copy. No platform policy or licence is presumed verified.

## Non-functional requirements

| ID | Constraint | Validation |
| --- | --- | --- |
| N1 | Ubuntu 24.04 LTS, Python 3.12.3, FFmpeg 6.1.1, i5-10210U with 4 cores and 8 threads, 19 GiB RAM, integrated UHD graphics. | Run one heavy stage at a time on CPU. Measure peak memory, disk, elapsed time and operator time on target hardware. No CUDA requirement. |
| N2 | Start with £0 additional operating spend. Future hard ceiling £50 per calendar month across services. | Default paid calls off. Test budget refusal, concurrent reservations, retries and month rollover. |
| N3 | Approximately 33 GB initially free. Support a configurable local media root. | Proposed 10 GB managed quota, 5 GB free-space reserve and 24-hour stale temporary retention. Check both quota and actual free space. |
| N4 | Reproducible offline production from saved inputs. | Record hashes, settings, seeds where relevant and tool versions. Check timeline and decoded output on rerun. Cross-version byte identity is outside scope. |
| N5 | Keep credentials in environment variables and logs free of secrets. | Test redaction, ignored local files, path containment and rejection of invalid inputs. |
| N6 | Aim for two distinct videos daily after validation. | Proposed trial of two reviewed masters per day for seven consecutive days within agreed operator hours, storage and cost. Track failures and review time. |
| N7 | Keep core tests offline and repeatable. | Pytest with temporary SQLite and media directories, fake providers, fixed clocks and small synthetic fixtures. No live credentials. |

No office services, local LLM, dedicated GPU or heavy image/video generation are required. Early production can use manual research and writing throughout. Scheduling never grants approval.
