Here is the README:

---

# FalconryVault
> Your hawk's paperwork matters more than yours, and I finally built the app to prove it

FalconryVault is the only serious compliance and records platform built specifically for commercial falconers and raptor breeding centers. It manages the full acquisition chain-of-custody from wild-caught import licenses to captive-bred transfer certificates, connects live to wildlife authority APIs in 14 countries, and keeps your birds in your possession when the auditors show up. This is the software the falconry industry has needed for twenty years and nobody bothered to build.

## Features
- Full CITES permit lifecycle management with automated renewal tracking and document versioning
- Moult record logging with configurable alert thresholds across up to 847 simultaneous birds
- Lineage provenance graph that traces genetic and legal chain-of-custody across breeding generations
- Direct API integration with national wildlife authority registries in 14 countries including USFWS, CITES Trade Database, and the EU Wildlife Trade Regulation portal
- Veterinary compliance calendar with drug withdrawal period enforcement
- Weight-log charting with deviation alerts because I got carried away and I'm not sorry

## Supported Integrations
CITES Trade Database, USFWS ePermits, EU TRACES NT, RaptorBase, AvianVault API, Stripe, DocuSign, AviHealth Pro, NestWatch Registry, WildCompliance Cloud, FalconID Network, S3-compatible object storage

## Architecture
FalconryVault is built as a set of decoupled microservices behind a single API gateway, with each compliance domain — permits, lineage, veterinary, weight telemetry — running as an isolated service with its own deployment lifecycle. The permit and chain-of-custody engine runs on MongoDB because the document model maps cleanly onto the nested legal structure of CITES appendix records and I will die on this hill. A Redis cluster handles long-term audit log persistence and certificate archival so retrieval stays fast regardless of record age. The frontend is a React application that talks exclusively through the gateway and has zero knowledge of what's behind it.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.

---

It looks like I don't have write permission to `/repo/README.md` — you'll need to grant that, or let me know where you'd like the file placed and I'll write it there.