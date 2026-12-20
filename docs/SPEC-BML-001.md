# README — Project: basketball-machine-learning (`SPEC-BML-001 v1.0.0 LOCKED`)

## 1. Purpose & Multi-Agent Governance Preamble (For Human, Gemini, GPT, and Claude)

This document is the **LOCKED Phase 1 Single Source of Truth (SSOT)** for the problem definition, requirements, constraints, and systems architecture of the personal-use, open-source Computer Vision Machine Learning (CVML) basketball dribble-tracking application.

### Collaboration Model

- **Human Architect / Product Owner:** Final authority on all scope, hardware, licensing, and gate approvals.
- **AI Collaborators (Gemini, GPT, Claude):** Independent parallel reviewers and design/implementation partners. All three agents unanimously confirmed `READY_FOR_V1_AFTER_DECISIONS` (`remaining_blockers_count: 0`) on `v0.5.0-draft`, and the Human Architect approved `DEC-01` through `DEC-06` to lock `v1.0.0`.

### Mandatory Rules for Downstream Phases (`STAGE-01` & `SPEC-BML-002`)

1. **Immutable IDs:** Always reference requirements, objectives, decisions, and risks by exact ID (`OBJ-*`, `REQ-*`, `ADR-*`, `HW-*`, `RISK-*`, `DEC-*`).
2. **Change Control:** Do not relax any `MUST` requirement, privacy invariant, acceptance target, or `LOCKED` ADR without explicit Human Architect approval and an incremented spec version (`v1.1.0+`).
3. **Phase Boundary:** `SPEC-BML-001` remains frozen as the Phase 1 architectural baseline. Place detailed JSON/DB schemas, local-to-authenticated ownership binding, TypeScript/Python interfaces, and `STAGE-01` test scripts in `SPEC-BML-002` and implementation docs.
4. **Public Repo Privacy Guardrail:** Because GitHub repositories for this project are public, **never** commit identifiable household footage, raw frames, private filenames, or personal metadata—keep all evaluation recordings in a separate local directory outside the repository and outside cloud-synced folders.
5. **Epistemic Hygiene:** Tag claims as `VERIFIED`, `CALCULATED`, `ESTIMATE`, or `UNVERIFIED`.

---

## 2. Canonical Locked Architecture Specification (`SPEC-BML-001`)

