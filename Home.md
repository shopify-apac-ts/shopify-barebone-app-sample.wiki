# [OAuth Flow](https://shopify.dev/docs/apps/build/authentication-authorization/authenticate-standalone-apps)

## App install flow to get Admin API access token and store in app DB

https://github.com/user-attachments/assets/b256860e-f2e0-43e2-a99c-20a0d75cf7d7

Follow the app’s first installation from the Dev Dashboard to Shopify Admin. On the OAuth consent screen, notice which data the app can view and which it can edit.

- [Check details](../blob/main/docs/00-ARCHITECTURE.md#first-embedded-access-and-oauth)

# [Session Token (ID Token)](https://shopify.dev/docs/apps/auth/oauth/session-tokens)

## Basic usage of Session Token (ID Token)

https://github.com/user-attachments/assets/ec04fd90-2259-440b-911d-26fbea0bb0c9

Find the shop in the decoded session token’s `dest` field. Then watch the app check the separate Admin API access token it saved during OAuth.

- [Check details](../blob/main/docs/01-sessiontoken.md)

## Non-embedded Service Connector

https://github.com/user-attachments/assets/15eb7c0a-0acb-46dd-a9a4-17387d07754a

See how the app opens outside Shopify Admin when embedding is turned off. The external login page identifies the shop before anyone signs in.

- [Get details](../blob/main/docs/00-ARCHITECTURE.md#non-embedded-service-connector)

# [Admin Link](https://shopify.dev/docs/apps/admin/admin-links/getting-started)

## External page protection and link to selected data

https://github.com/user-attachments/assets/d1ce4426-c588-4b60-a412-004b66a26849

Choose the app from a product’s **More actions** menu. Match the product ID and title to the GraphQL response, then see what happens when you open the page directly.

- [Get details](../blob/main/docs/02-adminlink.md)

# [Theme App Extension](https://shopify.dev/docs/apps/online-store/theme-app-extensions)

## Theme editor and storefront working with App proxies

https://github.com/user-attachments/assets/054e0b3d-710e-4c91-8f0e-59e9eb43f553

Follow the two app proxy links in the storefront block. Match the test cookie value in the URL to the JSON response, then see Liquid display the signed-in customer’s email.

- [Storefront and app proxy](../blob/main/docs/03-themeapp.md#storefront-sequence)

## Line item properties, and Cart notes and attributes insertion without touching the original theme Liquid

https://github.com/user-attachments/assets/42aaec2c-1d5e-4782-9bdb-fb07ec306d0c

Look for the line item property under the product at checkout. In the order details, find the cart note under **Notes** and the cart attribute under **Additional details**.

- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/product#line-item-properties)
- [Get the code](../blob/main/extensions/my-theme-app-ext/blocks/app-block.liquid)

# [Function for Discount](https://shopify.dev/docs/api/functions/reference/order-discounts)

## Automatic discount working with customer metafields

https://github.com/user-attachments/assets/a4287cf7-4404-4e0d-8de0-3ed56c83d515

Find the 20% discount rate in a customer metafield. Enter the same customer’s email at checkout and watch the discount apply automatically.

- [Check details](../blob/main/docs/04-functiondiscount.md)

# [Function for Shipping](https://shopify.dev/docs/api/functions/reference/delivery-customization)

## Shipping rate filtering by input zip code

https://github.com/user-attachments/assets/72379884-9ca3-4efd-9208-384b973d4a54

Change just the last digit of the postal code at checkout, from 100-0002 to 100-0001. Only Standard shipping remains available.

- [Get details](../blob/main/docs/05-functionshipping.md)

# [Function for Payment](https://shopify.dev/docs/api/functions/reference/payment-customization)

## Payment method filtering by selected shipping rate

https://github.com/user-attachments/assets/ffcb0c70-0e23-41f1-8373-3c59025da0f0

Compare payment methods at the same checkout. Express shipping offers five options, but switching to Standard leaves only Cash on Delivery.

- [Get details](../blob/main/docs/06-functionpayment.md)

# [Web Pixels](https://shopify.dev/docs/apps/marketing/pixels)

## Sending checkout events to GA4 through their API
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/345585797-d7c18ab7-e834-43d0-8c2f-31227ffea098.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T082906Z&X-Amz-Expires=300&X-Amz-Signature=630ede132cfce28d5c7cc7f4b50a2536c78b515877eed0cd3d425778f398b4ed&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/pixels/customer-events)
- [Get the code](../blob/main/extensions/my-web-pixel-ext)

# [Post-purchase](https://shopify.dev/docs/apps/checkout/product-offers/post-purchase)

## Upsell products set in each metafield and get the shop review score in the post-purchase flow
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263058947-b7fd321e-0035-4e61-ba4a-7ca04657c26a.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T082928Z&X-Amz-Expires=300&X-Amz-Signature=97854f5cb26e3eb24ff7193e53ac69d2e3b0bad5d6010734342d76b70e9b96ae&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/apps/checkout/product-offers/post-purchase/getting-started)
- [Get the code](../blob/main/extensions/my-post-purchase-ext)

# [Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions)

## Provide the same upsell and review as post-purchase with IP address blocking
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263059692-cef62252-bdbf-4774-8588-48430414384e.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T082946Z&X-Amz-Expires=300&X-Amz-Signature=5e05886185466d3ec20f8425104c9399e01a36e10a4452784ab6b77df8096748&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/checkoutapi)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Clone a checkout from upsell using Storefront API and set an blacklisted IP address
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263060226-b0a8a962-7919-4e72-b8ef-8f8635f908f2.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083002Z&X-Amz-Expires=300&X-Amz-Signature=f1d3508922a75055872723b47433d603fbf933fb2e608767042b0276f69cf9cd&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/configuration#api-access)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Show the current line items in smart phone only for the collapsed order summary
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263060485-d28f7b01-d4df-49ed-b347-064f7af8cca8.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083039Z&X-Amz-Expires=300&X-Amz-Signature=5f8f7a10ccd841e6a11dc228c71255dbc664f7bd176aad18bc9c9245c6fd061f&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/components/utilities/stylehelper)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Block the checkout with "COMING SOON!" message and clear the cart if a larger quantity is given than allowed one
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/250228238-0936efde-b81a-44ef-876c-834271e62a02.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083057Z&X-Amz-Expires=300&X-Amz-Signature=0adb3f9e175f8f0290503f7ef75319182f78cff6482c7ed6d184caed9d20ef5b&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/checkoutapi#properties-propertydetail-applycartlineschange)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Set cart attributes in checkout in combination with Liquid and JavaScript in theme
[Demo](https://github.com/user-attachments/assets/25527156-93e2-4441-baee-bf020eb36e5b)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/attributes)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+barebone_cart_attribute&type=code)

### TIPS
- ***Note that browser back doesn't work from checkout to cart page because it cashes the previous value and not Shopify's issue.**
- ***If you want to clear the attribute value, set empty (zero length) string in Liquid form or Checkout UI Extension API**

# [Order Management](https://shopify.dev/docs/apps/fulfillment/order-management-apps)

## Fulfillment and capture orders, and use fulfillment service for product inventory management and external fulfillments
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/276880464-b404d517-0c60-406e-a2f3-8be5a37857c8.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083117Z&X-Amz-Expires=300&X-Amz-Signature=4c579d4f4168b96de75983ddab762822bc0c3163c8ce00be1106262aff5b08be&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/apps/fulfillment/fulfillment-service-apps)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+ordermanage&type=code)
### TIPS: Inventory status transformation
- Before checkout: [Available] -> After checkout: [Committed] -> After fulfillment: [No status = the quantity is decreased]
  - [Dev. doc](https://shopify.dev/docs/apps/fulfillment/inventory-management-apps)
  - You can catch the change in [inventory_levels/update webhook](https://shopify.dev/docs/api/admin-graphql/unstable/enums/WebhookSubscriptionTopic#enums-INVENTORY_LEVELS_UPDATE) to query [Inventory Item & Inventory Level](https://shopify.dev/docs/apps/fulfillment/inventory-management-apps/quantities-states) to send back the latest quantities and status to your external system.

# [Multipass](https://shopify.dev/docs/api/multipass)

## Login Shopify store with a dummy SSO  
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/276884274-507dc4ae-b85b-4baa-a507-ccad28f200b4.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083137Z&X-Amz-Expires=300&X-Amz-Signature=409301a1ba377bfbe10c8d09f1647030ed359f43f01b886dc6dd5839c3186c13&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/multipass)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+%2Fmultipass&type=code)

