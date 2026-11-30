# connectanytime-site

Landing page for ConnectAnytime, one-tap Connect for the NYU Shanghai VPN on
[Mac](https://github.com/muunkk/connectanytime),
[iPhone](https://github.com/muunkk/connectanytime-mobile/tree/main/ios) and
[Android](https://github.com/muunkk/connectanytime-mobile/tree/main/android)
(iPhone and Android share the `muunkk/connectanytime-mobile` repo).

Live at https://www.melboonchan.com/connectanytime. melboonchan.com (repo `muunkk/melboonchan`) proxies
`/connectanytime/*` to this Vercel project (boonchan.com redirects there), so pushes to `main` here deploy it. The site lives
under `/connectanytime/` in this project too, and `/` redirects there.

- `public/connectanytime/` is the static site (one HTML page, one small script, icons). Keep
  every asset path prefixed with `/connectanytime/` so it resolves through the proxy.
- `api/android.js` redirects `/connectanytime/download/android` to the newest APK from
  `muunkk/connectanytime-mobile` (its `android-v*` releases). Android releases are all pre-releases, which GitHub's `/releases/latest/download/` shortcut skips. Vercel caches the
  redirect for up to 20 minutes; after withdrawing an APK, purge the CDN cache (Vercel dashboard ›
  Project › Settings › Caches) or redeploy.
- The Mac button uses `/releases/latest/download/ConnectAnytime.dmg` directly.
- `vercel.json` sets the rewrite and security headers (strict CSP: no inline scripts).

Not affiliated with Cisco or NYU.