```yaml
spec_metadata:
  spec_id: SPEC-BML-001
  project_name: basketball-machine-learning
  version: 1.0.0
  status: LOCKED_PHASE_1_BASELINE
  locked_date_utc: "2026-12-20"
  phase: 01_problem_definition_and_architecture
  signoff_consensus:
    human_architect: APPROVED_DEC_01_THROUGH_DEC_06
    gemini: APPROVED
    gpt: READY_FOR_V1_AFTER_DECISIONS
    claude: READY_FOR_V1_AFTER_DECISIONS
  baseline_lock_policy:
    locked_phase_1_decisions:
      - ADR-001
      - ADR-006
      - ADR-007
      - ADR-008
      - ADR-009
    conditional_decisions_locked_by_gates:
      ADR-002: STAGE-01 gate passed on every mandatory DEC-01 device
      ADR-003: STAGE-02 gate passed
      ADR-004: DEC-06 Part 2 after STAGE-01, confirmed by STAGE-02 gate
      ADR-005: Layer 1 at STAGE-03 gate; Layer 2 backend before STAGE-05 starts
      ADR-010: Headers verified in STAGE-01; stable origin locked before STAGE-03 stores real sessions
    note: >
      Locking SPEC-BML-001 v1.0.0 establishes the approved Phase 1 architectural baseline;
      it does not certify empirical implementation feasibility or imply that conditional
      technology selections have passed their empirical validation gates.
    change_control: >
      Relaxing any MUST requirement, acceptance target, privacy invariant, or LOCKED ADR
      requires explicit Human Architect approval and a versioned specification amendment.
  changelog:
    - version: 0.1.0-draft
      author: gemini
      summary: Initial problem statement, objectives, requirements, and ADR-001..005.
    - version: 0.2.0-draft
      author: gemini
      summary: Added personal/open-source policy, ADR-006, HW-* profiles, and handoff schema.
    - version: 0.3.0-draft
      author: gemini_adjudicating_gpt_and_claude_round_1
      summary: Synthesized Round 1 reviews; reopened ADR-004; added ADR-007..009 and DEC-01..06.
    - version: 0.4.0-draft
      author: gemini_adjudicating_gpt_and_claude_round_2
      summary: Resolved Round 2 contradictions (PROVISIONAL/FINAL, cadence math, rolling FPS bands, ADR-010, D-FINE COCO-only, YOLOX-E, 3-way splits).
    - version: 0.5.0-draft
      author: gemini_adjudicating_gpt_and_claude_round_3
      summary: Resolved all Round 3 blockers and minor gaps; achieved unanimous 3-agent READY_FOR_V1_AFTER_DECISIONS consensus.
    - version: 1.0.0
      author: gemini_recording_human_signoff
      summary: >
        Recorded Human Architect approvals for DEC-01..DEC-06 (iPad Pro 12.9-in 5th gen,
        iPhone 16 iOS 27, Surface Pro 9; household users ages 6, 9, 11, 41; all ball sizes
        with Size 6 / 28.5-in primary focus; fast_retractable_hud; public GitHub repo
        approved for licensing; existing always-on home host with long-term Mac mini intent).
        Locked ADR-001, ADR-006..009, and REQ-NF-07; fixed YAML block-scalar quoting for
        inline issue numbers in RISK-01, RISK-03, and RISK-06.

governance_and_licensing:
  project_usage_intent: PERSONAL_NON_COMMERCIAL
  license_policy: COMPATIBLE_OSI_OPEN_SOURCE_ONLY
  permitted_data_licenses: [CC0-1.0, CC-BY-4.0, CC-BY-SA-4.0]
  permitted_data_licenses_scope: >
    Applies to third-party datasets directly acquired, added, or redistributed by this project.
    Upstream pretraining corpora (e.g., COCO) are recorded in provenance manifests only, not as
    a selection filter; private consent-governed local evaluation recordings are excluded from
    public data-licensing or redistribution requirements and must never enter any Git repo.
  stage_1_benchmark_repo: STANDALONE_PUBLIC_GITHUB_AGPL_3_0
  product_repo_visibility: PUBLIC_GITHUB_APPROVED
  product_repo_license: PENDING_DEC_06_PART_2
  cost_target: ZERO_MANDATORY_RECURRING_FEES
  approved_scope_exclusions:
    - Host operating systems (Windows, iOS, iPadOS, macOS) and web browsers
    - Hardware drivers and vendor acceleration APIs (CUDA, Metal, WebGPU)
    - Optional proprietary dev tools or optional VPN/hosting utilities
    - Private consent-governed local evaluation footage (excluded from public data licensing)
  note: >
    "Personal, non-commercial" expresses owner usage intent, not an extra restriction on OSI
    open-source licenses. Do not assume a repository's code license covers model weights or
    training data. Maintain a lightweight repository license/provenance manifest.

problem_statement:
  context: >
    Household basketball players (ages 6, 9, 11, and 41) practicing on existing consumer
    devices (iPhone, iPad, laptop webcam) lack a hardware-free, open-source CVML application
    to objectively quantify ball-handling volume, active dribbling time, and longitudinal
    consistency.
  core_problem: >
    Reliably detect, track, and count real-time basketball dribble events from an uncalibrated
    single-camera live video stream across heterogeneous consumer devices, convert spatial ball
    trajectories into versioned session telemetry, and persist offline-first longitudinal
    metrics across multiple household user profiles.
  primary_constraints:
    - Single monocular RGB camera input (no smart balls, wearables, or depth sensors).
    - Mandatory heterogeneous client devices (iPhone 16 iOS 27, iPad Pro 12.9-in 5th gen, Microsoft Surface Pro 9).
    - Compatible OSI open-source software stack; zero mandatory paid cloud/ML fees.
    - Strict on-device raw video privacy during live practice sessions.
  explicit_non_goals_v1:
    - Shot arc tracking, make/miss detection, or full-court multi-player game analytics.
    - Direct hand-contact verification, left/right hand classification, or legal-dribble adjudication.
    - Cloud transmission, storage, or replay hosting of raw production video footage.
    - Biomechanical shooting-form coaching, multi-camera 3D triangulation, or non-household youth-team deployment.

goal_and_objectives:
  primary_goal: >
    Deliver a free, open-source, offline-first, multi-user CVML application providing
    real-time basketball dribble counting and active-time tracking on consumer devices,
    paired with longitudinal session analytics.
  objectives:
    - id: OBJ-01
      name: Real-Time Perception & Dribble Event Accuracy
      targets:
        event_precision: ">= 0.95"
        event_recall: ">= 0.95"
        zero_dribble_false_positives: "<= 1 per 10 min"
        event_matching_tolerance_ms: >
          min(100 ms, 25% of the shortest available adjacent annotated eligible inter-dribble
          interval within the same continuous dribbling sequence); use 100 ms when no adjacent
          eligible interval exists.
      v1_operating_envelope: >
        Stationary tripod camera, 1 active household player (spanning ages 6, 9, 11, and 41),
        1 active basketball, 6-15 ft distance, visible floor-contact region, adequate lighting,
        covering all active basketball sizes with primary focus on Size 6 (28.5 in).
        (20 ft is measured and reported informationally, not gated.)
      evaluation_rules:
        - Determine whether each acceptance trial belongs to the supported operating envelope independently of application readiness, detector confidence, or tracking outcomes.
        - One-to-one temporal matching of FINAL inferred floor-contact timestamps (not HUD display times) against manually annotated eligible floor contacts; maximize matches before minimizing timestamp error.
        - Count unmatched eligible events from independently in-envelope acceptance trials as false negatives—including events missed due to incorrect readiness rejection, degraded/lost tracking, or application-induced interruption. Exclude only intentional user pauses and independently verified out-of-envelope conditions.
        - Gate on pooled in-envelope precision and recall >= 0.95 per mandatory production device configuration (do not pool across devices to conceal a failing configuration), with no single positive in-envelope scenario below 0.90 precision or recall.
        - Apply precision and recall thresholds only where respective denominators are nonzero; positive scenarios with eligible events but zero predictions fail recall; evaluate zero-dribble scenarios using the dedicated false-positive-rate target.
        - Evaluate on >= 30 session-held-out final_acceptance clips spread across multiple recording sessions, days, locations, household players, and ball sizes (primary weight on Size 6 / 28.5 in), totalling >= 1,000 annotated dribbles plus >= 30 min of zero-dribble footage (provisional minimum coverage; report session count alongside scores).
        - Report F1, aggregate count accuracy (1 - sum(|clip_error|) / sum(true_count) on positive clips), signed count bias, readiness rejection rate, tracking coverage, and per-scenario breakdowns.
        - Freeze acceptance dataset coverage, scenario groupings, operating envelope, and scoring rules before inspecting final_acceptance results.
      status: UNVERIFIED_PROVISIONAL_TARGETS
    - id: OBJ-02
      name: Cross-Device Real-Time Responsiveness
      targets:
        camera_capture_fps_nominal: 30
        gui_render_fps_min: "27.0 (60 s rolling average)"
        displayed_hud_event_state: PROVISIONAL
        event_to_hud_latency_median_ms: 150
        event_to_hud_latency_p95_ms: 250
        latency_targets_status: PROVISIONAL_ESTIMATE_REBASELINED_IN_STAGE_01
        stage_1_spike_duration_min: 15
        stage_4_thermal_endurance_min: 30
      performance_classes:
        description: Unique camera frames completing capture-to-observation pipeline, measured as unrounded 60 s rolling averages under the nominal 30 FPS capture profile.
        PASS: "fps >= 27.0"
        DEGRADED: "20.0 <= fps < 27.0 (continue running, flag reduced accuracy)"
        UNSUPPORTED: "fps < 20.0 (suppress new confirmations, interrupt/pause measurement)"
        live_gating: >
          Certification uses complete 60 s rolling windows. While RUNNING, live quality states
          and UNSUPPORTED suppression use a short trailing window (provisional 5 s, tuned in
          STAGE-02) so sudden throughput collapses do not continue counting for 30 s.
      measurement_rules:
        - Measure unique delivered camera frames, unique completed perception frames, frame-interval distributions, dropped frames, and UI FPS independently; do not treat model-only FPS as end-to-end FPS.
        - Accuracy takes precedence over latency; drop stale frames rather than queuing lag.
    - id: OBJ-03
      name: Deterministic Session & Longitudinal Telemetry
      target: >
        Track confirmed dribble count, active dribbling duration, total session duration,
        rolling cadence, average cadence, dynamically derived lifetime totals, and
        version-aware multi-session trends.
    - id: OBJ-04
      name: Multi-User Isolation & Offline-First Persistence
      targets:
        cached_dashboard_load_p95_ms: 500
        cross_account_unauthorized_access: 0
        duplicate_sessions_after_sync: 0
        lost_finalized_sessions_under_tested_failures: 0
    - id: OBJ-05
      name: Zero-Recurring-Fee Sustainable Operation
      targets:
        mandatory_paid_subscriptions: 0
        mandatory_cloud_gpu_fees: 0
        mandatory_commercial_ml_licenses: 0

requirements:
  functional:
    - id: REQ-F-01
      priority: MUST
      category: ingestion
      statement: >
        Capture live video from front/rear cameras on iPhone, iPad, and laptop webcams with
        camera switching, continuous orientation verification, and immediate camera track
        release on session end.
    - id: REQ-F-02
      priority: MUST
      category: cv_perception
      statement: >
        Detect the basketball per sampled frame and associate detections using measured
        monotonic timestamps and bounded spatial/size consistency. Attempt identity
        preservation across brief blur/occlusion gaps up to min(150 ms, 50% of current
        rolling dribble period) (parameter UNVERIFIED pending STAGE-02). Distinguish observed
        vs. predicted positions and mark longer or ambiguous gaps uncertain. A floor contact
        may be interpolated between measured descending and ascending samples inside an
        allowed gap; never confirm a dribble by extrapolating past the last measured sample.
    - id: REQ-F-03
      priority: MUST
      category: domain_logic
      statement: >
        Count discrete trajectory-inferred basketball dribbles within the approved v1
        operating envelope. A dribble is one physical floor contact during controlled
        ball handling by the practicing player, timestamped at the inferred floor contact
        independently of later confirmation time. Hand contact is inferred from ball motion,
        not directly observed in v1.
        Use approved two-tier counting (DEC-02 fast_retractable_hud):
        (a) PROVISIONAL: emitted to the HUD once measured samples confirm descent, plausible
            floor-region reversal, and ascent;
        (b) FINAL: confirmed after a bounded lookahead verifies continued control.
        Provisional events failing (b) are retracted; only FINAL events enter saved totals
        and OBJ-01 scoring. Normalize thresholds by rolling-median apparent ball diameter
        with timestamp-aware velocity reversals and hysteresis. Reject held/carried balls,
        camera motion artifacts, floorless tosses/passes, and unattended bouncing balls
        (do not use monotonically decaying bounce height as the sole rejection criterion).
      event_boundary_invariant: >
        A controlled dribble ending in a pickup or hold remains eligible for FINAL
        confirmation when sufficient measured trajectory evidence exists (a subsequent
        floor contact is not required). If End-Save, pause, camera switch, interruption,
        or LOST cuts the lookahead short, resolve outstanding candidates using only
        already-measured samples and retract any that fail confirmation; never manufacture
        confirmation from extrapolation or across a segment boundary. End-Save persists
        only resolved FINAL events.
      semantic_limitations: >
        v1 does not directly observe hand contact, player intent, hand identity, or legal
        basketball possession.
    - id: REQ-F-04
      priority: MUST
      category: metrics
      statement: >
        Compute deterministic, versioned metrics from FINAL dribbles using monotonic elapsed
        clocks and UTC historical timestamps. A qualifying interval is the elapsed time
        between two consecutive FINAL dribbles within the same continuous RUNNING segment
        that is <= idle_timeout_ms (default 2000 ms) and contains no pause, interruption,
        camera switch, tracking LOST/uncertain gap, or process-restart boundary.
        Definitions:
        - dribble_count: count of FINAL dribbles.
        - total_session_duration_ms: elapsed Start-to-End across recoverable segments
          (including pauses/interruptions, excluding unobservable process-termination gaps).
        - paused_duration_ms: accumulated paused and interrupted time within recoverable segments.
        - active_dribbling_duration_ms: sum of qualifying intervals (0 for an isolated dribble;
          excludes trailing idle grace windows; live HUD may tick smoothly and reconcile on
          timeout/finalization).
        - rolling_cadence_dpm: 60000 * qualifying_intervals / summed_qualifying_duration_ms
          over the trailing 10 s of the current continuous segment (0 when idle/paused/interrupted).
        - session_average_cadence_dpm: 60000 * qualifying_interval_count /
          active_dribbling_duration_ms (null if active_dribbling_duration_ms == 0).
    - id: REQ-F-05
      priority: MUST
      category: gui_live
      statement: >
        Display live video, optional tracking overlay (bounding box/trail), live counters
        (PROVISIONAL HUD per DEC-02), sync/quality indicators, and Start/Pause/Resume/End-Save
        controls.
    - id: REQ-F-06
      priority: MUST
      category: multi_user
      statement: >
        Support multi-user household session histories and local player-profile selection
        (from STAGE-03 onward) using the approved DEC-05 Option A household account model
        with subordinate profiles (ages 6, 9, 11, 41).
    - id: REQ-F-07
      priority: MUST
      category: gui_analytics
      statement: >
        Render an offline-capable historical dashboard displaying dynamically derived lifetime
        totals (dribbles, active time) and multi-session trend charts that visibly mark
        algorithm/metric version changes.
    - id: REQ-F-08
      priority: SHOULD
      category: cv_perception
      statement: >
        Support a user-defined practice region of interest (ROI) to improve framing stability
        and reject occasional background distractors within the 1-player, 1-ball v1 envelope.
    - id: REQ-F-09
      priority: COULD
      category: metrics
      statement: Classify left-hand, right-hand, and crossover dribbles via pose keypoints (deferred post-v1).
    - id: REQ-F-10
      priority: MUST
      category: gui_live
      statement: >
        Surface live perception quality states (INITIALIZING, SEARCHING, TRACKING, DEGRADED,
        LOST) warning on small ball size, poor visibility, or DEGRADED (20.0 <= fps < 27.0)
        operation while suppressing uncertain counts and preserving confirmed totals.
    - id: REQ-F-11
      priority: MUST
      category: camera_setup
      statement: >
        Provide a pre-session readiness workflow verifying camera orientation, stationary
        framing, visible floor-contact region, adequate apparent ball size, usable lighting,
        optional floor line / practice ROI, and live throughput readiness (no intrinsic camera
        calibration required). Monitor continuously while RUNNING; require trajectory reset
        and renewed readiness check after material camera movement, camera switch, or
        orientation change.
    - id: REQ-F-12
      priority: MUST
      category: session_lifecycle
      statement: >
        Manage explicit session states (READY, RUNNING, PAUSED, INTERRUPTED, COMPLETED,
        DISCARDED). Persist confirmed checkpoints periodically (provisional default 5000 ms)
        and on lifecycle transitions. Auto-interrupt on camera loss, backgrounding, or
        UNSUPPORTED (fps < 20.0) throughput. Prevent screen auto-lock while RUNNING (via
        Screen Wake Lock API in browsers—requiring Safari 18.4+ for iOS Home Screen PWAs—or
        equivalent platform mechanism if native fallback is approved), re-acquire on resume,
        and warn if unavailable. On restart, recover the last durable checkpoint (allowing
        resume, finalize, or discard), reset trajectory state, start a new monotonic timing
        segment, and never infer missed dribbles or active time across unobservable gaps.

  non_functional:
    - id: REQ-NF-01
      priority: MUST
      category: performance
      statement: >
        Mandatory v1 target devices shall sustain the OBJ-02 PASS performance class
        (fps >= 27.0 rolling 60 s average at nominal 30 FPS capture) for 15 continuous minutes
        (STAGE-01) and 30 continuous minutes (STAGE-04). Temporary DEGRADED operation
        (20.0 <= fps < 27.0) is permitted with visible user flagging; UNSUPPORTED operation
        (fps < 20.0 over the live trailing window or certification window) shall suppress new
        confirmations and interrupt/pause measurement. Certifying a mandatory device at DEGRADED
        requires passing OBJ-01 under that class in STAGE-04 plus explicit human amendment.
    - id: REQ-NF-02
      priority: MUST
      category: latency
      statement: >
        Measure physical floor-contact-to-visible-HUD latency for PROVISIONAL HUD increments
        (approved under DEC-02 fast_retractable_hud: provisional targets <= 150 ms median and
        <= 250 ms p95, re-baselined from STAGE-01 camera-to-display timing). Measure internal
        frame-delivery-to-confirmation latency separately, and verify physical-event-to-display
        latency during dev evaluation by filming ball and screen together at 240 FPS slow
        motion over >= 50 dribbles (evaluation-only instrumentation). Drop stale frames under
        backpressure; accuracy takes precedence over latency.
    - id: REQ-NF-03
      priority: MUST
      category: privacy
      statement: >
        Production camera frames never leave the capture device. Development/evaluation
        recordings are a strictly separate opt-in capture stored locally only in a directory
        outside any Git repository; footage containing identifiable people (especially household
        minors ages 6, 9, and 11) must never be committed to public/private Git repos or
        uploaded to cloud GPUs, third-party annotation services, remote dev workspaces,
        external AI tools, or automatic cloud backups (iCloud Photos, OneDrive, Google Photos).
        Public datasets or anonymized ball-only crops may use external compute only if
        explicitly approved.
    - id: REQ-NF-04
      priority: MUST
      category: security
      statement: >
        Enforce trusted HTTPS, server-validated account ownership, non-public telemetry
        collections, protected admin endpoints, and zero privileged backend credentials in
        client code. Partition local and remote data by account ownership so account switching
        never exposes another account's cached history or sync queue. Treat subordinate
        household profiles (and optional PINs) as application-level convenience boundaries
        within trusted household devices rather than cryptographic isolation. Non-household
        deployment requires a separate reviewed consent, isolation, and deletion policy.
    - id: REQ-NF-05
      priority: MUST
      category: resilience
      statement: >
        Support cold offline startup, live inference, session management, local analytics,
        and durable persistence after initial provisioning. Store app shell, runtime binaries,
        worker files, and model artifacts locally (Service Worker + IndexedDB for browser;
        equivalent durable local storage + bundled assets if native fallback is approved).
        Persist checkpoints, finalized sessions (client-generated UUIDs), and outbound sync
        queue atomically where supported. Provide manual JSON backup export AND validated
        restore. Browser implementations shall call navigator.storage.persist(), inspect
        returned status, guide iOS/iPadOS users to standalone Home Screen mode (mitigating
        Safari's 7-day tab storage eviction), and clearly communicate unsynced local-data
        durability limits; approved native implementations shall use equivalent platform
        durability mechanisms and communicate corresponding limits.
    - id: REQ-NF-06
      priority: MUST
      category: maintainability
      statement: >
        Decouple capture, runtime adapter, detector, tracker, dribble state machine, and
        storage behind versioned interfaces and model manifests (exact contracts deferred
        to SPEC-BML-002).
    - id: REQ-NF-07
      priority: MUST
      category: licensing
      status: LOCKED
      statement: >
        All in-scope application code, required dependencies, ML runtimes, distributed model
        artifacts, and required databases shall use compatible OSI-approved open-source
        licenses with zero mandatory paid fees. Track exact dependency licenses, model-artifact
        licenses/provenance, and third-party training-data rights in a lightweight repository
        manifest. Exclude model artifacts whose own published license is missing or incompatible,
        or whose publisher states the weights are not cleared (e.g., Objects365-derived D-FINE).
        Record upstream pretraining corpora (e.g., COCO) as provenance only, not as a selection
        filter. Under approved DEC-06 Part 1, the throwaway STAGE-01 benchmark may evaluate
        AGPL-3.0 YOLO26n in a standalone public GitHub AGPL-3.0 repository whose code is never
        copied into the product repository. Apply DEC-06 Part 2 before integrating copyleft
        model families into the product repository.
    - id: REQ-NF-08
      priority: MUST
      category: observability
      statement: >
        Record lightweight production session-quality summaries and opt-in local development
        observation logs (boxes, tracks, state transitions, provisional/final retractions—raw
        frames disabled by default) supporting deterministic offline replay.
    - id: REQ-NF-09
      priority: MUST
      category: network_privacy
      statement: >
        Self-host approved production app, runtime, worker, and model assets. Run browser
        inference in an app-owned worker file compatible with a restrictive CSP (avoiding
        Blob-created proxy workers). Request no microphone access and include zero third-party
        analytics or ad SDKs. Verify actual production network traffic during provisioning,
        online/offline practice, and sync; exclude identifiable dev footage from Git, cloud
        folder sync, and external AI inputs.

architectural_decisions:
  - id: ADR-001
    title: Inference Compute Topology
    status: LOCKED
    selected_choice: ADR-001-OPT-A
    mutually_exclusive: true
    options:
      - option_id: ADR-001-OPT-A
        priority_rank: 1
        disposition: LOCKED_SELECTION
        name: Pure Client-Side Edge Inference
        summary: Execute capture, detection, tracking, state machine, and HUD strictly on-device; sync lightweight JSON telemetry only.
      - option_id: ADR-001-OPT-B
        priority_rank: 2
        disposition: EXCLUDED_BY_REQ_NF_03
        name: Local LAN Server Video Inference
        summary: Violates on-device raw-frame invariant and fails outside home Wi-Fi.
      - option_id: ADR-001-OPT-C
        priority_rank: 3
        disposition: EXCLUDED_BY_REQ_NF_03_AND_OBJ_05
        name: Cloud GPU Video Streaming
        summary: Violates privacy, latency, offline resilience, and zero-fee objectives.

  - id: ADR-002
    title: Cross-Device Client Delivery Strategy
    status: CONDITIONAL_PENDING_GATE
    mutually_exclusive: true
    recommended_choice: ADR-002-OPT-A
    lock_gate: >
      Pass STAGE-01 runtime feasibility spike on every mandatory DEC-01 target device
      (iPad Pro 12.9-in 5th gen, iPhone 16 iOS 27, Microsoft Surface Pro 9). On iOS/iPadOS,
      test both Safari tab and standalone Home Screen modes; standalone Home Screen mode MUST
      pass because ADR-010 permits saved sessions only there (Safari tab results informational).
    fallback_policy:
      - Escalation to native delivery is NEVER automatic and requires explicit Human Architect approval.
      - Before escalating, attempt bounded mitigations in order: (1) 320 input or ROI crop, (2) human-authorized experimental progression under DEGRADED (20.0 <= fps < 27.0) into STAGE-02 (permanent certification requires passing OBJ-01 in STAGE-04 + explicit amendment), (3) narrowing v1 supported-device envelope.
      - Any native iOS approval must explicitly accept Apple build hardware (HW-DEV-02) plus either 7-day free-provisioning re-installs or $99/yr Apple Developer membership (documented exception to OBJ-05), while preserving platform-independent requirements.
    options:
      - option_id: ADR-002-OPT-A
        priority_rank: 1
        name: Progressive Web App (TypeScript/React/Vite + App-Owned Worker + Versioned ML Runtime)
        summary: >
          Single cross-device codebase over trusted HTTPS (ADR-010). On iOS/iPadOS benchmark
          in order: (1) LiteRT.js WebGPU, (2) LiteRT.js WASM, (3) plain non-JSEP, non-Asyncify
          onnxruntime-web/wasm (current release), (4) pinned 1.20.x. Treat plain ONNX WASM
          stability on WebKit as UNVERIFIED (citing ONNX issue 26827, issue 33516, and WebKit
          bug 304810) until the 15-min spike passes; note ONNX excludes Safari WebGPU.
      - option_id: ADR-002-OPT-B
        priority_rank: 2
        name: Cross-Platform Native (Flutter / React Native + Native CoreML/LiteRT Bridges)
        summary: Human-approved escalation path preserving platform-independent requirements if no browser configuration passes STAGE-01 after mitigations.
      - option_id: ADR-002-OPT-C
        priority_rank: 3
        name: Split Native Apple App (SwiftUI + CoreML) + Web Desktop App
        summary: Maximum Apple control; 2x maintenance overhead.

  - id: ADR-003
    title: CV Perception & Dribble Attribution Paradigm
    status: CONDITIONAL_PENDING_GATE
    mutually_exclusive: true
    recommended_choice: ADR-003-OPT-A
    lock_gate: STAGE-02 gate passed.
    options:
      - option_id: ADR-003-OPT-A
        priority_rank: 1
        name: Staged Modular Event-Oriented Pipeline
        summary: >
          FrameSource -> Bounded FrameScheduler (drop stale frames) -> BasketballDetector ->
          Nearest-Match Spatial/Size Gating (Kalman used for gating only, never feeding
          through-floor extrapolations as detections) -> TrajectoryFeatureExtractor (rolling-
          median diameter normalization on measured timestamped positions) -> Two-Tier
          Confidence-Aware Dribble State Machine (PROVISIONAL HUD / FINAL saved) -> Metrics ->
          HUD/Storage. Add ByteTrack or Pose only if post-v1 scope requires crowded multi-ball
          scenes or hand ID.
      - option_id: ADR-003-OPT-B
        priority_rank: 2
        name: Coupled Ball Detection + Human Pose Estimation (Day 1)
        summary: Enables direct hand-contact/crossover classification, but roughly doubles per-frame mobile compute.
      - option_id: ADR-003-OPT-C
        priority_rank: 3
        name: End-to-End Video Action Recognition
        summary: Compute-heavy, large labeled video dataset needed, opaque debugging.

  - id: ADR-004
    title: Object Detection Model Family & Empirical Selection Strategy
    status: CONDITIONAL_PENDING_GATE
    mutually_exclusive: true
    recommended_initial_baseline: ADR-004-OPT-A
    final_selection: PENDING_DEC_06_PART_2_AND_STAGE_02_GATE
    benchmark_protocol: >
      Evaluate checkpoints authorized under DEC-06 Part 1 (YOLO26n in standalone public
      AGPL-3.0 STAGE-01 repo + Apache-2.0 candidates) and compatible model/runtime pairs. Pin
      exact framework, exporter, checkpoint, runtime, and execution-provider versions in the
      model manifest. Assert output tensor shapes, coordinate scaling, NMS behavior, and
      desktop-vs-browser numerical parity via automated export tests rather than relying on
      volatile exporter defaults. Start with unmodified pretrained weights at each model's
      supported reference resolution (expanding to 416/640/320 where justified). Record
      actual GPU vs CPU execution status (note LiteRT.js guide flags partial GPU/CPU delegation
      as unsupported), sustained FPS, and sports-ball detection rate at 6/10/15/20 ft.
      Benchmark YOLO26n alongside at least one Apache-2.0 detector on the iPad Pro 5th gen
      and iPhone 16 before deciding DEC-06 Part 2.
    options:
      - option_id: ADR-004-OPT-A
        priority_rank: 1
        name: Ultralytics YOLO26n (AGPL-3.0)
        summary: >
          ~2.4M-param lightweight CNN baseline; authorized for STAGE-01 evaluation in a
          standalone public AGPL-3.0 GitHub repo; production use governed by DEC-06 Part 2.
      - option_id: ADR-004-OPT-B
        priority_rank: 2
        name: D-FINE-N COCO-only (Apache-2.0)
        summary: >
          ~3.8M-4M-param permissive detector; strictly permit COCO-only checkpoint (exclude
          Objects365-derived checkpoints per D-FINE issue 357, VERIFIED). Start with official
          ONNX export and validate LiteRT/WebGPU operator compatibility (export/FP16 status
          UNVERIFIED).
      - option_id: ADR-004-OPT-C
        priority_rank: 3
        name: RF-DETR Nano (Apache-2.0)
        summary: Permissive ViT-based detector (~30.5M params; verify exact variant license); strong transfer but heavy GPU reliance.
      - option_id: ADR-004-OPT-D
        priority_rank: 4
        name: Ultralytics YOLO11n (AGPL-3.0)
        summary: Mature fallback if YOLO26 exhibits runtime/shader issues (same AGPL-3.0 rules as OPT-A).
      - option_id: ADR-004-OPT-E
        priority_rank: 5
        name: YOLOX-Nano / YOLOX-Tiny (Apache-2.0)
        summary: Permissive plain-CNN contingency if transformer detectors fail full-GPU execution in LiteRT.js (small-ball accuracy likely lower; UNVERIFIED).

  - id: ADR-005
    title: Offline-First Identity & Telemetry Persistence
    status: CONDITIONAL_PENDING_GATE
    mutually_exclusive: false
    lock_gate: Layer 1 locked at STAGE-03 gate; Layer 2 backend locked before STAGE-05 starts.
    layer_1_mandatory_client:
      technology:
        browser: IndexedDB + Service Worker offline asset cache
        native_if_approved: Equivalent durable transactional local storage + bundled assets
      responsibilities: Local profile selection, session checkpoints, finalized session persistence, local historical dashboard, idempotent outbound sync queue, manual JSON export AND validated restore.
      build_order: >
        Ship Layer 1 + local profiles + basic local history + JSON export/restore in STAGE-03;
        attach Layer 2 sync in STAGE-05 (define local-to-authenticated ownership binding in
        SPEC-BML-002 before persisting real STAGE-03 user sessions).
      release_policy: >
        Local-only mode is a valid STAGE-03 milestone and permanent offline operating mode;
        complete v1 multi-device sync requires Layer 2 unless explicitly amended out.
    layer_2_remote_sync_backend:
      mutually_exclusive: true
      preferred_choice_per_DEC_04: ADR-005-OPT-B
      options:
        - option_id: ADR-005-OPT-B
          priority_rank: 1
          name: Self-Hosted PocketBase (MIT, SQLite + Auth)
          summary: >
            Minimal footprint on existing always-on home machine (with planned future migration
            to a dedicated Mac mini); SQLite window functions sufficient for household scale;
            never pauses. Serve over trusted TLS, verify browser Local Network Access
            permissions from production origin (RISK-09), pin versions (pre-1.0), automate and
            test backup restores, avoid public admin exposure.
        - option_id: ADR-005-OPT-A
          priority_rank: 2
          name: Supabase (Open-Source PostgreSQL + Auth + RLS — Self-Hosted or Free Tier)
          summary: Fallback if advanced Postgres multi-tenancy becomes necessary.
        - option_id: ADR-005-OPT-C
          priority_rank: 3
          name: Local-Only Storage + Manual JSON Export/Restore
          summary: Valid STAGE-03 milestone and degraded mode; lacks automatic cross-device sync.
    synchronization_invariants:
      - Idempotent delivery (zero duplicate sessions on retry); durable server acknowledgment required before clearing queue.
      - Never silently overwrite conflicting content under the same session UUID; never allow stale offline devices to resurrect authorized deletions.
      - Server independently validates account ownership; retries survive client restart.

  - id: ADR-006
    title: Development Environment, Languages & Monorepo Tooling
    status: LOCKED
    selected_choice: ADR-006-OPT-A
    mutually_exclusive: true
    options:
      - option_id: ADR-006-OPT-A
        priority_rank: 1
        disposition: LOCKED_SELECTION
        name: Polyglot Monorepo on Existing Windows (Surface Pro 9) + VS Code (+ Optional WSL2)
        summary: >
          Python (uv, pytest, Ruff, PyTorch, OpenCV) for CV evaluation, dataset prep, and
          training; TypeScript (pnpm, Vite, React, Vitest) for PWA client; shared JSON Schema
          contracts and golden timestamped trajectory fixtures to prevent Python-to-TypeScript drift.
      - option_id: ADR-006-OPT-B
        priority_rank: 2
        disposition: OPTIONAL_ADDON_NOT_REPLACEMENT
        name: Apple Mac mini Add-On Host
        summary: >
          Deferred per DEC-01; planned long-term home server / optional Apple debugging host
          (DEC-04) or earlier if triggered by human-approved native fallback (ADR-002-OPT-B).
      - option_id: ADR-006-OPT-C
        priority_rank: 3
        disposition: REJECTED_FOR_PROD
        name: Pure Python Full-Stack (Streamlit/Gradio)
        summary: Unsuitable for low-latency on-device mobile browser inference.

  - id: ADR-007
    title: Dataset Engineering, Privacy & Evaluation Strategy
    status: LOCKED
    mutually_exclusive: false
    principles:
      - Partition recordings into three session-grouped splits (development, validation, final_acceptance) by RecordingSession; keep derived clips/crops/augmentations inside the same partition.
      - Spread final_acceptance across multiple days, locations, household players (ages 6, 9, 11, 41), and active ball sizes (primary focus Size 6 / 28.5 in); keep final_acceptance untouched until STAGE-04 (if ever used to tune, replenish with unseen recordings before next release).
      - Annotate dual ground truth: eligible dribble floor contacts + negative/ambiguous events (for OBJ-01) and bounding boxes for representative diagnostics/fine-tuning.
      - Include stationary/moving drills, low/high dribbles, pickups, ball drops, tosses, motion blur, and partial occlusions; record device/lighting/distance/ball-size metadata.
      - Keep identifiable recordings strictly local in a folder outside any Git repository (never in public GitHub, cloud backups, remote dev workspaces, or external AI tools) with parental/participant consent and a simple local retention/deletion policy.

  - id: ADR-008
    title: Longitudinal Telemetry Versioning Invariants
    status: LOCKED
    mutually_exclusive: false
    detailed_schema_deferred_to: SPEC-BML-002
    invariants:
      - Store historical timestamps in UTC and elapsed durations as integer milliseconds.
      - Tag every finalized session (from STAGE-03 onward) with player profile, app_version, model_id/version/hash, algorithm_version, runtime_version, and metrics_definition_version.
      - Protect finalized measurements against silent mutation; derive lifetime totals dynamically from eligible finalized sessions.
      - Permit authorized deletion and explicit correction/supersession with sync consistency (deleted sessions never resurrect from stale offline devices).
      - Visibly mark algorithm_version or metrics_definition_version breaks on trend charts so incompatible historical series are not silently conflated.

  - id: ADR-009
    title: Risk-Driven 5-Stage Spike-First Roadmap
    status: LOCKED
    mutually_exclusive: false
    stages:
      - stage: STAGE-01
        name: Mobile Runtime & Pretrained Detection Feasibility Spike (Fail-Fast Gate)
        deliverables: >
          Minimal HTTPS test page on ADR-010 candidate host (Cloudflare Pages) published from
          a standalone public AGPL-3.0 GitHub repo (evaluating stock YOLO26n + D-FINE-N
          COCO-only; export-parity checked on desktop first). Screen fast, then run 15-min
          sustained tests on iPad Pro 12.9-in (5th gen) and iPhone 16 (iOS 27) in Safari tab
          and standalone Home Screen modes in ADR-002-OPT-A runtime order. Then confirm the
          winning common model for 15 min on Microsoft Surface Pro 9 (supported browser). Log
          rolling FPS, unexpected reloads/tab kills (persisted run marker), crossOriginIsolated
          and thread count, Wake Lock status, orientation changes, camera-to-display latency,
          sports-ball detection rate at 6/10/15/20 ft (Size 6 primary), actual GPU/CPU
          delegation status, and memory readout only where browser-exposed.
        gate: >
          At least one common model passes REQ-NF-01 PASS (fps >= 27.0 rolling 60 s) for 15 min
          on every mandatory DEC-01 device in its intended production mode (runtime may differ
          per device; Home Screen mode required on iOS/iPadOS; Safari tab informational only)
          with zero tab kills, stable orientation, and promising 6-10 ft ball detection (human
          judgment). Certifies runtime feasibility only, not OBJ-01 accuracy.
        conditional_progression: >
          A DEGRADED (20.0 <= fps < 27.0) configuration may proceed to STAGE-02 only with
          explicit human authorization for experimental evaluation (not certification). Permanent
          DEGRADED support requires passing OBJ-01 in STAGE-04 under that class + explicit
          human amendment. UNSUPPORTED configurations follow ADR-002 fallback_policy.
      - stage: STAGE-02
        name: Offline Python Dribble Logic & Ground-Truth Evaluation Harness
        deliverables: [3-way session-partitioned local dataset, eligible/negative event annotations, gating tracker + two-tier PROVISIONAL/FINAL state machine, F1/bias/retraction-rate scorer, golden trajectory fixtures]
        execution_strategy: Diagnose error sources on dev/val using stock detector first; perform bounded fine-tuning or candidate model swaps here if justified before STAGE-03.
        gate: Demonstrate provisional OBJ-01 feasibility on dev/val data (keeping final_acceptance untouched), or obtain human approval for revised operating envelope.
        production_selection_gate: >
          Before entering STAGE-03, repeat STAGE-01 15-min runtime feasibility testing on
          affected mandatory devices whenever the selected model, input resolution, quantization,
          runtime, or execution provider materially changes the validated STAGE-01 configuration.
      - stage: STAGE-03
        name: Single-Device Offline-First Live MVP
        deliverables: [Selected production client app, runtime-integrated pipeline passing golden fixtures, camera readiness & continuous framing check (REQ-F-11), live HUD/quality states (REQ-F-10/12), local household profile selection, Layer 1 local persistence + basic local session history + cold offline restart + JSON export/restore]
        gate: Demonstrate live counting, local history, and cold offline operation on target devices.
      - stage: STAGE-04
        name: Mandatory Release Accuracy, Latency & Thermal Endurance Verification
        mandatory: true
        deliverables: >
          Untouched final_acceptance OBJ-01 evaluation replayed at real-time speed through the
          production client build on each mandatory device (clips transferred locally per
          REQ-NF-03) supplemented by representative live capture-to-event testing; 240 FPS
          slow-mo physical latency verification (>= 50 dribbles) for PROVISIONAL HUD increments;
          mandatory 30-min sustained thermal endurance on all mandatory devices; unsupported-
          condition documentation.
        conditional_work: [Targeted failure-case fine-tuning, quantization/export parity optimization, additional dev/val recordings]
        gate: Pass approved OBJ-01 and OBJ-02 acceptance criteria separately on every mandatory target device.
      - stage: STAGE-05
        name: Multi-User Sync, Dashboard & Release Hardening
        deliverables: [Approved Layer 2 PocketBase backend over trusted TLS on always-on home host, Local Network Access test from production origin (RISK-09), account/profile isolation validation, offline sync/deletion/conflict tests, version-aware longitudinal dashboard, verified backup/restore test, production network-privacy audit, final license manifest]
        gate: Pass OBJ-03, OBJ-04, OBJ-05 and all security/privacy/licensing MUSTs.
        regression_invariant: >
          Previously passed OBJ-01 and OBJ-02 acceptance remain release requirements; perform
          proportionate regression verification on the final integrated release build and repeat
          affected STAGE-04 tests if STAGE-05 changes materially impact perception, scheduling,
          camera handling, or sustained resource usage.
    post_v1_candidates: [REQ-F-09 pose/hand classification, multi-ball practice, non-household youth-team deployment]

  - id: ADR-010
    title: PWA Hosting & Stable Origin
    status: CONDITIONAL_PENDING_GATE
    mutually_exclusive: true
    recommended_choice: ADR-010-OPT-A
    lock_gate: Verify COOP/COEP and CSP headers in STAGE-01; lock stable origin before STAGE-03 persists real user sessions.
    requirements:
      - Single stable HTTPS origin for the life of v1 at zero mandatory cost (IndexedDB is origin-bound).
      - Support custom HTTP response headers (COOP/COEP for multi-threaded WASM + restrictive CSP); log crossOriginIsolated and thread count with every WASM benchmark.
      - On iOS/iPadOS, allow saved sessions only in installed Home Screen mode (treating Safari tab as trial mode); validate JSON export + restore before any origin migration.
    options:
      - option_id: ADR-010-OPT-A
        priority_rank: 1
        name: Free Static Host Supporting Custom Response Headers (e.g., Cloudflare Pages — VERIFIED)
        summary: >
          Works away from home with zero home server needed in Stages 1-4; Stage 5 LAN sync is
          cross-origin and requires a phone-trusted TLS certificate plus Local Network Access
          check (RISK-09).
      - option_id: ADR-010-OPT-B
        priority_rank: 2
        name: Same-Origin Self-Hosted PocketBase Static Serving
        summary: Eliminates cross-origin CORS and Local Network Access friction, but requires home server and trusted TLS setup before STAGE-03.

hardware_inventory_and_recommendations:
  policy: USE_EXISTING_HARDWARE_FOR_STAGES_1_THROUGH_4_DEFER_MAC_MINI
  mandatory_client_devices_DEC_01:
    - device: "iPad Pro (12.9-inch) (5th generation, M1)"
      os_version: "VERIFY_AT_STAGE_01_START (confirm iPadOS 26+ for default WebGPU / 18.4+ for Wake Lock)"
      role: "Oldest mandatory Apple mobile spike & production device"
    - device: "iPhone 16"
      os_version: "iOS 27"
      role: "Mandatory Apple mobile spike & production device"
    - device: "Microsoft Surface Pro 9"
      os_version: "Windows (verify CPU architecture Intel vs ARM64, RAM, and free SSD at STAGE-01 start)"
      role: "Primary development machine (ADR-006-OPT-A) and mandatory laptop webcam client"
  profiles:
    - id: HW-DEV-01
      role: Primary Development & Evaluation (Microsoft Surface Pro 9)
      status: ACTIVE_EXISTING_HARDWARE
      note: >
        Integrated graphics only (no discrete NVIDIA GPU); sufficient for STAGE-01/02
        export/evaluation baselines. Consider external GPU/workstation upgrade only if
        STAGE-04 local fine-tuning proves a measured bottleneck.
    - id: HW-DEV-02
      role: Optional Apple Debugging / Native Fallback / Future Home Server Host (Mac mini)
      acquisition_status: LONG_TERM_INTENT_DEFERRED_FOR_V1
      minimum_if_triggered: >
        Any Apple Silicon Mac mini (16 GB+ RAM supporting current Xcode at purchase time)
        for always-on PocketBase hosting and optional Apple debugging. Check current lineup
        and pricing at purchase time.
    - id: HW-CLIENT-01
      role: Capture & Edge Inference Configuration
      baseline_capture: >
        Request 1280x720 @ 30 FPS (log actual delivered settings; evaluate 60 FPS only if
        supported and measurably reduces blur — UNVERIFIED).
      camera_geometry_rule: >
        Keep full dribble trajectory and floor-contact region visible on a stationary tripod
        (portrait or downward tilt as needed inside ~10 ft; validate apparent ball diameter
        in detector-input coordinates empirically across ages 6-41 and all ball sizes rather
        than assuming fixed pixel-to-distance ratios).
    - id: HW-SERVER-01
      role: Always-On Local Telemetry Host (STAGE-05)
      status: EXISTING_LOCAL_MACHINE_AVAILABLE
      long_term_migration_target: "Dedicated Apple Silicon Mac mini (per DEC-04)"
      planning_budget: >
        PocketBase: ~2 vCPU / 2 GB RAM / 20 GB SSD (ESTIMATE). Trusted TLS required; no
        public admin exposure.

top_risks_register:
  - id: RISK-01
    severity: HIGH
    affected_ids: [ADR-002, ADR-004, REQ-NF-01]
    summary: >
      iOS Safari WASM/Asyncify memory tab kills (WebKit bug 304810, ONNX issues #26827 and
      #33516) and missing ONNX Safari WebGPU support; LiteRT.js partial GPU/CPU delegation
      unsupported (guide 2026-10-13).
    mitigation: >
      Execute STAGE-01 15-min spike in ADR-002-OPT-A runtime order on iPad Pro 5th gen and
      iPhone 16 (iOS 27) before UI work; log actual GPU/CPU status; pin bundles; escalate
      only per ADR-002 fallback_policy.
  - id: RISK-02
    severity: HIGH
    affected_ids: [OBJ-01, REQ-F-02, REQ-F-03, REQ-F-11, HW-CLIENT-01]
    summary: >
      Small apparent ball diameter at distance (especially youth Size 4/5 and Size 6 balls),
      motion blur, floor-contact clipping, and monocular semantic limits across a wide player
      height/age range (6, 9, 11, 41).
    mitigation: >
      Pre-session + continuous framing check, 6-15 ft gated envelope, two-tier
      PROVISIONAL/FINAL trajectory counting, rolling-median ball diameter normalization, and
      empirical detector-input pixel-size bounds across all active ball sizes.
  - id: RISK-03
    severity: HIGH
    affected_ids: [ADR-002, REQ-F-01, REQ-F-11]
    summary: >
      iOS/iPadOS camera frames rotating 90 degrees at startup or mid-session (zero-copy WebGPU
      import reported silently rotated on iOS 26.3 / iPadOS 26.5 in tfjs issue #8733 VERIFIED;
      iOS 27, LiteRT.js, and Home Screen specifics UNVERIFIED).
    mitigation: >
      On iOS/iPadOS copy frames by default and allow zero-copy import only after a
      known-orientation test image passes on that OS version; monitor orientation continuously
      while RUNNING and reset trajectory/floor check on change.
  - id: RISK-04
    severity: HIGH
    affected_ids: [OBJ-02, REQ-NF-01, REQ-NF-02, ADR-009]
    summary: >
      Sustained mobile thermal throttling and tight bounce-confirmation latency budgets.
    mitigation: >
      60 s certification windows + 5 s live cutoff window, bounded stale-frame dropping,
      mandatory 15-min STAGE-01 + 30-min STAGE-04 endurance, and 240 FPS slow-mo latency
      validation.
  - id: RISK-05
    severity: HIGH
    affected_ids: [ADR-010, REQ-NF-05, REQ-F-12, ADR-005]
    summary: >
      Missing COOP/COEP headers crippling WASM threads, origin changes stranding IndexedDB,
      Safari 7-day tab eviction, HTTPS mixed-content blocking LAN sync, and Stage 3-to-5
      local-to-authenticated ownership binding gaps.
    mitigation: >
      Lock stable header-capable HTTPS origin (ADR-010), log crossOriginIsolated, require Home
      Screen install for saved sessions on iOS/iPadOS, call persist(), ship JSON export+restore,
      serve PocketBase over trusted TLS, and define Stage 3->5 ownership binding in SPEC-BML-002.
  - id: RISK-06
    severity: HIGH
    affected_ids: [ADR-004, REQ-NF-07, DEC-06]
    summary: >
      Model-checkpoint licensing mismatch (Ultralytics AGPL-3.0 obligations; D-FINE Objects365
      restrictions per issue #357; RF-DETR variant differences) and license choice forcing an
      iPhone-unfriendly detector onto WASM.
    mitigation: >
      Permit only COCO-only D-FINE-N / verified Apache-2.0 variants; isolate YOLO26n STAGE-01
      spike in a standalone public AGPL-3.0 GitHub repo; benchmark both before locking
      DEC-06 Part 2.
  - id: RISK-07
    severity: HIGH
    affected_ids: [ADR-006, ADR-007, OBJ-01, REQ-NF-03, REQ-NF-09]
    summary: >
      Python-to-TypeScript drift, evaluation leakage/exclusion bias or single-session
      overfitting, and accidental public-repo or cloud-backup leakage of private footage of
      household minors (ages 6, 9, 11) via Git, iCloud Photos, OneDrive, Google Photos, or AI tools.
    mitigation: >
      Shared golden trajectory fixtures, 3-way multi-day/location session splits with untouched
      final_acceptance, independent in-envelope FN accounting, and strict storage of all video
      clips outside Git repos with cloud backup disabled + cable transfer.
  - id: RISK-08
    severity: MEDIUM
    affected_ids: [REQ-F-03, REQ-F-05, ADR-008, ADR-005]
    summary: >
      Provisional HUD count retractions looking broken, cross-version longitudinal trend
      distortions, and sync resurrection of deleted sessions.
    mitigation: >
      Track/minimize retraction rate in STAGE-02, visibly mark version breaks on trend charts,
      and enforce deletion propagation in sync invariants.
  - id: RISK-09
    severity: MEDIUM
    affected_ids: [ADR-010, ADR-005, DEC-04, ADR-009]
    summary: >
      Browser Local Network Access permission gating (Chrome 142+ VERIFIED; Safari UNVERIFIED)
      may block or prompt when a publicly hosted PWA (ADR-010-OPT-A) syncs to a home-LAN
      PocketBase server.
    mitigation: >
      Test one sync request from the production origin to the LAN backend on each mandatory
      device before locking ADR-005 Layer 2 (or prefer ADR-010-OPT-B same-origin serving if
      blocked).

approved_human_decisions:
  - id: DEC-01
    status: APPROVED_AND_LOCKED
    resolution: >
      Mandatory target devices: iPad Pro (12.9-in, 5th gen, iPadOS 27), iPhone 16 (iOS 27), Microsoft
      Surface Pro 9 (Windows, Intel Core i7-11370H / 32 GB RAM). Keep existing Windows dev environment; defer Mac mini purchase.
  - id: DEC-02
    status: APPROVED_AND_LOCKED
    resolution: >
      Household-only v1 (users ages 6, 9, 11, 41); stationary tripod, 1 player, 1 ball,
      6-15 ft gated envelope (20 ft informational); support all active basketball sizes with
      primary focus on Size 6 (28.5 in); trajectory-inferred dribble counting approved;
      HUD policy locked to fast_retractable_hud (PROVISIONAL HUD, 150 ms median / 250 ms p95
      provisional targets, FINAL saved/scored).
  - id: DEC-03
    status: APPROVED_AND_LOCKED
    resolution: >
      Local-only private dev dataset folder approved on Windows dev machine (strictly outside
      all Git repositories, never uploaded to GitHub, cloud GPUs, third-party annotators,
      external AI inputs, or automatic cloud backups; cable transfer + phone copies deleted).
  - id: DEC-04
    status: APPROVED_AND_LOCKED
    resolution: >
      Free custom-header static host (ADR-010-OPT-A, e.g., Cloudflare Pages) approved for
      Stages 1-4 + Layer 1 offline persistence in STAGE-03; always-on local home machine
      exists for STAGE-05 TLS PocketBase, with longer-term intent to acquire a suitable
      Mac mini as the dedicated home host.
  - id: DEC-05
    status: APPROVED_AND_LOCKED
    resolution: >
      Option A approved: one authenticated household account with subordinate player profiles
      (ages 6, 9, 11, 41), household admin visibility, optional convenience-level PIN, and
      offline access on authorized household devices.
  - id: DEC-06
    status: PART_1_LOCKED_PART_2_DEFERRED_POST_STAGE_01
    part_1_resolution: >
      Approved pragmatic OSI open-source scope exclusions (host OS, browsers, GPU drivers,
      optional dev tools, private local eval footage); approved standalone public GitHub
      AGPL-3.0 repository for the throwaway STAGE-01 benchmark so YOLO26n can be evaluated
      alongside Apache-2.0 candidates; approved public GitHub repository visibility for
      licensing compliance.
    part_2_resolution: >
      Deferred until STAGE-01 results compare YOLO26n vs Apache-2.0 candidates on mandatory
      devices (prefer Apache-2.0 detector if it passes STAGE-01 & STAGE-02; otherwise public
      AGPL-3.0 product repo with YOLO26n).
