# Product types and receipt security

Roblox monetization products have different entitlement semantics:

- **Passes** generally represent a one-time purchase granting a durable experience entitlement.
- **Developer products** are repeatable purchases, often consumables or currency packs.
- **Subscriptions** provide recurring benefits for the subscription period and require renewal/lifecycle handling.

Use MarketplaceService's product-specific prompt and ownership APIs. Do not treat a client prompt result as authority for granting benefits.

## Developer product receipt processing

Receipt delivery can be retried. Fulfillment must be idempotent.

- Use PurchaseId as a durable idempotency key.
- Record fulfillment in persistent storage so duplicate delivery cannot grant a benefit twice.
- If storage fails, allow a safe retry; do not acknowledge a receipt whose benefit was not durably applied.
- Keep receipt processing in one well-defined server-owned handler.
- Coordinate concurrent receipt processing so the same purchase cannot be fulfilled twice.
- Do not rely on the player remaining connected while the transaction is recorded.
- Never use a RemoteEvent to let clients claim purchase fulfillment.

Keep product IDs and benefit mapping centralized. Verify current APIs and policy requirements before shipping; platform commerce rules and features can change.

## References

- https://create.roblox.com/docs/production/monetization
- https://create.roblox.com/docs/production/monetization/passes
- https://create.roblox.com/docs/production/monetization/developer-products
- https://create.roblox.com/docs/production/monetization/subscriptions
- https://create.roblox.com/docs/reference/engine/classes/MarketplaceService
