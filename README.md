# kofbank

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [Decode.IQ (C/C++ -> Safe Rust, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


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

## Deploy Cobol.IQ & Decode.IQ on AWS Marketplace (100% Air-Gapped Containers)

Run the deterministic **CodeTruth & MCP Engines** directly inside your private AWS VPC (Amazon ECS, EKS, Fargate, or on-prem Docker/Kubernetes) with zero telemetry and zero LLM hallucinations:

- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (SCMP Standard Contract, 52 deterministic mainframe MCP tools, `cobol2rust`, verified Java Spring Boot / FastAPI synthesis, 42.2 MB non-root Linux container).
- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, forensic `compare-parity`, 39.0 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`) and stdio MCP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com](https://coboliq.com) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
