# Sample Connect Provider

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/sample-connect-provider/master/art/banner-sample-connect-provider.jpg" alt="Selldone Sample Connect Provider — Laravel + Vue reference bridge for Connect OS" width="100%">
</p>

The Sample Connect Provider is a Laravel 8 + Vue 2 reference project that shows how a third-party service — a dropshipping supplier, fulfillment center or marketplace — builds a **bridge** to **Selldone® Connect OS**. It implements the OAuth 2.0 login flow, verifies signed webhooks from Selldone and answers each webhook with sample products, categories and order data.

> [!WARNING]
> **This is a test project. Never use it as a live/production service.** It contains hard-coded sample credentials and tokens and shows your provider keys in the browser. Use it to learn the flow, then build your own bridge.

## Key concepts

| Term | Meaning |
|---|---|
| **Connect OS** | A Selldone service that helps businesses sync products, orders and customers between their shops and third-party services. |
| **Provider** | A third-party service such as a dropshipping supplier, fulfillment center or marketplace. |
| **Bridge** | The code that handles APIs and webhooks between the provider and Selldone Connect OS. This repository is a sample bridge. |
| **Fulfillment** | A sub-order. When a basket is checked out, Selldone splits it into fulfillments and sends each to its provider. |

## Start here

- [Getting Started](Getting-Started) — install and run the sample.
- [Provider Setup](Provider-Setup) — create the provider and bridge on Selldone.
- [Authentication Flow](Authentication-Flow) — how merchants connect their shops to your service.
- [Webhooks](Webhooks) — what Selldone sends and what you must return.

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Requirements, install, environment variables, build and serve. |
| [Provider Setup](Provider-Setup) | Step-by-step configuration in the Selldone providers panel. |
| [Authentication Flow](Authentication-Flow) | OAuth 2.0 login, grant/reject redirects and token exchange. |
| [Webhooks](Webhooks) | Signature verification, request fields and response builders for all 7 webhooks. |
| [Provider API](Provider-API) | Calling the Selldone provider API with your secret key. |
| [Connect Modes](Connect-Modes) | Migration, Dropshipping, Marketplace, Accounting, Other: webhooks and scopes. |
| [Project Structure](Project-Structure) | Where routes, controllers, the `Selldone\provider` library and Vue pages live. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/sample-connect-provider/master/art/webapp.png" alt="Sample connect provider web app" width="100%">
</p>

## Where it fits

Your bridge runs on your own server. Selldone calls it through signed webhooks to sync catalogs and send orders, and your service can call the Selldone provider API with its secret key. Merchants enable your service from their shop's **Channel > Connect OS** tab.

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [erp](https://github.com/selldone/erp) — Connect ERP software to Selldone shops.
- [backoffice-sdk](https://github.com/selldone/backoffice-sdk) — Admin API client ([wiki](https://github.com/selldone/backoffice-sdk/wiki)).
- [vendor-sdk](https://github.com/selldone/vendor-sdk) — Marketplace vendor panel API client.
- [core](https://github.com/selldone/core) — Shared models, types and enums.
- [All Selldone repositories](https://github.com/selldone)

## Videos

- [Sample: Printful connection flow](https://youtu.be/CqgZG3Vkf64)
- [How to add my service as a provider](https://youtu.be/cVZZRJZv5x8)

## Next steps

- [Getting Started](Getting-Started)
- [Provider Setup](Provider-Setup)
- [Repository README](https://github.com/selldone/sample-connect-provider#readme)
