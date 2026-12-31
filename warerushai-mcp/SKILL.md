---
name: warerushai-mcp
description: Connects Claude to WareRushAI via OAuth 2.1 Streamable HTTP MCP to audit European multi-warehouse inventory, reconcile multichannel e-commerce orders (Shopify, WooCommerce, Allegro, eMAG, Mirakl), check EU VAT invoices, and track shipments across 60+ parcel carriers.
---

# WareRushAI E-Commerce & Warehouse Operations Skill

Use this skill when managing European multichannel e-commerce inventory, marketplace orders, EU VAT invoicing, and parcel fulfillment through the official **WareRushAI** Remote MCP server (https://warerushai.com/mcp).

## Use Cases

- **Multi-warehouse stock audit:** Check real-time SKU quantities across warehouses and flag low-stock or overselling risks.
- **Multichannel order reconciliation:** Inspect incoming orders from Shopify, WooCommerce, Allegro, eMAG, and Mirakl marketplaces in one view.
- **EU VAT invoice verification:** Review multi-currency invoice statuses before dispatch.
- **60+ European courier tracking:** Check shipping labels and parcel statuses across GLS, DPD, DHL, Packeta, FoxPost, and MPL.

## Example Prompts

- *"Audit all SKUs with fewer than 5 units left in our main warehouse and group them by supplier."*
- *"Show unfulfilled Shopify and Allegro orders from the last 24 hours that still need courier labels."*
- *"Check whether any dispatched orders today are missing their EU VAT invoice."*

## Safety Guidelines

- Always query stock, order, and shipment tools in read-only mode first.
- Ask for explicit confirmation before executing any stock adjustment, invoice issuance, or carrier label creation.

## References

- **Official MCP Endpoint:** https://warerushai.com/mcp (Streamable HTTP, OAuth 2.1)
- **Platform:** https://warerushai.com
- **Public Skill & Connector Repo:** https://github.com/gastom1987-prog/WareRushAI-Public