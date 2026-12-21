# Architecture decision records

One file per decision, named `NNNN-slug.md`, with `status`, `date` and the requirements it affects in the front matter. A superseded record stays in place and names its successor.

| ADR | Decision | Status |
|---|---|---|
| [ADR-0017](0017-recovery-region-data-replication.md) | Region model, data replicated to two recovery regions, warm standby in us-east-1 | superseded by ADR-0019 |
| [ADR-0019](0019-hot-standby-recovery-region.md) | Two regions, hot standby in us-east-1 | accepted |

## Numbering

The first record in this repository is ADR-0017. Earlier numbers (ADR-001 to ADR-016) are cited by [the requirements](../requirements/srs.md) and [the traceability table](../requirements/traceability.md); their text is not in this repository. ADR-0018 is also absent, and no document here says why.
