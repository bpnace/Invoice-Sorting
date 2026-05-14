# Architecture Notes

This document describes the public-safe shape of the invoice sorting system.
It deliberately avoids implementation details that would expose private
infrastructure, account structure, or reusable bookkeeping logic.

## System Shape

```mermaid
flowchart TB
  intake["Chat or Form Intake"] --> router["Message Router"]
  router --> extract["AI Extractor"]
  extract --> validate["Validator"]
  validate --> archive["Receipt Archive"]
  validate --> ledger["Accounting Table"]
  validate --> summary["Summary Database"]
  archive --> confirm["Confirmation"]
  ledger --> confirm
  summary --> confirm
```

## Boundaries

- Intake channels are abstracted.
- Storage location names are not published.
- Transaction categories are not published.
- Prompt text is replaced with behavior-level descriptions.
- Database and table structures are intentionally omitted.

## Public Interface

The public artifact exposes only these concepts:

- source message
- extracted transaction draft
- validation result
- archive status
- record status
- confirmation message

No concrete field names, identifiers, endpoints, credentials, prompts, or payload
examples are included.
