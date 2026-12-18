# nosit.app

Landing page + Android App Links verification for **NoSit** (`co.sitbit.sitbit`).

Hosted via GitHub Pages at [https://nosit.app](https://nosit.app) (with deferred `CNAME` cutover from `sitbit.co`).

## Setup Checklist

- [ ] Replace `REPLACE_WITH_YOUR_RELEASE_SHA256_FINGERPRINT` in `.well-known/assetlinks.json`
- [ ] Replace `REPLACE_WITH_YOUR_DEBUG_SHA256_FINGERPRINT` in `.well-known/assetlinks.json`
- [ ] Enable GitHub Pages: Settings → Pages → Branch: main
- [ ] Switch `CNAME` from `sitbit.co` to `nosit.app` once DNS & redirect are ready
- [ ] Verify: `https://nosit.app/.well-known/assetlinks.json` loads correctly

## DNS Setup

In DNS settings for `nosit.app`, add these records:

| Type  | Name | Value                  | TTL  |
|-------|------|------------------------|------|
| A     | @    | 185.199.108.153        | 600  |
| A     | @    | 185.199.109.153        | 600  |
| A     | @    | 185.199.110.153        | 600  |
| A     | @    | 185.199.111.153        | 600  |
| CNAME | www  | tekaina.github.io      | 600  |

## Verify assetlinks.json

After deploy, test at:
https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://nosit.app&relation=delegate_permission/common.handle_all_urls
