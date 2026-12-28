# Implementation plan

Advance when the operator accepts the evidence for the current phase. Keep manual steps available as automation grows. IDs refer to [requirements](REQUIREMENTS.md). The [architecture](ARCHITECTURE.md) defines the proposed contracts.

| Phase | Deliverable and exit criteria |
| --- | --- |
| 01 · Requirements and architecture | All F and N requirements have verification paths. Seven requested files are present, local links resolve, configuration is secret-free and Git ignores local runtime state. No application changes or installations. |
| 02 · Local voice | F5, N1–N2. Document exact runtime, model and voice versions, sources, commercial terms and CPU compatibility. After authorisation, produce playable English WAV from a fixed sample covering names, dates and numbers. Record elapsed time, peak RAM, disk and listening review. Test the fake adapter offline. If blocked, document the reason and validate a cleared manual WAV path before advancing. |
| 03 · Rendering | F5–F6, N1, N3–N4. Render a synthetic fixture twice with FFmpeg. Probe streams, frame count, duration, dimensions and sync. Compare timeline and decoded frames on the same build. Test duration boundaries, missing inputs, interruption, low disk and cleanup. |
| 04 · Complete pilot | F1–F8 manually. Produce one original evergreen master with cleared stills, narration, captions, evidence and four local destination packages. Review full playback on a phone, record a human decision and demonstrate that changing copy invalidates approval. Require at least one approved package. No upload. Record time, storage and cost. |
| 05 · Discovery and verification | F1–F3. Import evergreen and news candidates. Test duplicate URLs, paraphrased events, justified follow-ups, syndicated sources, stale news and conflicting evidence. Block unresolved claims and verify mix counts across cross-posts. |
| 06 · Scriptwriting and storyboarding | F3–F5. Validate a manual and a mocked LLM draft against the same schema. Reject invented references, unsupported hooks, missing scenes and timing gaps. Require editorial review of originality and measured pacing. |
| 07 · Media collection | F4, N2–N3. Integrate one stock adapter only after terms review. Demonstrate selection, attribution and provenance using offline fixtures. Reject missing permissions, expired licences, oversized files and invalid media. Retain manual imports. |
| 08 · Workflow orchestration | F7–F8, N2–N5. Add LangGraph around tested operations. Demonstrate resume after failure, bounded retries, approval pauses and no repeated side effects. Agents cannot approve or alter limits. |
| 09 · Dashboard and scheduling | F1, F7–F8, N6. Streamlit shows review evidence, mix, storage, spend and pending decisions. Exercise rejection, rescheduling and stale approvals. Complete the seven-day capacity trial before targeting two daily releases. Keep delivery disabled. |
| 10 · Publishing and analytics | F7–F8. Verify current platform eligibility, upload constraints and disclosure rules independently for each destination. Dry-run all four with fake adapters. Test duplicate prevention, uncertain outcomes and analytics reconciliation. Require explicit authorisation and matched approval for each live trial. Verify receipts and dated metrics, using manual entry where integration is unavailable. |

## Verification strategy

From Phase 02 onward, N7 applies to every phase. Run `python -m pytest` once a suite exists. Deny network access in the default suite. Separate local FFmpeg integration checks, real voice benchmarks and any authorised live trials from provider unit tests.

- **Contracts** use fake clocks, fake providers and invalid payloads. Exercise missing credentials, malformed responses, secret redaction and path traversal.
- **State and budgets** use disposable SQLite databases. Test zero-cost defaults, attempted overspend by one penny, competing reservations, retry exhaustion, restart, month rollover and unresolved charges.
- **Media** use temporary storage and original tiny fixtures. Test 65 and 90 seconds and one frame outside each bound. Inspect intelligibility, visual framing, caption readability and final playback manually.
- **Release** test missing evidence, revoked rights, changed media, absent disclosure decisions, rejected packages and duplicate dispatch. Each must stop delivery. Confirm an approved unchanged package succeeds with a fake publisher.
- **Operations** retain a short run report with versions, checks, failures, costs and resource measurements. Review the projected archive size and operator workload before increasing cadence.

## First decision after design

Start with a licence and compatibility review for one English voice. Record what remains unknown before acquiring anything. Set a practical daily operator-time allowance using the first pilot measurements. Defer paid tooling until a measured bottleneck justifies the cost.
