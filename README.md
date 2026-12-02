# kofbank

> ⚠️ **FORENSIC AUDIT ALERT:** *"Vibecoded? Cool. But don't use until you fix :)"*  
> See the complete **[KofBank Forensic Audit & Code Crime Report](KOFBANK_CODE_CRIME_REPORT.md)** (103 memory nukes, 217 schema clashes, and 7 broken financial invariants detected by CobolIQ).

Banking institution modeled as software. COBOL core first; Kof is the modern
integration layer later. Local development runs on GnuCOBOL with VSAM-like
indexed datasets; the design targets z/OS, CICS, VSAM, DB2, MQ and JCL.

## Run

```
make build
make test
make bank ARGS="account open ACC000000001 C000000001 1000 500000"
make eod
```

## Layout

```
cobol/foundation   runtime: config, status, keys, hash, journal, lock, audit, idempotency
cobol/customers    party and customer lifecycle
cobol/accounts     account opening and status
cobol/ledger       double-entry chart, journal, postings, trial balance
cobol/transactions transaction lifecycle: create, authorize, post, settle, complete, cancel, reverse, return
cobol/payments     payment lifecycle, rails, return, reversal, reconciliation
cobol/products     effective-dated product catalog and rules
cobol/interest     deterministic interest, compounding and fee calculation
cobol/limits       centralized limit rules and period usage
cobol/reconciliation runs, matching, exceptions, resolution
cobol/batch        end-of-day orchestration
copybooks          shared record layouts
jcl                mainframe job skeletons
operations         operator scripts and runbooks
tests              golden datasets and invariant checks
```

## Rules

- COBOL is the core. No business logic outside it.
- No comments in code. The code expresses itself.
- Small files, Unix and KISS.
- Every financial effect is persisted, balanced and auditable.
- Unknown requirements are explicit, never guessed.


## License

KofBank is free and open-source software licensed under the **GNU General Public License v3.0 (GPLv3)**.

See the `LICENSE` file for the complete license terms.

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Cobol.IQ on AWS Marketplace (100% Air-Gapped Container)

Run the same deterministic **CodeTruth & MCP Engine** (52 tools, Streamable HTTP `0.0.0.0:8000/mcp` + CLI, zero telemetry, non-root Linux container) directly inside your private AWS VPC (Amazon ECS, EKS, Fargate, or self-managed Kubernetes):

- **AWS Marketplace Listing (Live):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4)
- **Pricing:** `$1,000/month` flat subscription (unlimited usage, SCMP Standard Contract, billed directly on your AWS invoice — zero sales calls required)
- **Compatible AI Agents:** Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, VS Code
- **Docs & Enterprise Inquiries:** [coboliq.com](https://coboliq.com) | `sales@coboliq.com` | [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
<!-- DECODEIQ_MCP_CTA_END -->
