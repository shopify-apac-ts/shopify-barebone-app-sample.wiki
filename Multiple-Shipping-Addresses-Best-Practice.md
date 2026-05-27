Shopify's standard checkout is designed around `1 order = 1 delivery address`. Use cases such as gifts, get-well gifts, and B2B bulk purchases, where a buyer wants to ship items to multiple addresses in a single purchase flow, are not covered by one official native Shopify feature. Some kind of workaround is required.

This page summarizes four realistic approaches and links to related sample code and demos in this repository.

## 1. Overview of the four approaches

### A. Draft Order method

```note
[Customer]
  -> [Shipping address input UI]
  -> [Draft Order API]
  -> [Invoice URL]
  -> [Standard Checkout with locked shipping address]
  -> [Payment]