# BetaData API documentation

Customer-facing documentation for the BetaData API, published with Mintlify. The site is configured for `docs.betadata.com.ng` and is also available at `betadata.mintlify.site` while custom-domain verification completes.

## Contents

- `docs.json` — site navigation, branding, and API reference settings.
- `openapi.json` — OpenAPI 3.1 description of the public `api/v1` routes.
- `index.mdx`, `quickstart.mdx`, and `guides/` — integration guidance.

The OpenAPI description is based on the PHP handlers in the sibling `Betadata` repository. Check those handlers before changing request fields, response examples, or order behavior. Catalog IDs and prices must come from the live API. Purchase calls use a live NGN wallet, so the API playground is configured to show copyable requests without sending them.

## Preview and validate

Install the [Mintlify CLI](https://www.mintlify.com/docs/installation) from its official source, then run these commands in this directory:

```bash
mint dev
mint validate
```

Changes to the default Git branch are deployed by the connected Mintlify GitHub app. Pull requests receive preview deployments.

## Support

For account and API questions, use the [BetaData support page](https://data.betadata.com.ng/user/support.php).
