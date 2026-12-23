# monitor.dabotap.com

Static landing page, laptop app page, privacy policy and support page for Baby Monitor. No build step
and no JavaScript. The live site is published from the public **`chiefbrob/monitor-site`** repo via
GitHub Pages, with a proxied Cloudflare CNAME for `monitor.dabotap.com` in front of it.

## Source

- `index.html` — landing
- `laptop.html` — Ubuntu laptop app: features, install notes and downloads
- `privacy.html` — Play privacy policy (also covers the laptop app)
- `support.html` — FAQ
- `fgs-microphone.html` — Play Console demo: microphone foreground service
- `fgs-camera.html` — Play Console demo: camera foreground service
- `videos/` — the two demo MP4s and their posters
- `screenshots/` — app captures used by the phone mockup, plus `laptop-app.png`, a real app capture
  with simulated camera feeds used by `laptop.html`
- `CNAME` — `monitor.dabotap.com`
- `.nojekyll` — keep GitHub Pages from running Jekyll

## Laptop downloads

The laptop app's source lives in the app repo (`desktop/`). Its installers are not stored in this
site repo: they are attached to the public release `laptop-v0.9.1` in `chiefbrob/monitor-site`, and
`laptop.html` links straight to them:

- `https://github.com/chiefbrob/monitor-site/releases/download/laptop-v0.9.1/baby-monitor-laptop-0.9.1-x86_64.AppImage`
- `https://github.com/chiefbrob/monitor-site/releases/download/laptop-v0.9.1/baby-monitor-laptop-0.9.1-amd64.deb`

The release page is `https://github.com/chiefbrob/monitor-site/releases` and is the fallback link on
the page. When the laptop version changes, update the two URLs, the release tag and the file names in
`laptop.html` and `README.md`.

`screenshots/laptop-app.png` is present (the Featured layout with three simulated feeds; the app's
Test media chip is visible and the caption says so). `laptop.html` puts the image in an `<object>`
with a labelled CSS illustration as its HTML fallback: when the PNG is present and valid the real
capture shows, and when it is absent the page displays the illustration and says so. Do not present
the illustration as a real screenshot. To refresh it, copy a selected capture from
`desktop/screenshots/` (produced by `npm run smoke:xvfb`).

## Publish

```bash
scripts/publish-site.sh
```

That copies this folder into `chiefbrob/monitor-site` and pushes. GitHub Pages rebuilds in a minute
or two; Cloudflare may serve a cached copy for up to ten minutes.

The older Cloudflare Pages workflow in the app repo (`.github/workflows/site.yml`) is manual-only
and is not the live path. Do not point the domain at both hosts.

## HTTPS

`monitor.dabotap.com` is a **proxied** Cloudflare CNAME to `chiefbrob.github.io`. Cloudflare
terminates TLS with the zone's `*.dabotap.com` certificate and GitHub Pages serves the files. Keep
the record proxied: with it switched to DNS-only, GitHub presents its `*.github.io` certificate and
every browser shows a name-mismatch error. Resolvers that cached the DNS-only answer keep the error
until that old TTL expires, even after the proxy is restored.

Check the edge directly when a browser still complains:

```bash
dig +short @adele.ns.cloudflare.com monitor.dabotap.com A
curl -sSI --resolve monitor.dabotap.com:443:<edge-ip> https://monitor.dabotap.com/
```

## Before publishing

- Keep `site/privacy.html` in step with `docs/PRIVACY.md` and the Play Data safety form. The apps have
  no ad SDK; the policy must stay that way unless the product changes.
- Keep the laptop download links pointed at the public monitor-site release and verify they resolve
  before publishing. The main app repo is private; do not link visitors to its release assets.
- Replace `brian@dabotap.com` if the support inbox changes.
- Do not add analytics, tracking pixels or a mailing-list form.
