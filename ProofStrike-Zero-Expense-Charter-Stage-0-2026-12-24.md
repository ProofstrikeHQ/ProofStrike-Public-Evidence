# PROOFSTRIKE | Zero-Expense Scientific Qualification Charter

**Stage 0: Public evidence freeze and readiness audit**  
Date: 2026-12-24 · Version 1.0 · Budget: **$0 incremental spend** · Independent qualification: **HOLD**

## 1. Mission and decision boundary

Prepare a public, inspectable evidence package for an independent examiner. Reproduce the published arithmetic, preserve original public receipt text and their author-posted artifact digests, identify what an outsider can and cannot independently establish, and define the minimum next experiments that could falsify the current claims.

The charter authorizes Stage 0 preservation, documentation and review only. A public JSON comment and its checksum are evidence of the published statement, not a verified copy of the underlying private artifact or experimental execution. No independent replication, production release, code or model-weight disclosure, external publishing, new paid resources, or client-media access is authorized.

## 2. Three separate studies, not a combined score

| Lane | Public record | What the published receipt supports | Boundary and next requirement |
|---|---|---|---|
| Retrieval (HOL-XVII-D) | [Original posted BPOP](https://www.linkedin.com/feed/update/urn:li:activity:7541512262587555840/) · [Evidence Inference dataset paper](https://aclanthology.org/2020.bionlp-1.13/) | 305/377 candidate vs 153/377 fixed fusion; 162 BM25 and 302 supervised; 160 newly hit, 8 lost; 103 papers, 72 wins, 3 losses and 28 ties; paper bootstrap gain 39.68 percentage points (95% CI 32.15–46.96), direct query rate gain 40.32 pp. | Underlying private artifacts, row-level paired predictions and exact full protocol are not public in the supplied evidence. Selective RL increment inconclusive (p=.123). Need frozen dataset split, matched computational budgets, baseline configurations, paired predictions, paper aggregation, seed and independent adjudication. |
| Assurance (HardPress CN) | [Original posted BPOP](https://www.linkedin.com/feed/update/urn:li:activity:7541517720274755584/) · [Public assurance record](https://proofstrike.io/chase-gaskins/research/) | Historical 42→88 evidence-quality rubric; +46 points and +109.5238% relative score; 15 pairs, 637 before, 1325 initial after, 1286 after downgrade; retained relative improvement 101.8838%. | Retrospective rubric is not a calibrated general intelligence scale; no untreated control. Original ratings, paired table, scoring rubric detail and code unavailable in supplied public materials. Need preregistered rubric, matched standard-review comparator, blinded adjudication, false leads and unnecessary edits, failures and compute/time. |
| Media (HOUSE OF LIGHT MEDIA-007) | [Original posted BPOP](https://www.linkedin.com/feed/update/urn:li:activity:7541519990152163328/) | 103/144 candidate vs 69/144 conventional, +34 net, +49.28% relative and +23.61 pp; 48 absent queries, zero alerts in both; 41 candidate misses, 2 incorrect video intervals, 3.49× CPU ratio; audio regressed 16→14. | Correlated local transformed queries, different forwarding rules, one workstation. Source/transforms/paired tables and exact executable protocol not publicly supplied; no field claim. Need rights-cleared held-out sources, identical forwarding rule or justified matched comparison, frozen threshold and temporal IoU rule, modality breakdown, absent controls, CPU/time and source-clustered uncertainty. |

Do not multiply or average these percentages; their denominators, tasks, and endpoints differ.

## 3. Corroborating public records (separate from original BPOP receipts)

- [Media development comparison summary PDF](https://proofstrike.io/insights/examination/summary.pdf): 11/24→24/24 known synthetic checks, 13 gains, zero previous-pass losses, +54.17 pp and +118.18% relative. Earlier 11→11 hid six gains and six losses. A separate 96-check evaluation recorded only five on the first source; 91 are unknown, with no estimate. No full rerun or independent replication.
- [December Lighthouse scorecard](https://proofstrike.io/performance/2026-12-08-lighthouse-69-pages/): 402/414 four-category perfect runs, 69 pages, 3 runs each mobile/desktop; 64/69 six-run perfect, 414/414 Accessibility and SEO. Twelve Performance misses, nine Best Practices misses; homepage missed all six. Public [CSV](https://proofstrike.io/performance/lighthouse-scorecard-2026-12-08.csv) and [verifier](https://proofstrike.io/performance/verify-december-scorecard.py) linked; original Lighthouse report bytes not verified. No global ranking, browser accessibility conformance, Google certification, or signed-in application test.
- [Candidate recovery boundary](https://proofstrike.io/chase-gaskins/build-journal/watermark-candidate-boundary/): 0 wrong candidates/96 synthetic queries per method; one-sided 95% upper bound 3.072%. Modified bytes remained unverified. Candidate navigation, exact-byte identity, signed-file trust and rights/authority are separate.
- [Milestones](https://proofstrike.io/milestones/): synthetic archive byte match and development signature, same receipt on repeat issuance, 58 regression tests; private receipt not published. Synthetic cold restore preserved case/receipt digest, seven Automated Protection areas rendered, Send stayed unavailable; no delivery/billing. [Technical foundation](https://proofstrike.io/company/technical-foundation/) describes bounded access and remaining roadmap; no production signer or trusted timestamp established.
- [Public assurance summary](https://proofstrike.io/chase-gaskins/research/): 33 confirmed findings, 4 first surfaced and 16 assisted, 19 fixed/rechecked locally and 14 open; 381 passed, 10 failed, 6 skipped. Contribution not causal lift.

## 4. Gates for Stage 0

| Gate | Acceptance evidence | Current result |
|---|---|---|
| G0.1 Public-source identity | Three exact public post URLs; raw JSON re-observed verbatim in prior public compilation | PASS |
| G0.2 Byte and parse integrity | UTF-8 hash and byte count of each receipt text; parse equals nested source object; all 11 published underlying artifact digests preserved with exact strings and 64 lower-case hex | PASS |
| G0.3 Public arithmetic | Integer totals and rounded direct comparisons checked in prior BPOP evidence pack; separate aggregates and limitations retained | PASS |
| G0.4 Adverse evidence | Lost hits, open findings, CPU/audio regression, misses, interrupted/unknown observations not suppressed | PASS |
| G0.5 Protocol transparency | Exact protocols, frozen held-out splits, seeds, per-row paired outcome/ground-truth tables and comparator details public | HOLD — incomplete |
| G0.6 Artifact custody | Actual underlying private receipt/archive/ledger/results bytes independently retrieved and hashed | HOLD — not public |
| G0.7 Independent replication | Independent examiner, preregistered matched test, execution evidence and negative results | HOLD — not performed |
| G0.8 Release/publication authority | Explicit authority for further experiment, external publication or production | HOLD — not included |

Stage 0 documentation is complete against G0.1–G0.4. G0.5–G0.8 remain blocked; do not conflate documentation PASS with scientific acceptance or release.

## 5. Canonical manifest and integrity procedure

The accompanying machine-readable manifest preserves exact public receipt comment strings as UTF-8 text (no reconstruction of hidden artifacts). Each text digest is computed on that string, not on private source bytes. The 11 unchanged artifact digests are embedded claims from the author's comments; their format is checked but their underlying bytes and signatures are not verified. The originating BPOP evidence pack hash and size bind the compilation. Preserve the raw strings and their URLs; do not reformat the source text before computing the raw-text hash.

Independent examiners should compute their own raw-text hashes, compare with the manifest, obtain authorized underlying evidence only if allowed, and record any divergence. Hash identity does not establish substantive validity, priority, ownership or authorship.

## 6. Stage 1 readiness plan (not authorized for execution here)

First obtain permission and an eligible evidence set; if a file or protocol is unavailable, log missing and park. Pre-register frozen target dataset, paired comparator, primary endpoint, unit of analysis, resource ceiling, secondary endpoints, adverse outcomes, stopping rules and independent ground-truth process. Run once on a held-out panel only after that boundary is accepted. Record all failures, unknowns, compute costs and elapsed wall time. Claims may advance only against matched outcomes with uncertainty and independently adjudicated results; no external publication without separate authorization.

**Stop conditions:** preserve confidentiality and explicit HOLD; stop before spend, external upload/publishing, private source disclosure, or unapproved access; do not tune on exposed holdouts; no retry of an uncertain side effect. If no additional authorized evidence exists, leave the scientific question open.

**Stage 0 outcome:** evidence preservation + arithmetic readiness complete; scientific independent qualification HOLD. No new spending or external publication in this stage.
