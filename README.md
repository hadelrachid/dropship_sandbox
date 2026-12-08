# Dropship Sandbox — Domain-System OS Plugin

Isolated Dropshipping Sandbox & Circuit Breaker plugin for **[Domain-System OS](https://github.com/hadelrachid/domain-system)** (`DomainDrop` + `DomainCommerce`).

## Key Capabilities
- **ON/OFF AliExpress API Circuit Breaker** via `domain_drop.resolve_api_client` hook (`SandboxAliExpressApiClient` implementing `AliExpressApiClientInterface` & `AliExpressOrderCreatorInterface`).
- **Checkout Guardrail** via `commerce.checkout.before_process` hook preventing accidental high-value charges during staging.
- **Test Product Lifecycle** (`SANDBOX_*` prefixed test products with strict delete protection so real catalog items can never be touched).
- **End-to-End Tracking Simulator** advancing shipments through every logistics step (`created` → `posted` → `in_transit` → `out_for_delivery` → `delivered`) and triggering real `domain_drop.tracking.updated` events.

## License
MIT
