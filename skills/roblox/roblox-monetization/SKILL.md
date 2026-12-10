---
name: roblox-monetization
description: "Use for Roblox monetization workflows involving passes, developer products, subscriptions, purchase prompts, receipt processing, and entitlement validation."
---

# roblox-monetization

## When to Use

Use for game passes, developer products, subscriptions, purchase prompts, ownership checks, receipt processing, and purchase-related UI.

## Decision Rules

- Distinguish durable entitlements (passes) from repeatable consumables (developer products).
- Use MarketplaceService APIs appropriate to each product type.
- Process developer-product receipts on the server with idempotent fulfillment.
- Never grant benefits solely because a client reports a successful prompt.
- Centralize product IDs and entitlement policy.
- Follow current commerce, regional pricing, and disclosure requirements.

## Instructions

1. Choose the correct product type.
2. Use the documented product-specific prompt/ownership flow.
3. Validate entitlements with authoritative platform APIs.
4. Implement ProcessReceipt on the server for developer products.
5. Use PurchaseId as an idempotency key and persist fulfillment safely.
6. Do not acknowledge a receipt before durable fulfillment.
7. Handle retries, duplicate delivery, disconnects, and storage failures.
8. Make purchase contents and recurring charges clear.

## Using References

- `references/product-types-and-receipt-security.md`: pass/product distinctions and safe receipt processing.

## Checklist

- Product type matches its economic behavior.
- Server validates entitlements.
- Receipt handling is idempotent and retry-safe.
- Fulfillment is durable before acknowledgement.
- Client prompt results are not trusted as authority.
- Purchase UX follows platform policies.
