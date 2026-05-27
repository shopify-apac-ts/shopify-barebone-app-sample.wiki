# TIP: Multiple Shipping Addresses on Shopify

Created: 2026-05  
Target: Shopify Partners / Merchant Store Builders

Shopify's standard checkout is designed around `1 order = 1 delivery address`. For gifts, get-well gifts, B2B bulk purchases, or other cases where one buyer wants to ship items to multiple addresses, there is no single official Shopify feature that satisfies every requirement. The practical options are workarounds with different trade-offs.

## Approaches

| Approach | Payment count | Checkout UI fit | Shipping and tax accuracy | Fulfillment fit | Best for |
|---|---:|---|---|---|---|
| A. Draft Order | 1 | Medium | High if implemented server-side | Medium | One payment is mandatory |
| B. Split Checkout | Per address | High | High | High | Clean checkout and accurate per-address calculation |
| C. Cart Attributes + Shipment Segmentation | 1 | High | Low to medium | Low unless custom 3PL flow exists | One payment plus custom fulfillment control |
| D. Third-party App | Depends on app | Depends on app | Depends on app | Depends on app | Fast prototype / lowest initial cost |

## A. Draft Order

Collect multiple delivery addresses in a custom UI, create a Draft Order server-side, and send or redirect the buyer to the draft order invoice URL.

- [Shopify docs: DraftOrder object](https://shopify.dev/docs/api/admin-graphql/latest/objects/DraftOrder)
- [Shopify docs: draftOrderCreate](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderCreate)
- [Shopify docs: draftOrderInvoiceSend](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderInvoiceSend)
- [Shopify docs: draftOrderComplete](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderComplete)
- [Shopify docs: REST DraftOrder resource](https://shopify.dev/docs/api/admin-rest/latest/resources/draftorder)

Use this when one payment is mandatory and the merchant can explain the locked-address checkout wording before payment. Avoid it when a normal consumer checkout experience is more important than single-payment consolidation.

## B. Split Checkout

Create a separate cart for each delivery address and send the buyer to each cart's `checkoutUrl`. This can also be triggered from a Checkout UI Extension by calling the Storefront API and opening the generated checkout URL.

- [Demo: Clone a checkout from upsell using Storefront API and set a blacklisted IP address](Home#clone-a-checkout-from-upsell-using-storefront-api-and-set-an-blacklisted-ip-address)
- [Demo: Cart creation with a public token in a plain HTML page](Home#cart-creation-with-a-public-token-in-a-plain-html-page)
- [Shopify docs: Storefront API overview](https://shopify.dev/docs/api/storefront/latest)
- [Shopify docs: Cart object](https://shopify.dev/docs/api/storefront/latest/objects/Cart)
- [Shopify docs: cartCreate](https://shopify.dev/docs/api/storefront/latest/mutations/cartCreate)
- [Shopify docs: cartBuyerIdentityUpdate](https://shopify.dev/docs/api/storefront/latest/mutations/cartBuyerIdentityUpdate)
- [Shopify docs: Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions/latest)
- [Shopify docs: Storefront API from Checkout UI Extension](https://shopify.dev/docs/api/checkout-ui-extensions/latest/target-apis/platform-apis/storefront-api)
- [Shopify docs: Link component](https://shopify.dev/docs/api/checkout-ui-extensions/latest/web-components/actions/link)
- [Source: Checkout UI Extension upsell](../blob/main/extensions/my-checkout-ui-ext/src/Upsell.jsx)
- [Source: Plain Storefront API sample](../blob/main/views/storefront.html)
- [Source: Storefront API routes](../blob/main/app.js)

Use this when clean checkout UX, Checkout Extensibility compatibility, and accurate shipping/tax calculation per address matter more than one consolidated payment.

## C. Cart Attributes + Shipment Segmentation

Keep one order and one payment, then store per-item or per-address shipping instructions in line item properties or cart attributes. The merchant or 3PL splits shipments after the order is placed.

- [Demo: Set cart attributes in checkout in combination with Liquid and JavaScript in theme](Home#set-cart-attributes-in-checkout-in-combination-with-liquid-and-javascript-in-theme)
- [Demo: Line item properties, and Cart notes and attributes insertion without touching the original theme Liquid](Home#line-item-properties-and-cart-notes-and-attributes-insertion-without-touching-the-original-theme-liquid)
- [Shopify docs: cartAttributesUpdate](https://shopify.dev/docs/api/storefront/latest/mutations/cartAttributesUpdate)
- [Shopify docs: Product template overview](https://shopify.dev/docs/storefronts/themes/architecture/templates/product/overview)
- [Shopify docs: Cart notes and attributes](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart#support-cart-notes-and-attributes)
- [Shopify docs: Checkout UI Extension Attributes API](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/attributes)
- [Source: Theme app block](../blob/main/extensions/my-theme-app-ext/blocks/app-block.liquid)
- [Source search: cart attribute sample](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+barebone_cart_attribute&type=code)

Use this only when the merchant controls fulfillment operations or has a 3PL that can read additional order data and split shipments with custom logic.

## D. Third-party Apps

Install a Multiple Address Shipping app from the Shopify App Store. Many apps internally use a variation of Draft Order or Split Checkout.

- [Shopify App Store search: multiple address shipping](https://apps.shopify.com/search?q=multiple%20address%20shipping)

Use this for low-cost prototyping or when the internal implementation can remain a black box.

## Selection Guide

| Requirement | Recommended approach |
|---|---|
| One payment is mandatory | A or C |
| Clean standard checkout UX is the priority | B |
| Accurate shipping and tax per address is mandatory | B |
| Standard fulfillment and 3PL compatibility matter | A or B |
| Custom warehouse or custom 3PL can split shipments | C |
| Lowest initial cost / prototype first | D |

## Merchant Agreement Checklist

Before implementation, agree with the merchant on:

- Shopify does not currently provide a perfect native multi-shipping-address checkout flow.
- Workarounds may be affected by future Shopify checkout or UI wording changes.
- Option A can show locked-address wording in checkout.
- Option B creates multiple payments and multiple orders.
- Option C requires custom shipping operations and may not fit Shopify Shipping or standard fulfillment flows.
- Third-party apps can reduce implementation cost but introduce app dependency.

## Potential Samples To Add

The repository already has good samples for Option B and Option C. The most useful additions would be:

- Draft Order multi-shipping proof of concept using `draftOrderCreate` and `invoiceUrl`.
- Checkout UI Extension address collection UI that writes structured delivery instructions to cart attributes.
- Order webhook sample that reads cart attributes / line item properties and sends shipment-splitting data to an external 3PL.