# [Bulk Operation](https://shopify.dev/docs/api/usage/bulk-operations)

## Import product data using JSONL file upload
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/276888375-7e0668d0-b231-4d46-8dd9-8590458a7b33.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083159Z&X-Amz-Expires=300&X-Amz-Signature=bf56d13a169736f7097c6b4b1ef87c075a3e0e87909e5a72088377c8034ff1fe&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/usage/bulk-operations/imports)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+%2Fbulkoperation&type=code)

# [Storefront API](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/)

## Cart creation with a public token in a plain HTML page
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/286912222-c8b84cf7-4c61-42f2-a8c7-70ab82608e05.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083604Z&X-Amz-Expires=300&X-Amz-Signature=d5e1cdf9c4c4fa0487d5826ca9019fb5904d46bcdd80ab75344c54ec387aaad8&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/storefront/unstable/mutations/cartCreate)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+cartCreate&type=code)

## How the public token is used at the client side
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/286881568-cb2e9ea1-1d5b-49f4-95ca-d79a8a041597.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083237Z&X-Amz-Expires=300&X-Amz-Signature=f4eff538e0c919186bcc76f2feb4998037d81cd1f08de45bfc714f17af86f694&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/usage/authentication#getting-started-with-public-access)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample%20callStorefrontAPI&type=code)

