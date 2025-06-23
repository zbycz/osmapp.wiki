```

`yarn upgrade-interactive --latest`

## Test cases

- [ ] map loads with anonymous window (no localstorage, etc.)
- [ ] LayerSwitcher: switch maps
- [ ] LayerSwitcher: add custom layer
- [ ] LayerSwitcher: indoor layer works http://localhost:3000/#17.32/50.0726/14.4021 + POIs clickable
- [ ] login + logout works
- [ ] add new item to TEST_API - in `.env.local` use `NEXT_PUBLIC_ENABLE_TEST_API=true`
- [ ] SSR works for http://127.0.0.1:3000/node/6
- [ ] SearchBox searches for "Prague", shown favourites
- [ ] climbingTiles: in `.env.local` use `NEXT_PUBLIC_CLIMBING_TILES_LOCAL=true`
- [ ] og-image: test http://127.0.0.1:3000/api/og-image?id=r17133360 and http://127.0.0.1:3000/api/og-image?id=n1601232488


Previous: https://github.com/zbycz/osmapp/pull/1118


TODO major version: + leave `eslint` for later and omit `husky` as usual.

```