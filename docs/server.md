# Engine on the server

The real engine (ipatool + storeagent emulator) needs JIT. On iOS, JIT only
turns on with the device connected to Xcode (`CS_DEBUGGED`) or with an on-device
activator that the system exposes as a VPN. To run without a cable and without a VPN, the engine leaves the
phone: an HTTP service runs ipatool on a common server (Linux or macOS, where
Unicorn runs natively, without the iOS W^X restrictions) and the app becomes a thin
client that talks HTTPS with it.

Trade-off: the Apple ID e-mail, password and 2FA code travel to the server.
Use only a server of your own, over HTTPS, with `IPA_SERVER_TOKEN` set.

## API

All `POST` routes receive and return JSON and require `Authorization: Bearer
<token>` when `IPA_SERVER_TOKEN` is set. Errors come as
`{"error":{"code","message"}}` with the same codes as the embedded bridge
(`code_required`, `license_required`, `token_expired`, `not_found`, `cancelled`,
`other`).

- `GET /health` → `{"ok":true}`.
- `POST /v1/login` ← `{email,password,code,macAddress}` → `{account}`. The `account`
  is ipatool's opaque credential; the app keeps it in the vault and sends it again as
  `credential` in the other calls.
- `POST /v1/versions` ← `{credential,macAddress,appID,bundleID}` →
  `{versions,latest}`.
- `POST /v1/version` ← `{...,versionID}` → `{displayVersion,releaseDate}`.
- `POST /v1/download` ← `{credential,macAddress,appID,bundleID,versionID}` → body
  `application/octet-stream` with the `.ipa` already signed (`ReplicateSinf`), size in
  `Content-Length` and version in `X-IPA-Version`. The server buys the license
  by itself when it is missing and downloads to a temporary directory that it deletes at the end.

The `macAddress` is the app's device identity (`DeviceIdentity`); send the same
value in the login and in the following calls so ipatool keeps the same binding.

## Configuration

- `IPA_SERVER_ADDRESS` — listen address (default `:8080`).
- `IPA_SERVER_TOKEN` — token required in `Authorization`. Without it the server **does not
  start** (fail-closed); for a local test without a token, set
  `IPA_SERVER_ALLOW_NO_AUTH=1`.
- `IPA_SERVER_CACHE` — directory for the SAP assets (storeagent) and the temporary
  downloads. Default: `UserCacheDir/ipa-server`.

The server keeps the ipatool session alive per account (keyed by the DSID) to
reuse the login cookies in the following calls; sessions expire after 30 min of
idleness and the cache is limited to 64 accounts. It shuts down gracefully on
`SIGINT`/`SIGTERM` (up to 20 s), has read timeouts and limits the request
body to 1 MiB. Build with a current Go: `govulncheck` points to CVEs in the
standard library (`net/http`) fixed as of `go1.26.6`, which the
`golang:1.26-bookworm` image of the `Dockerfile` already includes.

## Build and deploy

Local binary:

```bash
scripts/server.sh
IPA_SERVER_TOKEN=... engine/build/ipa-server
```

Container image (clones ipatool at the fixed commit, does not depend on the local
`.ipatool`; runs as a non-root user, with `HEALTHCHECK` and a volume for the cache):

```bash
scripts/server.sh --docker
docker run -p 8080:8080 -e IPA_SERVER_TOKEN=... -v ipa-cache:/var/lib/ipa-server ipa-server
```

Or with Compose (automatic restart and persistent volume on the VPS):

```bash
IPA_SERVER_TOKEN=... docker compose up -d --build
```

Expose it over HTTPS (reverse proxy or tunnel). To serve from home without a VPN on the
phone, a public tunnel (e.g. Cloudflare Tunnel) gives an HTTPS URL without opening
ports.
