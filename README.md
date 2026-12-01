# Aisha Agent - Innlandet Agentic Workflows

## Final examination - Start here

Aisha Agent is the final application: an independent student prototype for Hamar,
Elverum and Gjøvik.

Evaluated application revision: `0562661`.
Final delivery branch: `main`.
Exam-tagged release commit: `a296683`.
Published examination tag: `exam`, pointing to `a296683`.
The evaluated revision is retained in the history of `main`.
The documented evaluation results apply to revision `0562661`.

### Examination documents

- [Requirements register](final_exam/requirements.csv)
- [Technical readiness](final_exam/READINESS.md)
- [Development history](final_exam/CHANGELOG.md)
- [White paper outline](final_exam/report_outline.csv)

Official assignment originals remain available locally and are excluded from Git
tracking. Historical filenames and hashes are retained as source provenance.
The students maintain their academic white paper separately.

### Complete report evidence

- [All report results](output/rapport_resultater_0562661/)
- [Evaluation metrics](output/rapport_resultater_0562661/evaluering/metrics.json)
- [Raw evaluation](output/rapport_resultater_0562661/evaluering/raw.jsonl)
- [Dataset and tables T1-T8](output/rapport_resultater_0562661/evaluering/)
- [Policy comparison](output/rapport_resultater_0562661/evaluering/policy_comparison.csv)
- [Regression logs](output/rapport_resultater_0562661/regresjon/)
- [Repair evidence](output/rapport_resultater_0562661/reparasjoner/)
- [Reproducibility evidence](output/rapport_resultater_0562661/reproduserbarhet/)
- [Qualitative observations](output/rapport_resultater_0562661/brukertest.md)
- [Evidence integrity manifest](output/rapport_resultater_0562661/manifest.json)

### Final evaluation

| Measurement | Result |
|---|---:|
| Python regression | 899/899 |
| Previous Node VM/DOM regression | 39/39 |
| Mechanical evaluation | 56/56 |
| Input perturbation | 8/8 |
| Dependency failure | 20/20 |
| Recovery | 20/20 |
| Exact fixture grounding | 8/8 |
| Structural citation validity | 10/10 |
| Reserved-budget compliance | 100% |
| Task completion | 8/40 (20%) |
| One-call refusal | 2/20 (10%) |
| Bounded correction | 6/20 (30%) |

Synthetic experiments do not establish live model accuracy,
semantic truth or complete municipal coverage.

### Resource controls and limitations

The controlled workflow shares per-run reservations across initial generation
and bounded correction. Defaults are 1,400 reserved output tokens, 64,000 UTF-8
prompt bytes, at most two generation calls and a 90-second monotonic deadline;
individual interfaces may use tighter limits. Generation and cleanup share a
four-worker bound per process. Budget, deadline and revocation checks can stop
further work and result publication. Reserved maxima are not measured token
expenditure, total input/output usage or a monetary cost guarantee.