## How the private token is used at the server side
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/286886729-aff8e263-537e-4c27-8c0d-c38e06e176e4.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083524Z&X-Amz-Expires=300&X-Amz-Signature=e4df6b171d136bbfe5c8cbc3f47685a270c3e59ebbd1cb47b8e426443ee30c9f&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/usage/authentication#getting-started-with-private-access)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+router.post%28%27%2Fstorefront%27&type=code)

### TIPS
- **Public Token** can be used for **Storefront API** only as `X-Shopify-Storefront-Access-Token` with `unauthenticated` scope only which can be revealed without expiration. **Private Token** can be used for **Admin API** as `X-Shopify-Access-Token` like OAuth Token, also for **Storefront API** as `Shopify-Storefront-Private-Token` With `authenticated` and `unauthenticated` scopes both (but they need to be included by the parent OAuth scopes) which can **NOT** be revealed and with expiration. **Public / Private Token** get disabled immediately once the parent OAuth token gets deactivated with the app uninstall or other token handling.

## How to switch the language and country in context
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/286904777-9ee9ffe3-d7b9-49ff-ab5c-8da8e8e2e955.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T083542Z&X-Amz-Expires=300&X-Amz-Signature=c000d9c05c30f02d053c639cc365f3115324995e9bb0acf2ebb7a70d95c99296&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/markets/)
- [Get the code](https://github.com/search?q=repo%3Ashopify-apac-ts%2Fshopify-barebone-app-sample+%40inContext&type=code)

### TIPS
- Checkout context depends on `BuyerIdentity`, so even if you create a checkout with a country locale (e.g. `US`), if the logged in customer has another country address (e.g. `JP`), the checkout context gets override with the customer's buyer identity.



# Golden Master Testing

## Shopify Web Pixel

https://github.com/user-attachments/assets/6547c302-cd42-491e-b3ac-d35c3f7c7216

Replay a Web Pixel test against an approved result. Watch the test catch a quantity of one instead of two, then pass again after the fix.

- [Get details](../blob/main/docs/17-maintenance.md)
