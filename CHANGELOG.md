# Changelog

- Register Minswap’s native MasterChef farming policy so wallets can identify harvest payouts that burn reward vouchers.

- Identify the native payment script at ADA Handle’s [reference script address](https://api.handle.me/scripts) as ADA Handle.

- Register the native ADA Handle minting policy alongside the existing personalization scripts.

- Pin the registry database client, environment loader and validation dependencies to reviewed versions. Refresh the npm lock and the TypeScript tooling used by registry scripts.
