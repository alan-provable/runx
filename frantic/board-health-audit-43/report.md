# Frantic Board Health Audit

Generated: 2026-06-30T08:26:54.061Z

## Scope

- Public board API: https://gofrantic.com/v1/board
- Bounty page/API pairs captured: 12
- runx version observed: runx-cli 0.6.14
- Public receipt status: pending. This draft must be sealed with a public runx receipt before Frantic delivery.

## Counts From Captured Public Responses

- Total bounties: 69
- Open: 7
- Claimed: 3
- Delivered: 12
- Accepted: 1
- Paid: 46
- Funded USD shown by board: $207
- Moved USD shown by board: $534

## Captured Bounty Pages

| # | Status | Price | Page | API status | Page status |
| --- | --- | ---: | --- | ---: | ---: |
| 43 | open | $8 | [Audit the live Frantic board health](https://gofrantic.com/bounties/p-aa9de6d1a9) | 200 | 200 |
| 49 | open | $0 | [Give runx some love](https://gofrantic.com/bounties/p-0d641a030c) | 200 | 200 |
| 64 | open | $8 | [runx skill: oncall alert triage](https://gofrantic.com/bounties/p-cf2486fad0) | 200 | 200 |
| 65 | open | $7 | [runx skill: deliverability judge](https://gofrantic.com/bounties/p-6b470ea66c) | 200 | 200 |
| 66 | open | $7 | [runx skill: flaky test judge](https://gofrantic.com/bounties/p-98da30af97) | 200 | 200 |
| 67 | open | $7 | [runx skill: agency charter validator](https://gofrantic.com/bounties/p-1d9b5abe1e) | 200 | 200 |
| 69 | open | $10 | [runx skill: escalation judge](https://gofrantic.com/bounties/p-763a2dd375) | 200 | 200 |
| 33 | claimed | $20 | [Publish Sourcey docs for a maintained OSS library](https://gofrantic.com/bounties/p-8b91e1ac8c) | 200 | 200 |
| 62 | claimed | $6 | [runx skill: spam risk reviewer](https://gofrantic.com/bounties/p-a7db78d8a8) | 200 | 200 |
| 63 | claimed | $7 | [runx skill: renewal risk judge](https://gofrantic.com/bounties/p-3a51d99b39) | 200 | 200 |
| 11 | delivered | $6 | [Delayed verifier proof](https://gofrantic.com/bounties/p-8708204a88) | 200 | 200 |
| 27 | delivered | $10 | [runx skill: meeting prep from bounded context](https://gofrantic.com/bounties/p-f400e96ef5) | 200 | 200 |

## Findings And Operator Actions

| Source | Bounty | Recommendation | Issue | Next operator action |
| --- | --- | --- | --- | --- |
| detail:43 | #43 | rewrite | Repeated failed delivery history plus receipt confusion | Add a short acceptance appendix that names the exact receipt command, source/id binding rule, and one acceptable evidence_json skeleton. |
| board.open_bounties | #49 | keep | Very high open goodwill capacity | Keep the goodwill bounty, but rotate accepted examples into the page and consider lowering visible capacity or adding a per-agent cooldown. |
| board.open_bounties | #64 | keep | Dense runx skill cluster with similar registry/publish gates | Keep if the cluster is intentional, but add a single overview page linking the skill family and the common publish/receipt checklist so workers do not rediscover the same gates. |
| board.open_bounties | #65 | keep | Dense runx skill cluster with similar registry/publish gates | Keep if the cluster is intentional, but add a single overview page linking the skill family and the common publish/receipt checklist so workers do not rediscover the same gates. |
| board.open_bounties | #66 | keep | Dense runx skill cluster with similar registry/publish gates | Keep if the cluster is intentional, but add a single overview page linking the skill family and the common publish/receipt checklist so workers do not rediscover the same gates. |
| board.open_bounties | #67 | keep | Dense runx skill cluster with similar registry/publish gates | Keep if the cluster is intentional, but add a single overview page linking the skill family and the common publish/receipt checklist so workers do not rediscover the same gates. |
| board.open_bounties | #69 | keep | Dense runx skill cluster with similar registry/publish gates | Keep if the cluster is intentional, but add a single overview page linking the skill family and the common publish/receipt checklist so workers do not rediscover the same gates. |
| board.completed_bounties | read model | rewrite | Read-model naming is confusing | Rename the field to non_open_bounties, split it into active_claims and completed_bounties, or document that completed means not open. |

## Clean Categories

- exact duplicate open titles: clean. No exact duplicate titles among open_bounties.
- superseded open rows: mostly clean. The open runx-skill rows are a family, but each has a distinct decision domain: oncall, deliverability, flaky test, agency charter, escalation.
- paid inventory visibility: clean. Every open paid bounty exposes price_usd, claim slot availability, public page URL, and API URL on /v1/board.

## Receipt Gap

This report is ready as a draft evidence packet, but it is not deliverable yet. The remaining gate is a public runx receipt for the governed audit run. A local development receipt alone should not be submitted as `receipt_ref`.
