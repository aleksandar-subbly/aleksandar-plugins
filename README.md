# aleksandar-plugins

Subbly marketplace. Each plugin lives in `plugins/<slug>/` and is listed in `marketplace.json`. The tooling here (lint config, `schemas/`) comes from [subbly-plugin-examples](https://github.com/subbly/subbly-plugin-examples).

`pnpm install`, then `pnpm lint`. Zero errors is the release gate. To release, bump `version` in `marketplace.json` and merge to `main`. The one version covers every plugin in this repo.

## Plugins

| Plugin | What it does |
| --- | --- |
| `web3forms` | Sends contact form submissions to the merchant's inbox through Web3Forms. Setup wires the existing contact form or adds one. |

## Known lint warnings

- `web3forms`, `field/public-credential` on `ACCESS_KEY`: kept on purpose. The Web3Forms FAQ says the access key is public and does not need hiding; it can only send email to the inbox it belongs to. Web3Forms accepts server-side submissions only on a paid plan with a whitelisted server IP, so the form must post from the browser, and the key needs `public: true`.