Caller abandonment and web reset do not fully cancel running work or remote
inference. Synchronous loading, verification and serialization are not forcibly
preempted. Exact excerpt matching is not semantic verification; completed human
usability studies and comprehensive safety certification are not established.
External providers require explicit authorization and may incur charges; live
OpenAI parity and independent verification of native OpenAI citations remain
limitations. See the [documented run controls](#final-exam-run-controls-and-synthetic-scientific-evaluation)
for configuration and residual limits.

### Run Aisha

Run from the repository root with Python 3.12 or 3.13. For live municipal research,
install [the search dependencies](requirements-search.txt) in the selected Python
environment and run Ollama with the installed `llama3.2:3b` model:

```powershell
python -B -X utf8 -m hamar_agent.web --enable-live-research --model llama3.2:3b --port 8765
```

Open http://127.0.0.1:8765/.

Live research requires valid permissions and configuration.
Do not submit personal data.

An offline demonstration needs no external packages, model or assignment files:

```powershell
python -B -X utf8 -m hamar_agent.web --demo --provider mock --port 8765
```

Use one server on the selected port at a time. Optional external-provider setup
is documented in [AI provider configuration](docs/provider-configuration.md).

### Reproduce the evaluation

The normal synthetic workflow and final deterministic campaign need only Python;
they make no live provider calls and do not require either assignment original.

```powershell
python -B -X utf8 -m hamar_agent --fixture fixtures/water-synthetic.json
python -B -X utf8 -m eval.evaluate_verification --final-exam --output output/NEW-campaign
```

Choose a new project-local output directory for each evaluation. Preserve
`output/rapport_resultater_0562661/` as the evidence for the evaluated baseline.

The separate offline delivery check in `harness.research_eval` still requires the
local original assignment PDF and cannot complete from a public clone alone.
Historical results generators also retain documentary assignment references;
do not regenerate or overwrite historical evidence to remove those references.

### Historical development records

The sections below preserve earlier implementation states, test results, branch
policies and pending-work statements. Read their "current" and "latest" wording
in its recorded development context. The final layout, evaluated baseline and
execution instructions above take precedence over superseded descriptions.

---


<!-- FINAL_EXAM_CURRENT_START -->

## Application overview and architecture

Aisha Agent is a student-developed municipal information
assistant for Hamar, Elverum and Gjøvik.

The application provides Norwegian-language interaction,
municipality-aware routing, contextual follow-up handling,
public-source discovery and source-referenced guidance.

It supports local Ollama inference and optional,
explicitly authorized OpenAI inference. Provider
conversations are kept separate.

Where supported by the source, answers can include
official application links, public service contact
information and map-navigation references.

The system does not submit applications or verify
that external forms have been completed.

### Processing architecture

```mermaid
flowchart TD
    A[User question] --> B[Question routing]
    B --> C[Municipality and context resolution]
    C --> D[Public source discovery]
    D --> E[Controlled HTTPS retrieval]
    E --> F[HTML extraction and screening]
    F --> G[Admissible source evidence]
    G --> H[Answer generation and verification]
    H --> I[User interface]
    I --> J[Source references and guidance]
```

Source discovery, evidence admission, generation
and publication are separate processing stages.

Search results and navigation links do not automatically
constitute verified factual evidence.

### Installation and operation

Requirements include Python 3.12 or 3.13,
Ollama for local inference, and optional search
dependencies for live municipal research.

Node.js is used for frontend regression testing.
External OpenAI processing requires separate
configuration and authorization.

For Windows PowerShell setup:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-search.txt
ollama list
```

Install the required Ollama model separately if absent.
The application does not download models automatically.

For the canonical startup, offline demonstration and
reproduction commands, see [Run Aisha](#run-aisha)
and [Reproduce the evaluation](#reproduce-the-evaluation).

### Representative evaluation questions

The development tests included questions concerning
day centres, home assistance, safety alarms and
school-age childcare, as well as short follow-ups.

Examples include:

- Jeg vil p? dagsenter i Ridabu?
- Hvordan s?ker jeg?
- Hvordan s?ker jeg om trygghetsalarm i Elverum?
- Hvordan s?ker jeg SFO-plass i Gjøvik?
- Hvilke dagtilbud finnes i Gjøvik?

These are representative test inputs, not a claim
that every question has a verified current answer.

### Implementation modules

| Module | Responsibility |
|---|---|
| `hamar_agent/web.py` | Local web server and HTTP API |
| `hamar_agent/chat.py` | Model and conversation orchestration |
| `hamar_agent/question_router.py` | Intent and context routing |
| `hamar_agent/discovery.py` | Source discovery and relevance |
| `hamar_agent/internet_research.py` | Public research workflow |
| `hamar_agent/live_research.py` | HTML extraction and screening |
| `hamar_agent/research.py` | Municipal research policies |
| `hamar_agent/web_assets/` | User interface |
| `eval/` | Python regression tests |
| `harness/` | Evaluation and frontend checks |

### Historical integration validation

A development-stage evaluation on 25 November
recorded 11 passing targeted Python tests,
39 deterministic frontend checks,
9/9 HTTP 200 responses and 6/9 broad functional
checks before subsequent corrections.

A separate targeted retest passed 2/2 cases.
These observations refer to successive
development states, not the final synthetic
evaluation campaign.

The final evaluated results, their denominators
and reproducibility instructions are provided
in the opening sections of this README.

### Security and limitations

The application implements bounded retrieval,
source screening, privacy controls, citation
checks, request budgets and controlled publication.

Source matching does not guarantee factual truth.
Complete municipal coverage, live OpenAI parity,
human usability and WCAG conformity are not
established by the automated tests.

The application is a student prototype, not
an official municipal service.

### Development provenance

The final delivery is published on `main`.
The evaluated revision is `0562661`.

Development history is retained in
[CHANGELOG](final_exam/CHANGELOG.md), the
Git history and the preserved evidence files.

The detailed pre-consolidation README remains
available at commit `a296683`.

<!-- FINAL_EXAM_CURRENT_END -->

Aisha Agent (also named Hamar KommuneAgent in earlier records) is a two-student KIUA-2003 project at the University of Inland Norway. Its active municipal pilot covers Hamar, Elverum and Gjøvik; the register retains all 46 Innlandet municipalities. One web application provides local Ollama and OpenAI gpt-4.1-mini chat.

The real-source workflow retrieves reviewed local excerpts, asks a local model to select one complete paragraph, verifies its source and exact wording, and returns an official citation or a refusal. It permits at most one correction followed by mandatory re-verification. This is an extractive prototype: evidence matching establishes traceability, not factual truth, complete municipal coverage or semantic verification of paraphrases.

**Release status:** The Aisha Agent release is preserved at commit `a296683` and referenced by the published `exam` tag. The `main` branch contains this release and may receive subsequent documentation updates. The controlled evaluation applies to revision `0562661`; later documentation changes do not constitute a new evaluation. Compulsory 2 materials remain historical development evidence. The academic report and formal examination submission are separate deliverables.

## Current entry points and reproduction

[Final readiness](final_exam/READINESS.md) is the current acceptance and evidence
map; [CHANGELOG](final_exam/CHANGELOG.md) preserves the decisions. Dated sections
below retain earlier implementation states and source-approval policies. Their
test counts and permissions are not acceptance of today's working files.

**Historical source-validation finding (November 2026).**
An earlier Elverum test retrieved HTML but returned `research_no_sources`
during source admission. Subsequent development addressed extraction,
relevance filtering and source-supported municipal guidance.

Later tests documented selected successful source-backed interactions,
but complete municipal coverage and general factual accuracy remain
unverified. HTTP 200 and passing scripted tests alone do not establish
answer correctness.

PDF and Office fact extraction remain unsupported. External source
content is treated as untrusted data, subject to provenance, privacy,
context and publication controls.

Use the repository root as the working directory. Offline operation needs only
Python3.12 or3.13. These commands need no API key, model, local catalog or search
package and do not overwrite historical evidence:

```powershell
python -B -X utf8 -m hamar_agent --fixture fixtures/water-synthetic.json
python -B -X utf8 -m harness.offline_tests
python -B -X utf8 -m harness.heldout_search_eval
node harness/browser_smoke.cjs --unit
```

Node24.14.0 is the locally tested UI runtime. Node checks use a deterministic DOM
model; browser rendering, mobile layout and screen readers need separate tests.
CI now selects both Python versions and the Node UI contracts; the updated
GitHub job itself has not yet run. For fresh quantitative/qualitative evaluation
artifacts, use a new output directory for each run:

```powershell
python -B -X utf8 -m harness.request_bound_eval --output output/request-bound-review
python -B -X utf8 -m harness.research_eval --output output/source-contract-review
```

The first command measures scripted source/model contracts and writes
`dataset.json`, `raw.jsonl`, `metrics.json` and tablesT1–T8. Report task completion
separately from correct refusals. Latency and correctness from scripted adapters
are not genuine model/site performance. Qualitative usefulness needs review of
actual answers. The second command runs synthetic source contracts without
external retrieval or model calls. Existing output directories are refused.

For automatic public research, use the existing `.venv` with
[requirements-search.txt](requirements-search.txt) already installed, start
Ollama with an installed server-allowed model, then run:

```powershell
.\.venv\Scripts\python.exe -B -X utf8 -m hamar_agent.web --enable-live-research --port 8000
```

Open <http://127.0.0.1:8000>. The five-step introduction leads to either chat;
municipal research starts on Send. No per-question checkbox is needed. No model
is downloaded automatically. Public search receives only screened, minimized
queries. Reviewed local-source and synthetic modes remain explicit separate
interfaces; they never replace failed real retrieval with fictional facts.

On a clean machine, the following setup requires operator authorization and
network access; it was **not executed** in this cleanup:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-search.txt
```

The tested Python3.12 standard-library environment does not prove
that DDGS is installed there. Keep credentials out of commands, prompts and Git;
`.env.example` documents settings, and `.env` files are not loaded automatically.
OpenAI needs its optional SDK and explicit privacy/cost permissions. Tests here
make no paid OpenAI call, and evidence transfer requires its own authorization.

## Historical development: public-source retrieval

Development on 23-24 November 2026 addressed
public-source discovery, controlled HTTPS retrieval,
HTML extraction and municipal evidence admission.

The retrieval workflow combined DDGS search with
bounded source acquisition, DNS/TLS validation,
robots-policy checks, request budgets, privacy
screening and source-specific publication controls.

An Elverum investigation identified two separate
source-processing issues: legitimate article content
excluded by an enclosing HTML form, and extracted
source units rejected by the conditions filter.

The resulting development focused on preserving
relevant headings, procedural conditions and source
context without admitting interactive controls,
unsupported claims or untrusted instructions.

These historical observations document technical
development, not complete live municipal coverage
or verified factual accuracy.

The original detailed implementation record,
including transport diagnostics, intermediate
tests, constraints and failure investigations,
is preserved in the
[original README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

## Historical research and UI development (12 November 2026)

This development phase introduced municipality-aware research
policies, bounded conversational context and source-specific
verification requirements.

The architecture separated municipal identity, source
authorization, retrieval, evidence selection and publication.
Official sources remained subject to provenance, privacy
and expiry checks.

The interface introduced Norwegian-language guidance,
model selection and navigation that preserved conversation
context without automatically initiating model calls.

The development evaluation documented 571 passing offline
test methods and 24 deterministic frontend test groups.
Additional scripted research contracts evaluated routing,
source binding, provider behavior and controlled refusals.

A separate local Ollama experiment examined source-grounded
generation using fictional excerpts. These observations
were development evidence, not proof of live municipal
accuracy or general user benefit.

This section describes the historical development state.
The final application, evaluation results and current
execution instructions are documented above.

The complete original record, including intermediate
experiments and technical limitations, is preserved in
the [README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

## Historical request-bound source policy (12 November 2026)

Every new source-bearing municipal search/answer/direct run must use a complete,
validated source observation from its own active request. Source admission and
final publication reject a different, completed, aborted or revoked request.
Historical catalogs cannot be production fallback; ordinary chat remains separate.
Invalid/private/unsupported inputs and metadata/control requests do not retrieve
source content or make model calls.

**Historical status (12 November 2026).**
At this development stage, real source acquisition was disabled,
and the eight historical source approvals had not been renewed.
Municipal questions were required to fail closed unless network
access, non-personal input, source approval and reuse conditions
were satisfied. No live source observer was configured in this
phase. Synthetic tests demonstrated the control mechanism,
not the factual accuracy or freshness of municipal sources.

The immutable request corpus preserves exact approved excerpts and records
`retrieved_at`, optional source `published_at` and HTTP `last_modified` separately.
Unknown dates remain unknown. Public cards hide detailed timestamps and show only
necessary cautions. Source failure publishes no answer and does not claim a new
check. Reset stays outside the lazy answer panel and invalidates conversation
publication; it does not cancel a remote inference or already-admitted operation.

The next section records the **superseded historical policy** and evidence. Its
contents are retained for provenance, not current production instructions.

## Historical runtime policy before 2026-11-12: retained municipal dataset

The owner has explicitly removed expiry as a runtime stop for the **exact eight
existing local source records and 39 retained paragraphs**. This supersedes the
earlier expiry-blocked runtime status described in the historical renewal notes
below. This is **historical access, not renewed approval**: the manifests still
record review on 2026-10-21 and expiry on 2026-10-28, without rewriting history.
After expiry, search results, AI evidence/citations and the existing web UI show
that approval has expired and information is historical, not newly approved or
updated. The source list and JSON provenance also expose that status.

The exception is bound to canonical SHA-256 fingerprints of all eight original
approval records and complete catalog documents. It cannot admit a modified or
unrelated expired dataset. Source identity, content/paragraph/provenance checks,
query privacy checks, exact-quote verification and disabled municipal HTML
acquisition remain in place. No new runtime mode or synthetic fallback was
introduced. `PageApproval.current()` still reports the recorded approval's
actual validity. Historical access has no automatic November 28 shutdown; it
does not change the source approval expiry to November 27.

**Actual validation:** 374 offline tests passed. With scoped application clocks
on **2026-11-20** and **2026-11-27**, the real local catalog loaded all eight
sources/39 paragraphs; every source was searchable and produced an actual
`ollama:llama3.2:3b` answer with zero evidence-verification findings and historical
provenance. There were 16 direct source inferences and two portal AI answers.
The real-source web page returned HTTP 200 on both dates. These are tests run
now with simulated dates, not proof of future machine/model availability or
future factual correctness. See the [sanitized validation record](docs/historical-source-access-validation-20261027.json).

Use the existing web application, with Ollama running and the original ignored
local catalog present:

```powershell
python -B -X utf8 -m hamar_agent.web --real-sources --provider ollama --model llama3.2:3b --ollama-timeout 90 --port 8000
```

Open <http://127.0.0.1:8000>. A Git clone does not include the local catalog.
Historical access is not municipal permission or a legal clearance: the
documented reuse-rights uncertainty remains. The original public-health p1
wording is retained as requested; its adoption wording remains unsupported by
the inspected PDF, and the separately approved correction has not been applied.
Consult the official sources for current facts, particularly dates, fees and
conditions. The PDF correction and a genuine source renewal are separate from
this owner-authorized historical runtime policy.

## Requirements and setup

- Python 3.12. Historical evaluation records identify Python 3.12.10.
- No third-party Python packages or credentials are needed for synthetic operation or the standard-library Ollama application.
- Real local inference additionally requires a running Ollama server, an installed server-allowlisted model, and an eligible approved local municipal catalog.

Open the repository in a terminal or IDE and use its root as the working directory. Check the interpreter:

```powershell
python --version
```

An isolated environment is optional. If desired, create one and use its interpreter for the commands below:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe --version
```

Offline and general Ollama chat need no package installation. Automatic public search additionally uses [requirements-search.txt](requirements-search.txt), pinned to the owner's existing DDGS9.16.1 environment. DDGS and its pinned dependencies declare Python3.12/3.13 compatibility; actual installed-package testing here is on3.13. The3.12 environment has no DDGS/lxml installed, so its optional installed-parser check is explicitly skipped, not called an actual3.12 DDGS pass. OpenAI is an optional external provider, disabled by default. Install its separate [requirements](requirements-openai.txt) only after external processing has been explicitly authorized; follow the [provider configuration guide](docs/provider-configuration.md). No provider automatically falls back to a paid service. No installation was performed by the agent.

The application reads process environment variables. [.env.example](.env.example) is a reference; the application does not load `.env` files. Keep credentials in ignored local configuration and never commit them.

## Run the synthetic walking skeleton

From the repository root:

```powershell
python -B -X utf8 -m hamar_agent --fixture fixtures/water-synthetic.json
```

Expected output is JSON on standard output with the explicitly synthetic source, two supported claims, evidence references and no verification findings. This path uses the mock provider, needs no catalog or model, and makes no municipal retrieval request. It checks orchestration and evidence matching, not real-model quality.

The historical result is preserved in [walking-skeleton-synthetic.json](comp2/evidence/walking-skeleton-synthetic.json), with command metadata in [new-command-register.json](comp2/evidence/new-command-register.json). Running the CLI command above does not overwrite either file.

For the offline demonstration website:

```powershell
python -B -X utf8 -m hamar_agent.web --demo --provider mock --port 8000
```

Open <http://127.0.0.1:8000>. Run only one server on the chosen port; reuse an existing appropriate server rather than starting a duplicate. In PyCharm, select Python 3.12 and run the module with the repository root as the working directory; do not execute `hamar_agent/__main__.py` as a standalone script.

## Historical reviewed-catalog workflow (Compulsory 2)

This section documents the earlier local-source workflow
and its source-approval and renewal procedures.

The application still supports `--real-sources`, but the
historical catalog is not included in a clean Git clone.
Its eight recorded source approvals expired on
28 October 2026. Historical access does not constitute
renewed source approval.

The original procedures and technical requirements
are retained below for reproducibility and provenance.

For the final Aisha Agent startup, see
[Run Aisha](#run-aisha).

Real mode requires all of the following:

1. An existing, lawfully obtained and individually approved local catalog at `output/municipal-catalog.json`.
2. Exact URL- and paragraph-specific approval and provenance matching the reviewed manifests, with valid review and expiry dates.
3. Ollama already running locally, with the chosen model installed and allowed by server configuration. The documented model is `llama3.2:3b`; the application never installs or downloads models.

The catalog is ignored local data and is not supplied by a Git clone. The recorded source approvals expire on **2026-10-28**. Missing, expired or ineligible sources must cause real mode to refuse operation; do not extend dates simply to reproduce a result. Reproduction on a new machine requires separately authorized access to eligible excerpts.

### Source Approval Validity and Extension Request — Instructor Note

The latest owner instruction restores **2026-11-27** as the requested expiry for all eight existing municipal sources. The [original November 27 authorization](docs/source-renewal-owner-authorization-20261027.json) is reused; the [intermediate November 20 decision](docs/source-renewal-owner-authorization-20261027-to-20261120.json) is preserved as historical evidence. Source content and all 39 paragraph hashes are unchanged. Original source review remains **2026-10-21**, and actual active expiry remains **2026-10-28**. The owner authorization is not a substitute for unperformed source/privacy/provenance decisions.

All eight records in [the approval manifest](docs/approved-service-pages.json), and their corresponding entries in [the reviewed selection](docs/reviewed-service-selection.json), carry that original expiry:

| Source ID | Reviewed service | Retained paragraphs | Renewal to 2026-11-27 |
| --- | --- | --- | --- |
| `hamar-sfo` | School-age childcare | 5 | Pending reuse-basis clearance |
| `hamar-byggesak` | Building without an application | 5 | Pending reuse-basis clearance |
| `hamar-folkehelse` | Public-health knowledge base | 4 | Pending reuse-basis clearance |
| `hamar-bibliotek` | Municipal library | 5 | Pending reuse-basis clearance |
| `hamar-kommuneplan` | Municipal community plan | 5 | Pending reuse-basis clearance |
| `hamar-drikkevann` | Drinking water | 5 | Pending reuse-basis clearance |
| `hamar-parkering` | Parking locations and payment | 5 | Pending reuse-basis clearance |
| `hamar-luftkvalitet` | Air quality | 5 | Pending reuse-basis clearance |

**Current renewal outcome: zero renewed, eight pending, zero rejected. powerNeron has confirmed human review and conditional approval; the reuse basis remains unresolved. Controlled activation is implemented but has not been applied to these sources.** Read-only comparison of the existing local catalog against both manifests confirms matching official HTTPS URLs, source identities, paragraph hashes and unique paragraph IDs, combined text hashes, recorded raw hashes and expiry metadata for all eight sources. All 39 retained paragraphs pass the existing limited privacy-pattern screen. Retrieval/index timestamps are recorded from 2026-10-21. These checks establish consistency of the retained material, not current website content, current robots permission or a new privacy clearance. The recorded `no_personal_data` assertion and pattern screen are not a fresh human review; raw-page and robots hashes were not reverified against newly acquired material. No municipal HTML was fetched or imported.

Existing local evidence under `output/final-technical-evidence/` includes a bounded catalog privacy review and `source-renewal-review-20261022.json`. The latter records all eight human renewal approvals as pending, no expiry updates, and an older requested target of 2026-11-30. That historical evidence is unchanged. The new owner authorization is recorded separately; it does not retroactively change the earlier findings or supply a new source/privacy reviewer sign-off.

An extension requires a documented, authorized re-review of each exact source URL and approved excerpt under the [source-review process](docs/source-review-process.md), including privacy, service facts, hashes and provenance. Record the actual review date, responsible reviewer using an appropriate project identifier, affected sources, authorization and resulting expiry only when those steps have really been completed. No qualifying new source/privacy re-review or activation was established in this update. The conditional owner authorization therefore leaves the approval manifests, active catalog and historical evidence unchanged.

The legacy content-change proposal workflow remains non-activating, and expired approvals cannot be renewed through its proposal decisions. A separate owner-controlled unchanged-content renewal path is now implemented in `source_admin.activate`: it validates the recorded owner authorization, exact input bytes, all source reviews and their current sanitized provenance evidence before changing expiry metadata. The owner may personally perform and document the required source/privacy review using the `project-owner` role; no independent municipal or instructor approval is implied. A role declaration without completed checks is insufficient.

To complete renewal, an authorized source reviewer and privacy reviewer must document the exact URLs and paragraph scope, an actual review date, the service-fact checks (including dates, numbers, fees and conditions), privacy eligibility and permitted source/robots provenance. Use project identifiers rather than private personal details, and record an explicit source-specific decision for the requested expiry. Current eligible material must be supplied through an authorized non-personal input boundary; do not fetch raw HTML to fill the gap. Only after those checks may the controlled activation command update approval/selection expiry and active catalog expiry together. It preserves original `reviewed_on` dates, source content, all paragraph/raw/text/robots hashes and retrieval/index timestamps; the actual new review dates and reviewer identifiers belong to the new transaction audit. The existing proposal `decide` command alone cannot renew sources. No production activation or expiry edit has been performed.

Earlier validation on 2026-10-27, before the activation implementation, passed all 318 then-existing offline tests. With the original approvals still current, real-source web startup returned HTTP 200 and loaded eight documents using `ollama:llama3.2:3b`. One bounded real-source CLI call for `hamar-drikkevann` returned one claim with zero verification findings. This exercised the existing 2026-10-28 approvals, not a November renewal, and does not establish factual correctness, fresh source review or all-source model quality. No municipal requests were made, and no historical results were overwritten.

The earlier [implementation validation record](docs/source-renewal-validation-20261027.json) documents the completed 350-test offline run, synthetic workflow, real-source Ollama web startup, municipal search and one evidence-checked AI answer. The actual renewal check still reports eight incomplete human reviews (exit `3`); no production activation was attempted. All eight approval/selection/catalog records agree on **2026-10-28**. These successful software checks do not activate the authorized November target or verify the separate academic report.

The subsequent [technical-completion validation](docs/source-renewal-technical-verification-20261027.json) records 356 passing tests, all technical metadata completed for eight sources/39 paragraphs, and successful real-source startup, search and one Ollama answer. It lists the exact remaining human review fields and source-specific factual assessment items. Provenance file paths and hashes are now populated from real local files, but those files are unchecked review drafts, not approved current-source evidence. Actual expiry remains **2026-10-28** for all eight sources.

### Examiner access on November 20: verified date behavior

The owner supplied October 30, 2026 as the submission date and November 20, 2026 as the required examiner-access date. **The actual project sources are not yet usable on November 20:** all eight still expire on October 28. The [simulated-date validation](docs/source-renewal-date-validation-20261027.json) exercised the actual approval/catalog data and runtime loaders with a test-only scoped clock: on November 20, new loading was refused, already-loaded search returned no results, AI refused for insufficient eligible evidence, and no model generation occurred. November 28 likewise correctly refused expired sources. The system clock and production expiry checks were not changed.

Six new offline regressions separately prove that a genuinely authorized renewal of a synthetic temporary test package loads, searches and answers on November 20, includes November 27 itself, and refuses new startup and already-running search/AI on November 28. Those positive cases are not activation of the eight project sources. The complete suite passes 362 tests. Current-date local Ollama web startup/search/one AI answer also passed under the original October 28 approvals. November examiner access remains blocked until the documented human content/privacy/provenance review is completed and the actual renewal transaction succeeds. No fresh official-page check was performed: the approved workflow still has no authorized non-personal delivery boundary for new raw HTML acquisition.

An intermediate owner target was **November 20 inclusive**; that dated decision and its validation remain historical evidence. The existing workflow accepts that target without code changes. Its check still returns exit `3` for all eight missing human reviews. Actual records were checked with simulated November 20 and November 21: both refuse startup, return no eligible search evidence and refuse AI before model generation because the records still expire October 28. This verifies expiry enforcement, not the requested November 20 availability. Current-date local Ollama source loading, search and one verified AI answer passed. The current owner-decision record lists every missing review/attestation field; the old November 27/28 regression evidence remains unchanged historical evidence.

### Official-source comparison and remaining review decisions

The [actual official-source observations](docs/source-review-official-observations-20261027.json) compare all 39 retained paragraphs: 38 match the official rendered text after whitespace/link normalization. All eight URL views were available, but provider-reported crawl ages range from today to two months, so this is not proof of live page-body identity for every source. No HTML was imported into the knowledge base and no personal contact details were copied into project evidence.

One paragraph remains unresolved: `hamar-folkehelse:p1` says the document was **adopted** on February 21, 2024. That statement was not located in the official page view. The linked official PDF instead says it was **treated by the municipal council on 21.02.2024**. Treatment is not automatically evidence of adoption. Supply the actual adoption/source evidence or make a separately reviewed correction; do not certify this paragraph unchanged merely from the date match. Parking paragraph p4 belongs to **zone 3211**, not every parking location.

A direct HTTPS observation of robots.txt on 2026-10-27 returned HTTP 200 and SHA-256 `52b871e73c993dd13ffb8bb1760cddf1bf5ce5eb4175d31234d6f474b2a0adfc`, different from the historical pinned `b05e0051ef9bb54c62b82ed2dd8880438ff2a3032d0ffb40009eac5e965df6fd`. The observed policy allows all eight paths for the checked project/research agents with a five-second minimum interval. This is a robots-access observation, not a reuse license or privacy guarantee; preserve the historical hash and explicitly review the new observation rather than relabelling it as unchanged.

The local worksheet contains these findings. powerNeron has since supplied a project-owner review declaration and conditional approval, recorded at the actual UTC decision time in ignored local audit records. This does not establish unresolved reuse rights or activate the PDF correction. No November activation or production expiry change has been performed.

### Owner-controlled renewal: review, check, activate

**Latest rights assessment (2026-10-27; 367 offline tests passed):** powerNeron has expressly confirmed
human review and conditionally approved continued use, including the proposed
public-health correction supported by the official PDF. The remaining issue is
the documented reuse basis, not another owner authorization. The
[rights assessment](docs/source-reuse-assessment-20261027.json) distinguishes
public access, copyright, privacy and publication. No applicable municipal
licence or source-specific statutory clearance has been established for all 39
verbatim excerpts. Local inference, short length, attribution and academic use
alone do not establish that clearance. No source permission flag has been
invented; actual expiry remains **2026-10-28**, with **0/8 renewed**. Earlier
statements about pending owner review above describe the earlier review state.
The approved public-health correction is prepared locally but is not active:
its PDF provenance differs from the existing exact HTML-source approval.

For explicit navigation without loading any municipal text, run:

```powershell
python -B -X utf8 -m hamar_agent.exam_links
```

This separate, offline **link-only examination mode** lists eight official
reference URLs with project-authored topic labels. It reads no catalog or
approval files, fetches nothing, does not call Ollama and makes no current
service-fact or source-approval assertion. It is never selected automatically
when real mode fails. Follow the links manually for current municipal guidance.
It is not a successful November real-source AI test. A future fact-answer mode
would require separately reviewed fact-only inputs; this command does not
relabel the existing verbatim catalog as free-to-reuse facts.

This is an offline, all-or-nothing renewal of the entire authorized source set, not content admission. No source is changed if any review is missing or rejected. All required human review and provenance observations must be on the activation's current UTC day, not in the future. A project-owner review is a local attestation; the tool does not authenticate identity or independently establish the truth of the review. Protect the local files and audit directories accordingly.

Prepare an unchecked review draft, using a new output filename in an existing directory:

```powershell
$renewalInputs = @('--owner-authorization', 'docs/source-renewal-owner-authorization-20261027.json', '--approvals', 'docs/approved-service-pages.json', '--selection', 'docs/reviewed-service-selection.json', '--catalog', 'output/municipal-catalog.json')
python -B -X utf8 -m hamar_agent.source_admin prepare-renewal @renewalInputs --output output/source-renewal-review-20261027.json
```

Preparation does not perform a human review: every decision is `pending`, every check is `false`, and review timestamps/identifiers are empty.

Automatically complete the verifiable local metadata before the owner reviews it. Use a new technical-evidence directory:

```powershell
python -B -X utf8 -m hamar_agent.source_admin complete-renewal-technical @renewalInputs --reviews output/source-renewal-review-20261027.json --output-dir output/source-renewal-technical-20261027
```

This verifies all eight source bindings and 39 paragraph hashes, records eight separate technical checks per source, creates actual hash-bound provenance draft files, and fills their relative paths/digests in the review JSON. It preserves the original draft as `review.before.json` and creates a local `owner-review-items.json` containing the exact retained paragraphs and assessment items. These ignored local files are not published. It never sets human decision/check/identity fields, invents source-observation timestamps or silently rebinds a changed reviewed file. The existing local draft has now been technically completed this way; all eight human decisions remain pending. Missing provenance file paths and hashes are therefore no longer the blocker. For **each of the eight source entries**, the owner must:

1. Actually review the exact URL, unchanged retained paragraphs, current service facts, privacy eligibility and permitted source/robots provenance. Use authorized non-personal material; do not acquire/import raw HTML. If hashes, paragraphs or provenance differ, this expiry-only path must refuse the record; a separate content-admission process is needed.
2. Complete `decision` (`approve` or `reject`), `reviewer` (a GitHub-style project identifier), `reviewer_role` (`project-owner` or `source-and-privacy-reviewer`) and the genuine timezone-aware `reviewed_at`. Set the seven named `checks` to `true` only for checks actually completed; leave missing checks false. The same owner may perform the combined review without claiming independent approval.
3. Open the provenance draft file created by technical completion (or copy `provenance_template` into a separate sanitized `.json` file beneath the review file's directory if that step was not used). Preserve the source/URL/paragraph/hash binding. Set its actual `observed_at`, and complete its four `checks` only after verifying current service information, source permission, the non-personal input boundary and original hash provenance. The required `input_boundary` is `authorized_non_personal_material`. No raw document, personal data or credentials belong in that evidence file.
4. Set `provenance_file` to that file's forward-slash relative path and `provenance_sha256` to its SHA-256 after editing. For example, `(Get-FileHash -LiteralPath output/REVIEWED-source-provenance.json -Algorithm SHA256).Hash.ToLowerInvariant()` computes the digest; it does not perform the review. Do not alter the draft's authorization/input hashes, target expiry, source IDs, paragraph IDs or content hashes. Evidence observation must precede the review on the same UTC day.

Inspect eligibility without changing the manifests:

```powershell
python -B -X utf8 -m hamar_agent.source_admin check-renewal @renewalInputs --reviews output/source-renewal-review-20261027.json
```

Exit `0` means eligible, not activated or academically approved; `3` means blocked with per-source missing checks/fields; `2` means invalid inputs or an operational failure. Only after a successful check, stop the application and use a new transaction directory:

```powershell
python -B -X utf8 -m hamar_agent.source_admin activate @renewalInputs --reviews output/source-renewal-review-20261027.json --transaction-dir output/source-renewal-transaction-20261027 --confirm 'renew 2026-11-27' --application-stopped
```

This command acquires an exclusive lock and preserves byte-identical original files, proposed files, owner authorization, reviews and provenance evidence in that transaction directory. It verifies all input bindings, stages schema-valid data, changes only the three expiry fields, verifies the resulting bytes and writes `COMMITTED.json`. Handled partial-write/audit failures restore the original bytes; unsuccessful rollback leaves a lock and recovery journal. A stale review, changed input, reused transaction, unexpected concurrent modification or rejected privacy decision cannot be silently accepted. Keep all transaction directories as evidence; restart the application only after successful commit verification.

Three separate filesystem replacements are **not crash-atomic**. Keep application processes stopped during activation. After a crash/interruption, inspect `PREPARED.json` and the final marker before restarting. For an uncommitted prepared transaction with its matching lock, verified recovery restores originals without changing content or historical audits:

```powershell
python -B -X utf8 -m hamar_agent.source_admin recover-renewal --transaction-dir output/source-renewal-transaction-20261027 --approvals docs/approved-service-pages.json --selection docs/reviewed-service-selection.json --catalog output/municipal-catalog.json --application-stopped
```

Recovery refuses committed transactions, mismatched paths/hashes and unknown concurrent edits. A failure before `PREPARED.json` needs manual inspection of the untouched inputs/staging directory and lock; do not delete locks or edit manifests blindly. The retained original files and existing historical manifests are never rewritten to make an audit pass. Historical copies retain their old expiry intentionally. After a genuine activation, README status must be updated from the committed audit; today all eight remain at 2026-10-28.

Runtime validation accepts a recorded approval only from its review date through its expiry date, inclusive, using the system date. The application must continue refusing expired, missing or ineligible sources; indexed expired documents are excluded from search. The synthetic CLI/web demonstration and offline tests remain available independently of municipal-source approval or Ollama. The project does not automatically fetch or approve municipal website content, renew approvals or download models. Raw HTML acquisition and snapshot import remain disabled.

**Raw municipal HTML acquisition and import are disabled, including offline snapshot parsing.** Historical acquisition instructions and observations do not authorize new retrieval. Do not recreate or renew a catalog from HTML until an approved input process establishes that personal information is never received or processed.

After satisfying the local requirements, inspect installed models and start real mode:

```powershell
ollama list
python -B -X utf8 -m hamar_agent.web --real-sources --model llama3.2:3b --ollama-timeout 90 --port 8000
```

Open <http://127.0.0.1:8000> and, for example, ask `Hva kan jeg bygge uten å søke?`. Check the displayed excerpt, verification status and official source link. The website lists only model tags both installed locally and allowed by the server. Default web startup uses real-source mode; synthetic mode requires the explicit demo flags.

A source-based CLI run is also available:

```powershell
python -B -X utf8 -m hamar_agent --real-sources --source hamar-byggesak --model llama3.2:3b --ollama-timeout 90
python -B -X utf8 -m hamar_agent --real-sources --source hamar-drikkevann --model llama3.2:3b --ollama-timeout 90 --output output/NEW-result.json
```

Use a new output filename: JSON export is exclusive and does not overwrite existing results. The CLI source run and the browser's question-based retrieval are distinct checks. An opt-in local-model synthetic example is documented separately:

```powershell
python -B -X utf8 -m hamar_agent --source synthetic-verification-demo --provider ollama --model llama3.2:3b --ollama-timeout 90
```

Real mode never silently substitutes synthetic data when its catalog, model or verification fails. See the [real-source workflow and historical test evidence](docs/real-source-workflow.md), [source review process](docs/source-review-process.md) and [provider configuration](docs/provider-configuration.md).

### Portal search and catalog loading

Ordinary municipal search uses `/api/search` over the reviewed local paragraph index and never invokes a model. The independent AI form uses `/api/answer`, performs its own retrieval and sufficiency check, and does not require a preceding ordinary search or reuse its category selection. A new or edited question clears the previous answer/download state. The index uses word-based retrieval and ranking, not semantic/vector search or whole-site crawling. Missing indexed evidence does not mean that a municipal service does not exist.

Follow-ups retain only bounded, volatile topic context and repeat retrieval; previous model answers are never evidence. Reset/model changes clear context. Do not enter personal information. POST bodies and privacy-pattern screening do not guarantee that arbitrary user input contains no personal data. Real-mode refusal must not trigger a synthetic or paid-provider fallback.

For an existing eligible catalog at a non-default path, use the current real-source loading options:

```powershell
python -B -X utf8 -m hamar_agent.web --real-sources --catalog LOCAL_CATALOG.json --approvals docs/approved-service-pages.json --model llama3.2:3b --port 8000
```

Repeat `--catalog` only for individually reviewed eligible catalogs matching the supplied approval manifest. Loading rechecks identity, URL, paragraph hashes, provenance and expiry; it does not acquire HTML or renew approvals. Do not combine real catalogs with `--empty-index` or treat old snapshot-import commands as supported ingestion. No web endpoint can approve sources, upload pages or enable fetching.

### JSON output and file saving

Use `--output` with an unused filename in an existing parent directory, preferably ignored `output/`. Successful CLI saving writes UTF-8 JSON and prints the same result to stdout. Exclusive creation prevents overwriting existing files; handled saving/serialization failures report an error on stderr and exit `2` without success JSON. No parent directories, filenames, retries or backups are created automatically.

Exclusive creation is not atomic completion or crash durability: interruption/write failure can leave a partial new file, and a stdout failure after saving can leave a valid file. Export does not add privacy detection or establish semantic correctness. Review new outputs before sharing; never regenerate historical evidence in place.

## Architecture and boundaries

The application uses Python's standard library, a local search index, local HTTP interfaces and versioned JSON results. Ordinary service search does not invoke the model. The AI form performs its own retrieval and sufficiency checks before invoking the provider.

The runtime stages are:

1. Apply privacy/topic constraints and check source eligibility and validity.
2. Retrieve approved local paragraphs and determine whether evidence is sufficient.
3. Ask the configured provider to select a whole reviewed paragraph.
4. Check paragraph identity, verbatim claim/evidence support and provenance through the existing verifier and strict adapter.
5. Permit at most one correction, re-verify, and return a cited result or safe refusal.

Human source admission precedes runtime. There is no autonomous crawling, source approval or unrestricted shell execution by the model. See the [workflow contract](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/full-system-contract.md), [integration guide](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/full-system-web.md), [summary and verification design](docs/summary-verification.md) and [workflow figure](comp2/figures/aisha-workflow.pdf). JSON export constraints are documented above.

### Privacy and security

Do not collect or process personal data. Public availability is not permission. Use synthetic fixtures for development and explicitly reviewed non-personal excerpts for real operation. Reject uncertain input and treat external source text as untrusted data rather than executable instructions. Source categories based on [Hamar's official menu](https://www.hamar.kommune.no/meny/) do not authorize ingestion.

The local web service binds to loopback and applies Host/Origin and session-token checks. Query topics, model choices, context lifetime and exported results are bounded. These controls and exact-paragraph verification reduce risk but do not establish universal security or semantic correctness. Keep Ollama local; do not expose it through a public tunnel.

Content-update comparison and its legacy decision records remain offline and proposal-only. They do not activate excerpts, renew approvals or fetch pages. The separately gated owner-controlled expiry renewal below does not enable content imports or network retrieval. Follow the [source-update policy](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/source-update-proposals.md) and [source proposal administration guide](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/source-proposal-administration.md). Historical raw-HTML processing remains an unresolved assignment-compliance concern; excerpt filtering alone does not establish that no personal data was received.

## Tests and evidence verification

### Offline evaluation harness

Run the full offline suite from the repository root:

```powershell
python -B -X utf8 -m harness.offline_tests
```

The full offline suite passes **362 tests**, with zero failures or errors: the existing 318 plus 44 unchanged-content renewal regressions. This includes 36 package-verifier regressions using temporary synthetic packages. These results do not certify live Ollama operation or authorize municipal-source use. The synthetic web demonstration above uses the mock provider and remains runnable without source approvals.

The harness blocks real sockets and DNS while discovering `eval/test_*.py`. It needs no model, credentials or municipal network access. To retain a new log, supply an unused path:

```powershell
python -B -X utf8 -m harness.offline_tests --output output/NEW-offline-tests.txt
```

For direct unittest discovery, the established command is `python -B -X utf8 -m unittest discover -s eval -p 'test_*.py' -v`; prefer the harness when whole-suite network blocking is required. Test pass rates are not estimates of factual accuracy or general reliability.

### Active application checks versus historical archive audits

The offline suite and synthetic CLI/web commands above validate the active application. The ten Markdown files on `main` provide current setup, architecture, source-review, provider, assignment and verification instructions. Historical analysis, meeting/decision records, prompt summaries and performance Markdown are preserved in `archive/exam-documentation-2026`, together with the complete original evidence package. Non-Markdown application inputs, tests, approved-source configuration, figures, CSV/JSON evidence and manifests are retained unchanged on `main`.

`comp2/verify_package.py` is an unchanged historical-package verifier, not an application startup requirement. It reads all original manifest files and both historical performance Markdown tables. **On the reduced `main`, `--evidence-only` must report missing historical Markdown and exit `1`; this is not a successful integrity verification and must not be represented as one.** The manifests and checks have not been changed to accommodate the cleanup. Run the full historical verification in the archive worktree instead:

```powershell
# From main's root, using the existing sibling archive worktree:
python -B -X utf8 ../innlandet-agentic-workflows-exam-documentation-archive/comp2/verify_package.py --evidence-only
```

If no archive worktree exists, first obtain the approved archive branch and create a separate worktree with `git worktree add ../innlandet-agentic-workflows-exam-documentation-archive archive/exam-documentation-2026`; do not merge it into main or overwrite an existing directory. This local branch is not assumed to be published. A main-only clone cannot perform a complete historical audit without the archive.

The selected-copy manifest additionally requires the ignored original `output/aisha-heading-encoding-fixed-browser-20261023/browser-check.txt`. An original-byte copy is preserved in both local worktrees, with SHA-256 `4aafbe6eedc58bbc8a58727b798964e72d67680ee141ab106f752621f6c1ce04`. It is not delivered by a normal clone/push. A separately transferred authentic original is needed for that source/copy check on another machine; the retained tracked copy is `comp2/evidence/aisha-browser.txt`. Do not claim a clean-clone full audit without satisfying this dependency. This limitation does not affect application startup or the synthetic tests.

The verifier retains 15 evidence/security checks covering manifests, hashes, selected copies, bilingual tables, provenance, saved outputs and security patterns. JSON schema `2.0` separates `evidence`, `worktree` and optional `report` results. Git inspection reports modifications, deletions, staging, untracked files and detected renames; ignored files are outside Git inspection. Repeated `--scope-path` options classify repository-relative task paths without approving them. `--strict-worktree` makes staging, conflicts, out-of-scope/unreviewed changes or unavailable Git inspection a separate gate failure.

Exit `0` means evidence passes and no requested gate fails; worktree warnings can remain. Exit `1` means integrity/security or verifier/output failure. Exit `2` means an explicit worktree/report gate fails with intact evidence, or invalid CLI usage. Evidence verification is the default; `--evidence-only` remains compatible. Report checks are `NOT RUN` unless `--check-report` is requested, optionally with `--report-source PATH`; these structural checks do not verify compiled page counts or academic correctness. `submission_ready` and `commit_and_push_permitted` always remain `false`.

The 36 verifier regression tests create their own temporary synthetic packages and remain part of the 362-test active offline suite; they do not require the removed historical Markdown. Run them separately with `python -B -X utf8 -m unittest discover -s eval -p 'test_package_verifier.py' -v`.

The separate `docs/reports/verify_evidence.py --archive-only` audit reads preserved historical non-Markdown artifacts and requires a new exclusive output path. Its recorded counts refer to earlier experiments, not new inference. Do not overwrite the existing untracked audit or historical evidence. Prefer running historical tools in the archive worktree. `comp2/build_package.py` and the results generators are historical generators; do not run them to reconstruct main or overwrite evidence, as they can recreate archived presentation files.

The legacy `resultat/audit_package.py --check` also belongs to the complete archive. Even there it has older fingerprint discrepancies for `harness/browser_smoke.cjs` and `hamar_agent/web_assets/app.js`, `index.html`, and `style.css`, all unchanged from the pre-cleanup HEAD. These unresolved discrepancies must not be reported as a successful full integrity audit. The archive's separate 190-file results manifest and evidence-only verifier are distinct checks.

## Results, provenance and academic evidence

| Location | Contents |
| --- | --- |
| Historical results archive | The complete package, including bilingual Markdown analysis, remains in `archive/exam-documentation-2026:resultat/`. Non-Markdown results, logs, figures and manifests are also retained on main; the local directory is not a complete standalone historical package. |
| [Verified-results report](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/reports/verified-results-2026-10-23.md) | Methods, historical outcomes, limitations and links to supporting evidence. |
| [comp2/evidence/](comp2/evidence/) | Selected original-byte logs, selection manifest, saved synthetic/real skeleton output and historical command/audit records. |
| [comp2/tables/](comp2/tables/) | Preserved English/Norwegian CSV results and the English LaTeX results table. Historical Markdown performance summaries are in the archive. |
| [comp2/figures/](comp2/figures/) | Mermaid/PDF workflow and an existing model response-time figure. |
| [Prompt excerpts](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/resultat/english/17_prompt_excerpts.md) | Authentic sanitized evaluation instructions; not a complete development transcript. |
| [Prompt log](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/prompt-log.md) | Sanitized historical prompt summaries, explicitly distinguished from verbatim excerpts. |
| [Archived decision notes](https://github.com/powerNeron/innlandet-agentic-workflows/tree/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/meetings) | Original implementation decisions, human constraints, corrections and verification history; also present in the local archive worktree. |
| [Meeting register](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/meetings/meeting-register-2026-10.md) | Student-supplied October 2026 dates and October 19 agenda; October 27 is planned, not completed. |
| [Historical meeting evidence status](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/resultat/english/09_agent_changes_meetings.md) | Earlier assessment retained unchanged; date registration does not establish attendance or formal confirmation of minutes. |

The selected 2026-10-23 evidence records 282 offline tests and a 23-case Ollama suite containing expected refusals. The 17 saved positive outputs belong to an earlier archived series, not a rerun of the later suite. These denominators must not be pooled. The retained browser log records desktop, tablet and mobile checks; it does not establish human-rated accessibility. Historical checks are not fresh runs on every later code version.

The recorded performance series completed 14 of 20 planned calls before a thermal stop. See the results package for measured latency, tokens and limits; incomplete samples must not be presented as production capacity. Historical failures and unresolved safety findings remain part of the evidence.

`comp2/run_walking_skeleton.py` is a historical recording script with exclusive output creation; it refuses existing evidence filenames. Use the synthetic CLI above for a check without file writes. `comp2/build_package.py` is a retained one-time generator and may regenerate removed presentation files. Do not run it or the `resultat/` generators over the existing package. Historical audit records describe their original state and are preserved unchanged.

## Known limitations and academic context

Students write their academic reports separately. Main provides the software, reproducibility instructions and retained non-Markdown evidence; the archive preserves historical documentation and the complete evidence package. The official Compulsory 2 assignment is retained locally; the [requirements matrix](docs/assignment-requirements-matrix.md) and [historical final-exam readiness evidence](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/resultat/english/13_final_exam_readiness.md) remain available for assessment.

The [meeting register](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/meetings/meeting-register-2026-10.md) records the students' supplied dates and limited agenda information. It does not certify formal minutes or resolve all meeting-evidence requirements. Report formatting and page limits, submission/demonstration dates, a dated milestone plan, complete final-exam requirements, historical HTML/privacy compliance and lawful source reproduction after approval expiry remain matters for student review. Historical assessments remain unchanged and may describe earlier states.

Historical limitations included the absence of shared run controls. The application now implements the [per-run reservations, deadline and worker controls](#final-exam-run-controls-and-synthetic-scientific-evaluation) described above. These do not establish a global cancellation mechanism or measured aggregate token/cost enforcement. Limited source coverage, extractive rather than semantic verification, no completed human usability study and local model availability/cold-start constraints remain limitations.

The repository, code and documentation were assisted by OpenAI Codex under student direction. Students retain responsibility for design, review, interpretation and submitted claims. Do not fabricate prompt history, meetings, survey responses, dates or verification outcomes. Cleaning documentation does not resolve academic requirements or grant permission to publish or merge.

## Repository organization and collaboration

| Path | Purpose |
| --- | --- |
| [SPEC.md](SPEC.md), [AGENTS.md](AGENTS.md) | Scope, acceptance criteria and coding-agent boundaries. |
| [hamar_agent/](hamar_agent/) | Application, source/provider adapters, verification integration, CLI and website assets. |
| [fixtures/](fixtures/) | Explicitly synthetic non-personal examples. |
| [eval/](eval/), [harness/](harness/) | Test cases and execution/evaluation tools. |
| [docs/](docs/) | Current technical, source-review, provider and assignment guides; historical decisions/prompts are in the archive. |
| [comp2/](comp2/) | Functional skeleton scripts, selected evidence, tables and figures. |
| [resultat/](resultat/) | Retained non-Markdown historical evidence; the complete historical package is in the archive. |
| [tasks/](tasks/) | Planned work. |

Use separate feature branches and pull requests for shared integration. Cross-review is currently optional under the independent-component agreement. [powerNeron](https://github.com/powerNeron) owns source approval, fetching, orchestration, CLI and JSON output; [JeppeGs](https://github.com/JeppeGs) owns summarization, LLM integration, evidence verification and evaluation. Coordinate shared interfaces and preserve both students' contribution history. Read `AGENTS.md` before coding; record new task goals under `tasks/` and retain authentic sanitized prompt/decision evidence in the separately maintained submission appendices or approved archive workflow. The historical prompt and meeting records are archived unchanged.

Earlier implementation and ownership context remains in the [offline workflow](docs/source-workflow.md), [full-system decisions](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/meetings/full-system-web-decisions.md), [Ollama integration record](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/meetings/ollama-integration.md) and [historical integration gate](https://github.com/powerNeron/innlandet-agentic-workflows/blob/dad5024fda555113ab65233b1d2abdd9c34f09cf/docs/final-integration-gate.md). Remote writes and merging require explicit authorization under the project workflow.

### Historical documentation archive

The local branch `archive/exam-documentation-2026` preserves the pre-cleanup documentation at commit `dad5024fda555113ab65233b1d2abdd9c34f09cf`. It is not assumed to be published. For example, inspect an archived document without switching branches with `git show archive/exam-documentation-2026:docs/search-portal.md`. Historical documents describe earlier implementations and test runs; use this README and the current source-review requirements for operation. The two explicitly withdrawn verification-note/final-verification files are deleted in both working trees; earlier Git history is not rewritten.

The manifest-covered `resultat/` Markdown, nine meeting/decision documents, authentic prompt records and retired technical guides remain in the archive. Main retains the ten current Markdown guides and the unchanged non-Markdown application/evidence files. Documentation cleanup does not imply final-exam readiness. GitHub visibility applies to the entire repository, including every pushed branch: an archive branch in a public repository is not private. Verify access and obtain explicit approval before synchronizing either branch; use an approved private remote or private offline transfer if confidentiality is required.

## User Interface Screenshots

The screenshots below show the Aisha Agent application running locally.

### Homepage and Search Interface

![Aisha Agent Homepage](comp2/appendices/UI/UI_.png)

### AI Response with Source Verification

![Aisha Agent Verified Answer](comp2/appendices/UI/UI_2.png)

The second screenshot shows a source-checked response generated
by the local Ollama llama3.2:3b model. The interface displays
the exact source quotation and a link to the official Hamar
municipality website.

Source quotation verification does not guarantee factual accuracy
or that the information is up to date.

## Final Exam run controls and synthetic scientific evaluation

The application now reserves a shared **generated/output-token allowance** before
each Ollama/OpenAI call, including the single correction. Defaults per run are
1,400 reserved output tokens, 64,000 UTF-8 prompt bytes and two generation calls.
The prompt bound includes system instructions, source context and correction
feedback. Reservations are not refunded after failed or ambiguous calls. They
are not measured token usage, total input/output tokens or a billed-cost cap.
Actual token usage and monetary cost remain unknown in mocked evaluations.

Trusted process variables `HAMAR_RUN_OUTPUT_TOKENS` (32–8192),
`HAMAR_RUN_INPUT_BYTES` (1024–1000000) and `HAMAR_RUN_SECONDS` (0.01–180; default
90) configure these limits. Invalid values fail closed. HTTP requests cannot
override them. Nested stages share the original allowance; independent requests
receive separate state.

The measurable stop condition is expiry of the run's monotonic deadline, budget
exhaustion or unavailable bounded-worker capacity. Provider waiting returns a
safe error; no further correction or result/context publication is permitted.
The web publication lock checks the same run state after serialization. There
are at most four generation/cleanup workers per process; an abandoned worker
keeps its slot until it actually finishes. Close intent is registered before
cleanup starts, preventing generation on the same closing client. Active-owner
close is deferred to its owning worker; nested SDK close reuses that worker.
Otherwise cleanup waits at most 0.1 seconds and may be skipped when all slots
are occupied. Closed clients require replacement. A blocked dependency is
released only after the caller returns in the synthetic deadline experiment.

This is **caller abandonment, not remote inference cancellation**. Existing
provider output limits/timeouts still matter. Synchronous source loading,
verification and serialization have checkpoints but are not forcibly preempted;
this is not a universal hard runtime bound. The 50 ms deadline and 750 ms ceiling
used in tests are an experimental threshold and scheduling tolerance. Web reset
also does not cancel inference. Host Codex/MXC filesystem isolation remains
unverified; application source admission and absence of model shell/file tools
do not establish an operating-system sandbox.

No new dependency is needed for the normal application or numerical campaign.
From the project root, use **new output paths** for every run:

```powershell
New-Item -ItemType Directory -Path output -Force | Out-Null
python -B -X utf8 -m hamar_agent --fixture fixtures/water-synthetic.json
python -B -X utf8 -m harness.offline_tests --output output/exam-offline-NEW.log
python -B -X utf8 -m eval.evaluate_verification --final-exam --output output/exam-campaign-NEW --regression-log output/exam-offline-NEW.log
```

The optional `--plots` flag uses an **already installed** Matplotlib with Agg.
Set `MPLCONFIGDIR` to a project-local cache before using it; no package is
installed by the campaign. Its output directory must be new and inside this
project. The original no-argument verifier scorecard remains available.

The fixed campaign runs both existing adapters with scripted responses and
compares a one-call refusal policy with bounded two-call correction. It covers
typical/boundary/rejected queries, full-paragraph/citation checks, output budget
and publication stops. The two selected official stress classes are **input
perturbation** (injection actually present in synthetic source context) and
**dependency failure** (outage, throttling, malformed/silently wrong output and a
blocked call). Raw responses, stage traces, reservations, actual scripted call
counts and fresh recovery requests are retained in `raw.jsonl`.

`metrics.json` defines each formula and denominator. T1–T8 CSV tables distinguish
case checks, task completion, source grounding, query confusion, controls,
stress, recovery and limitations. Undefined rates remain null. P95 uses nearest
rank, `sorted_latency[ceil(0.95*n)-1]`; latencies describe this synthetic harness,
not live model speed. Recovery requests are counted separately from primary
cases. No real-provider comparison, semantic truth, human rating or general
prompt-injection resistance is inferred from scripted outputs. Students must
complete the separate qualitative review sheet themselves.

The chapter-only English plan is in `final_exam/report_outline.csv`; it allocates
7.5 planned main-text pages and lists evidence and missing human contributions.
It is not a white-paper draft. The supplied NeurIPS 2025 preprint template,
genuine corrected/challenged prompt excerpts, a complete raw evaluation run,
eight authentic meeting reports and actual demonstration feedback remain
student-controlled submission requirements. Do not tag, publish or submit
without explicit authorization.

## Historical local validation (11 November 2026)

Bounded genuine-provider checks and the application capability/publication gates are
documented in [provider configuration](docs/provider-configuration.md#bounded-genuine-provider-validation).
The existing smoke harness now exercises the strict Aisha workflow with genuine
local Ollama inference and explicitly fictional context. It preserves the generic
synthetic CLI and does not read the ignored municipal catalog or fetch a source.
OpenAI has a presence-only preflight and a separately gated single-call procedure;
no live OpenAI request or installation is authorized by the test instructions alone.

Evidence from 2026-11-11 is in
`output/aisha-final-validation-9f90a3bcd57f4388b1a7bc47074c93e5/`:

- `final-offline-suite.log`: 425 offline tests, zero failures/errors; sockets and DNS blocked.
- `campaign-reviewed/`: all 56 scripted scenario checks, 20 fresh recovery requests,
  T1–T8 tables, metric formulas/denominators, raw outputs and SVG/PNG figures.
- `live-ollama-reviewed/`: three successful actual `llama3.2:3b` requests with exact
  fixture citations and three correct no-model negative outcomes. Numeric usage is
  reported by Ollama; this small sample does not measure municipal truth or quality.
- `clean-reproduction-reviewed.json`: normal CLI, original verifier scorecard and final
  campaign all exit 0 in a plain project-local delivery copy containing code and
  synthetic context, without Git metadata, credentials, municipal catalog or prior
  outputs. This is not a fresh Git clone, clean OS install or host-isolation test.
- `loopback-integration-reviewed.json`: nine actual HTTP integration checks against
  an ephemeral loopback server, using the existing synthetic mock workflow. UI assets,
  owner export, refusal of another token and reset behavior pass; the server stops.
- `review-counterexamples.json`: two independently identified smoke-harness defects
  reproduced against the exact pre-fix hash, then covered by passing regressions.

The evidence is local/ignored and has not been published. Preserve it explicitly
with the selected submission evidence; a repository URL alone will not deliver
ignored logs. Re-run the commands above to produce a new independent run. Historical
395-test and 416-test snapshots and their review evidence remain preserved.

At this development stage, the requirements matrix identified outstanding obligations:
source/privacy/reuse clearance, qualitative assessment, authentic demonstration
feedback, eight genuine meeting reports, prompt corrections/challenges, the supplied
English NeurIPS preprint template and student-written 7–8-page main text. The existing
chapter outline was not a completed academic paper. The later Git release and
published exam tag are documented above; formal submission is separate.

## Historical development: AI chat and source research (11-13 November 2026)

This section summarizes earlier implementation and verification
work. It is historical evidence, not a description of current
publication readiness or a replacement for the final evaluation.

The complete development record is preserved in the
[original README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

### Chat architecture and AI providers

Development introduced separate general and municipal chat
workflows, contextual question routing and model selection.

Local Ollama was the default inference provider. Optional
OpenAI integration used `gpt-4.1-mini` and required explicit
backend authorization for external processing and cost.

The OpenAI SDK was installed in the project environment during
development. SDK availability alone did not authorize paid
inference or native web search.

Conversation histories remained separated by provider.
Provider changes, reset operations and follow-up questions
were subject to bounded session and context controls.

Interface development included Norwegian guidance, accessible
navigation, explicit model selection and source references.
Navigation alone did not initiate generation or source retrieval.

### Source processing and verification

The research architecture distinguished municipality identity,
source discovery, HTTPS retrieval, evidence admission,
answer generation and publication.

Source access incorporated URL and DNS validation, TLS,
robots-policy checks, bounded retrieval, privacy screening,
source provenance and authorization controls.

Retrieved links and search snippets were not treated as
verified factual evidence.

Source-backed generation required admissible evidence and
publication checks. Unsupported conditions, conflicting
information and unavailable evidence could result in
clarification, guidance or controlled refusal.

Exact source correspondence established traceability, not
semantic truth or complete municipal information coverage.

### Research policies and regional preparation

Development introduced a municipality registry and policies
for controlled source retrieval.

The regional preparation covered 46 Innlandet municipality
identities. These experiments did not demonstrate complete
live service coverage across 46 municipalities.

The final pilot scope was subsequently limited to Hamar,
Elverum and Gjøvik, as documented in the current
application overview.

The research workflow was designed to preserve municipality,
service and source context across relevant follow-up turns.
New source-bearing requests required their own admissible
evidence rather than relying on previously generated answers.

### Historical testing and technical findings

Development used Python regression suites, deterministic
Node VM/DOM checks, scripted provider adapters and selected
genuine local Ollama experiments with fictional source data.

The November 12 research/UI development recorded 571 passing
offline tests and 24 deterministic frontend groups.

A separate earlier architecture experiment comprised
224 primary scripted executions and 152 restoration checks.
Its findings are not included in the final academic
campaign because its evidence is insufficiently documented
in the final result package.

Subsequent regional and source-processing development
recorded intermediate test cohorts, including 590, 626,
635 and 641 passing Python methods.

These are historical development snapshots. Later
independent findings and corrective changes superseded
earlier acceptance decisions.

The historical record also documents restricted network
execution, including WinError 10013, which prevented
some actual source-retrieval probes in that environment.

Synthetic source tests, mocked model responses and
successful HTTP transport must not be interpreted as
equivalent to verified end-to-end factual accuracy.

### Evidence and current documentation

Detailed diagnostics, intermediate corrections, provider
configuration, source-control decisions and regression
evidence remain available through the original Git history.

The current application instructions are in
[Run Aisha](#run-aisha).

Final evaluation metrics, raw execution records and
reproduction instructions are documented in
[Complete report evidence](#complete-report-evidence)
and [Reproduce the evaluation](#reproduce-the-evaluation).

The final evaluated application revision is `0562661`.
Historical experiment results must not be pooled with
the final 56-execution deterministic campaign.

## Historical verification and routing improvements (13-18 November 2026)

This phase addressed source-integrity controls, municipal
question classification, school-directory extraction and
context preservation across multi-turn conversations.

### Source integrity and corrective verification

Independent verification identified cases involving
unsupported municipal fees, inherited eligibility
conditions, unresolved footnotes and privacy-sensitive
source content.

Corrections strengthened source admission and ensured
that incomplete conditions could not silently become
verified facts. Unsupported or ambiguous evidence
resulted in clarification or controlled refusal.

### School-directory processing

School-overview questions were routed through municipal
source retrieval instead of unsourced general generation.

A restricted directory extraction profile supported
institution names from appropriate official source
structures. The application explicitly distinguished
retrieved entries from a verified complete school list.

Historical regression evidence included 673 passing
Python methods and 25 deterministic frontend groups.
These tests did not certify live school coverage.

### General and contextual question routing

The routing improvements distinguished stable conceptual
questions from municipal facts and time-dependent
information requiring current evidence.

Follow-up questions retained relevant municipality,
service and temporal constraints. Ambiguous requests
could trigger clarification rather than unsupported
answer generation.

The development record included intermediate regression
cohorts of 689 and 728 passing Python methods.
These results refer to different historical revisions,
not independent measurements of factual accuracy.

### Verification boundaries and provenance

Independent review identified counterexamples that
motivated further corrections. Historical failures,
intermediate test results and verification evidence
remain part of the development record.

Some actual source-retrieval probes were blocked by
WinError10013 in the restricted execution environment.
Synthetic test success was not treated as proof of
live municipal coverage.

The full historical analysis, technical implementation
details and original verification records are preserved
in the [README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

The authoritative final evaluation is documented
separately under revision `0562661`.

## Historical pilot development (20 November 2026)

The active municipal pilot was restricted to Hamar,
Elverum and Gjøvik. The existing registry retained
all 46 Innlandet municipality identities for possible
future expansion, without treating the other 43
municipalities as active service coverage.

### User interface and conversation management

The pilot introduced a five-step Norwegian introduction,
simplified navigation and explicit model selection.

Local Ollama and optional OpenAI `gpt-4.1-mini` used
separate conversation histories. Model switching and
conversation resets were controlled to avoid unintended
transfer of conversation content between providers.

The interface included accessible navigation controls,
keyboard interaction, visible focus, readable typography
and guidance concerning privacy and external processing.

These implementation features were not independently
certified against WCAG 2.2 or evaluated in a completed
human usability study.

### Municipal source processing

The pilot used municipality-aware routing and bounded
official-source discovery. New source-bearing requests
required current admissible evidence.

Source discovery, privacy screening, evidence admission
and publication remained separate operations.

Unknown or unapproved source material did not
automatically become factual evidence.

### Historical validation

The development snapshot recorded 710 passing Python
regression methods on both documented Python versions
and 32 deterministic Node VM/DOM test groups.

Scripted research contracts examined municipality
selection, context preservation and controlled refusals.

These historical results did not establish complete
live municipal coverage, real-model factual accuracy
or native browser accessibility.

### Provenance

The complete original development record, including
implementation details, intermediate findings,
test evidence and limitations, is preserved in the
[README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

Current startup instructions and the authoritative
final evaluation are documented at the beginning
of this README.

## Historical automatic source verification (20 November 2026)

This development phase extended the municipal
information workflow with controlled admission
of reviewed HTML and non-personal text sources.

### Source admission and verification

The source pipeline required exact reviewed
source identities, content hashes, provenance,
privacy approval and valid source permissions.

HTML processing preserved relevant headings,
service conditions and associated source context
within approved content regions.

Interactive controls, hidden content, ambiguous
conditions and untrusted instructions could not
automatically become admissible factual evidence.

Retrieved URLs, search snippets and navigation
links were not treated as verified source facts.
Unknown HTML remained subject to bounded discovery
and separate admission requirements.

### Temporal and contextual integrity

Municipal fees, deadlines and eligibility
conditions required evidence matching the
requested municipality, service and time period.

Later corrections strengthened handling of
explicit and relative dates, price periods,
conflicting amounts and inherited conditions.

Retrieval and publication dates were kept
separate from the effective period of a
municipal fee or service condition.

Missing or conflicting evidence could result
in clarification or controlled refusal.

### Security and provider boundaries

Source acquisition used bounded HTTPS retrieval,
destination validation, robots-policy checks,
privacy screening and request-level controls.

Local Ollama and optional OpenAI inference
remained subject to separate provider permissions.
External source transfer required additional
authorization.

Source admission did not establish universal
factual accuracy, anonymity or legal permission
to reproduce source content.

### Historical validation

The development phase recorded 722 passing
Python regression methods and 32 deterministic
frontend test groups.

The scripted automatic-source matrix included
93 cases: 78 successful approved synthetic
HTML answers and 15 controlled refusals.

Further independent findings motivated
corrections to temporal validation, source
conditions and shared monetary constraints.
A later historical cohort reached 728
passing Python regression methods.

These were successive development snapshots,
not independent live accuracy evaluations.

At this historical stage, the general reviewed
source catalog contained no approved real
excerpts. Broad municipal source coverage
and native browser accessibility were not
established by the scripted tests.

### Historical evidence

The original detailed record, including
negative tests, intermediate corrections,
source restrictions and verification
findings, is preserved in the
[README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).

The authoritative final evaluation is
documented separately under revision `0562661`.

## 2026-11-21 - Authorized finite connectivity and publication candidate

The owner approved exactly six HTTPS GET inputs: /robots.txt and / on each of
www.hamar.kommune.no, www.elverum.kommune.no and www.gjovik.kommune.no. This is
a finite connectivity grant, with no link following, raw HTML retention,
service-excerpt approval, model call or cloud transfer. A new date-bound plan
was created; all older plans, frozen versions and test evidence were preserved.

Actual pinned-transport trial at2026-11-21T02:26:35Z: all three robots attempts
failed with PermissionError/WinError10013 and research_unavailable. Consequently
all three root-page GETs were NOT ATTEMPTED. No HTTP response, MIME, robots
permission or content hash could be verified. This is an environment-blocked
trial, not successful municipal acquisition. No bypass, proxy, security change,
extra URL, model/payment or raw HTML retention was attempted. Local ignored
evidence: output/aisha-publication-20261121-3ba1ab9a/https-live/
https-connectivity-result.json. Renewed exact plan SHA256:
66da65f48908c22dd89e8cf7cf50b5ec31d509ac6deeda9915272e0a2edcbd9b.

The last exact frozen-v3 implementation had independent SCOPED PASS:
manifest1b595fa7b035fd929d7f39f0cc1fbaaf085e671d58352e1f1754bd6bfbd2840f;
receipt90e9637db1fe5a3d701db9b706f8134b4ff53eac5e674b726500c20a31237423.
Its728-method tests on each Python,32 Node VM groups and316 independent
expectations do not prove actual source/model/browser performance. This
publication follow-on changes documentation only; runtime/test/UI/policy bytes
remain the same. Fresh serial regression and a matching publication manifest/
independent receipt are required before commit. Raw generated output remains
local and ignored; it must not enter the publication candidate.

V-C01 remains MEDIUM/OPEN for actual generic source/approval readiness.
The generic real excerpt catalog has0approved entries; only Hamar, Elverum and
Gjovik are active while all46 identities remain retained. PDF/Office content,
personal contact records, native browser/screenreader checks, actual model
quality and broad live municipal coverage remain unsupported or NOT VERIFIED.
Conservative language/context limits and the prior LOW timing observation
remain documented; no full-production or academic-grade claim is made.

Historical publication instruction (21 November 2026):
Development-stage publication to `origin/exam/final` required
independent verification, preservation of contributor history
and review for sensitive data. This instruction is superseded
by the final release on `main` at commit `a296683`.
The published `exam` tag references the same commit.
The original instruction remains preserved in Git history.


## Five-step introduction (2026-11-23)

The existing homepage now presents the owner's final five-step Norwegian copy,
one visible step at a time. Native pink buttons advance to model choice; Back,
Start again and Skip navigate without source/model/API requests. Start again
restarts only the introduction. Chat Back returns to model choice; resuming the
same model preserves its draft/history. An available model switch retains the
existing confirmed conversation-reset gate. Unavailable OpenAI never falls back
to a different model. Existing privacy, source, consent and cost checks remain.

Only existing HTML/CSS/JS and verification files were changed; no new framework,
backend, data policy or runtime dependency. Large dark-on-pink controls, heading
focus, a current-step skip link, native keyboard controls and narrow layouts are
covered by static/Node contracts. Full WCAG2.2AA, native reflow, assistive
technology and elderly usability are not certified by those contracts.

One actual local llama3.2:3b call through ChatBackend answered the fixed safe
arithmetic question with "4." in6.23s (64reserved output tokens, not billed or
measured total usage). It proves no municipal fact or sourced response. OpenAI
check-only finds configured gpt-4.1-mini; no paid request was authorized or made.
Both Chrome and Edge isolated --demo attempts exited2147483651 before DevTools.
Startup logs include encryption/permission/GPU messages; no single root cause or
security workaround is asserted. Native screenshots/keyboard/screenreader tests
remain NOT VERIFIED. Reproduction: node harness/browser_smoke.cjs --unit;
python -B -X utf8 -m harness.browser_smoke --demo --output output/NEW-native-ui.

Source plan083e9039e1464297d251aaad183ea5e2e6c6ac2f03e34b2b292a2e7911fc9c04
for23November still requires explicit renewed confirmation. No external source
request was made in this phase. Local approval-queue.json prepares nine questions
across the three active municipalities: four documented URL candidates await
review and five exact URLs await owner input. No guessed URL or automatic HTML
approval is used. V-C01 remains OPEN, and complete live coverage remains NOT
VERIFIED. Evidence and the new final manifest are below
output/aisha-introduction-20261123-2968ad67/ (local ignored test data). Prior
source/model/browser restrictions and all earlier evidence remain preserved.


## Mandatory Verifier repairs (2026-11-23)

The independent report output/verifier-final-20261123-ac7e976c/final-review.json
sets PUBLICATION FAIL for intro frozen-v1 (646b26...); its eight source-integrity
and two context failures supersede earlier scoped PASS conclusions. Original
receipts, failed snapshots and red replays are retained unchanged. No commit or
push is authorized for that failed candidate.

The repaired candidate isolates details/fieldset as semantic groups. Native
summary/legend labels qualify their complete group, including beneath later
headings. A discarded/overlong nonheading condition creates a persistent barrier
until the current group closes. A clean sibling can still provide evidence.
Image alt/ARIA/title/note cues mark the unit unsupported; the system refuses the
price before either adapter instead of guessing missing footnote conditions.
Attribute text and images are not fetched, retained or sent as instructions.
An explicitly empty decorative alt is a positive control; this is not visual
truth or complete HTML interpretation certification.

Complete indefinite definition requests with ordinary NO/EN manner modifiers
can leave old municipal context. Source, temporal and referential guards still
run before generation. The five-step introduction remains, with municipal-help
purpose added to step1 and explicit older/low-digital-experience inclusion in
step2. Other owner-approved copy and all model/history/consent controls remain.

Four new regression methods cover these finite failures and legitimate controls.
External Verifier scripts are copied byte-identically and run against a NEW
binding/current repaired code; the original replay helper remains bound to the
old failed snapshot and is only a RED/historical check. Final serial Python,
Node, source-contract and exact independent-review evidence is retained under
output/aisha-verifier-fixes-20261123-236c1d83/. V-C01 stays MEDIUM/OPEN; no real
source excerpts were approved. The historical PUB-T01 timing issue is not claimed
fixed. Native browser/screenreader, real source coverage, actual OpenAI and
production/academic readiness remain NOT VERIFIED. No external HTTPS, paid call,
new local generation, installation, deletion or Git mutation is part of this fix.


## Enkel AI-chat og kommunale behov (23. november 2026)

Femtrinnsintroduksjonen er bevart. Begge modellinnganger åpner en enkel chat med velkomst, ni valgfrie spørsmålsforslag, skrivefelt og Send. Forslag og kommunevalg fyller bare ut et redigerbart spørsmål. Enter sender; Shift+Enter gir linjeskift. Tastetrykk, forslag og navigasjon starter ikke kilde- eller modellkall. Informasjon om personvern, kildebegrensninger og kostnader ligger i en tilgjengelig informasjonsvisning. OpenAI har fortsatt synlig kostnads-/overføringsvarsel og serverhåndhevede tillatelser.

Direkte modellbytte bevarer separate historier og utkast for Ollama og ChatGPT mini. Historikk overføres ikke mellom modellene. Ny samtale nullstiller bare valgt modell. Bankene er servervaliderte, begrenset til fire per sideøkt og deler rategrenser og ett pågående kall. Serveren bruker et separat, begrenset minne med validerte brukerutsagn for tjeneste-/kommuneruting; dette minnet sendes ikke som ekstra samtalehistorikk til modellen. Også et mislykket kildeforsøk kan bevare brukerens tema, men kildefakta blir aldri etablert av forsøket.

«Jeg vil på dagsenter» avklarer kommune; «Hamar» viderefører behovet. Pris-, søknads- og transportoppfølginger beholder tjenesten; tydelige nye spørsmål kan bytte tema. Automatisk kildeinnhenting skjer først ved Send, med eksisterende `--enable-live-research` og gjeldende kilde-/personverntillatelser. Ingen avkrysningsboks er nødvendig. Offentlig kildeinnhold må fortsatt være individuelt godkjent: ukjent HTML og oppdagede URL-er er kandidater, ikke verifiserte fakta. Bare Hamar, Elverum og Gjøvik er aktive; registeret med 46 kommuner er bevart.

En tjeneste-/søknadslenke krever egen eksakt `navigation_links`-godkjenning med formål, datoer og dokumentasjonshash på samme offisielle vert som kilden. Lenken merkes som URL-veiledning, ikke som faktakontroll av målsiden. En lenke gir aldri hentetillatelse eller bevis på at en søknad er sendt. Ingen reelle nye tjeneste- eller søknadslenker er godkjent i denne leveransen.

V-C01 forblir åpent: det generelle kildekataloget har fortsatt ingen godkjente reelle utdrag. Godkjenningskøen og den avgrensede seks-GET-planen ligger i `output/aisha-simple-chat-20261123-fbe365d7/`. Dagsentersider for de tre kommunene mangler individuelt bekreftede URL-er; disse er ikke gjettet. Syntetiske tester dokumenterer kontrollflyten, ikke faktisk kommunal dekning, generell anonymisering eller produksjonsklarhet. Ekte kildehenting, faktisk ChatGPT mini, nettleser-/mobil-/skjermlesertilgjengelighet og eksamensgodkjenning må vurderes separat.

Produksjonsinngangen `--enable-live-research` bruker nå eksplisitt `reviewed_only=True`: manglende kildegodkjenning utløser ikke automatisk opptak av typede HTML-fakta. Den eldre typede profilen er bevart for eksplisitte, syntetiske kontraktsprøver. Kildeprøven for en individuelt godkjent side skal kjøres med `--live-sources --reviewed-only`; foresiden/robots-testen gir ingen tjenesteutdragsgodkjenning.

Et mislykket «Ny samtale» huskes separat per modell. Modellbytte kan ikke oppheve sperren; ved retur må Oppdater bekrefte nullstillingen før Send frigjøres. Den andre modellens samtale bevares.


## Integrert Ollama-kildegrensesnitt (23. november 2026)

JeppeGs sitt bidrag fra `511b0287b62368181f52bc70de95398eb99b6195` er kombinert med den gjennomgåtte lokale Aisha-kandidaten. Kildeadapteren for Ollama sender en egen betrodd systemmelding og en egen brukermelding med strukturert JSON for tittel og kildeavsnitt. Kildetekst er fortsatt ubetrodde data. Eksisterende grenser for UTF-8-inndata, forespørsler, svar, tid og generering beholdes. Endringen gjelder også de gjennomgåtte tjenesteutdragene; den gir ingen ny kilde- eller OpenAI-overføringsgodkjenning. Begge chattene, modellbankene, pilotavgrensningen og tidligere sikkerhetsrettinger er bevart. Integrasjonsbevis og ny eksakt regresjon finnes i `output/aisha-integrated-20261123-f451a619/`.

<!-- AISHA_FINAL_RELEASE_20261125 -->

## Historical final-release summary (25 November 2026)

The November 25 release documented a five-step introduction,
Norwegian chat interface, local Ollama and optional OpenAI
integration, separate conversation histories and source-based
municipal guidance.

The implementation supported official source references,
application links, public contact actions and map navigation
where evidence was admissible. Privacy screening, execution
budgets and publication checks remained enforced.

The recorded regressions passed **899/899 Python tests**,
**39/39 deterministic Node VM/DOM checks** and
**6/6 OpenAI integration regression cases**.

Selected live tests demonstrated useful municipal guidance,
but service coverage remained incomplete. Building-related
questions exposed relevance and regulatory interpretation
limitations. Waste-disposal queries in Gjøvik were not
successfully answered by either provider in the recorded retest.

Exact excerpt verification establishes source correspondence,
not factual truth. Native OpenAI citations were not independently
fact-checked. Automated tests do not establish complete browser
accessibility or general model accuracy.

External OpenAI processing requires explicit authorization
and may incur charges. Personal data must not be submitted.
Aisha remains a student prototype, not an official service.

The complete historical record is preserved in the
[README at commit a296683](https://github.com/powerNeron/innlandet-agentic-workflows/blob/a296683/README.md).
