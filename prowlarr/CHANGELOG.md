# Changelog

## 3.2.1.5871

- Bumped LinuxServer.io `prowlarr` to `3.2.1.5871` (auto-update).

## 3.1.0.5799

- Bumped LinuxServer.io `prowlarr` to `3.1.0.5799` (auto-update).

## 3.0.2.5780

- Bumped LinuxServer.io `prowlarr` to `3.0.2.5780` (auto-update).

## 2.7.0.5723.2

- Tell Prowlarr the protocol the browser actually used. nginx was setting
  `X-Forwarded-Proto` to `$scheme` -- the scheme of Home Assistant's own hop
  to nginx, which is plain `http` -- and that overwrote the `https` Home
  Assistant had already put in the header. Prowlarr therefore built every
  absolute URL it hands out on the wrong protocol: redirects, SignalR
  negotiation and API self-links alike. The forwarded value is now used when
  the request came through Ingress, where Supervisor is the one who set it.
  On direct port access the connection scheme still wins, so a value invented
  by a client on the LAN is ignored exactly as it was before.

## 2.7.0.5723.1

- Fix a blank Ingress panel whenever Prowlarr asks for a login. ASP.NET Core's
  cookie authentication builds its login redirect with `BuildRedirectUri`,
  which absolutises the target against `Request.Scheme` and `Request.Host` --
  and the `Host` this add-on forwards upstream is Home Assistant's own
  external hostname, because Supervisor copies the browser's `Host` header
  straight through to the add-on. nginx's `proxy_redirect` matches a
  `Location` prefix literally, so the root-relative rule could never fire on
  `http://<ha-host>/login?returnUrl=%2F`: the browser was sent out of the
  Ingress path to Home Assistant's own `/login`, which does not exist.
  `/initialize.json` was redirected the same way, so the React shell never
  bootstrapped and the panel came up blank rather than showing a login form.
  nginx now rewrites redirects that point back at this add-on too, while a
  `Location` naming any other host still passes through untouched.

## 2.7.0.5723

- Bumped LinuxServer.io `prowlarr` to `2.7.0.5723` (auto-update).

## 2.6.5.5623

- Bumped LinuxServer.io `prowlarr` to `2.6.5.5623` (auto-update).

## 2.5.2.5491.6

- Actually apply the `PUID`/`PGID` options. The previous release added an s6
  oneshot for this, which could never have worked: `S6_KEEP_ENV=1` makes
  s6's `with-contenv` skip its envdir and pass the inherited process
  environment straight through, so nothing started under s6 can change what
  `init-adduser` reads. The options are now read by an entrypoint wrapper
  that runs before `/init`. The image still defaults both to 0.

## 2.5.2.5491.5

- Make the `PUID`/`PGID` options actually do something. They were declared in
  the schema and written to `options.json`, but no script or Dockerfile ever
  read them, so the container kept the LinuxServer default uid 911 whatever was
  configured. The image now defaults `PUID`/`PGID` to 0, and a new
  `init-ha-puid` oneshot ordered ahead of LinuxServer's `init-adduser` applies
  whatever the options hold. Both the wiring and the oneshot fall back to that
  default rather than blocking start-up.

## 2.5.2.5491.4

- Fix Radarr/Sonarr/Lidarr failing to grab any release with
  `Connection refused (127.0.0.1:9697)`. nginx never set an upstream `Host`
  header, so Prowlarr saw nginx's default `$proxy_host` — its own internal
  port — and built the `downloadUrl` of every search result from it. The peer
  then tried to fetch that URL inside its *own* container, where nothing
  listens on 9697. Indexer settings were correct all along and search kept
  working, which made this look like a download-client fault. Ingress was
  never affected, because Supervisor sets `X-Forwarded-Host`.

## 2.5.2.5491.3

- Fix the initialize.json rewrite actually matching: *arr pretty-prints that
  response, so the real bytes are `"urlBase": ""` with a space after the
  colon and the previous compact-form filter never fired.

## 2.5.2.5491.2

- Fix HA Ingress blank page, part two: the entry bundle overwrites
  `window.<App>` with `initialize.json` and takes the webpack public path
  from there, so rewriting the HTML alone left `urlBase` empty again and
  the lazy chunks still 404ed. nginx now prefixes `urlBase` and `apiRoot`
  in that response too.

## 2.5.2.5491.1

- Fix HA Ingress: the web UI rendered a blank page in the sidebar. The app
  served root-relative asset paths (`/index-*.js`, `/Content/...`) and
  `urlBase: ''`, so the browser requested them from Home Assistant itself
  instead of the add-on and got 404s. nginx now prefixes them with the
  per-request ingress path. Direct port access is unchanged.

## 2.5.2.5491

- Bumped LinuxServer.io `prowlarr` to `2.5.2.5491` (auto-update).

## 2.4.0.5397

- Bumped LinuxServer.io `prowlarr` to `2.4.0.5397` (auto-update).

## 2.3.5.5327

- Bumped LinuxServer.io `prowlarr` to `2.3.5.5327` (auto-update).
