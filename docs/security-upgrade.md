# GoForge security hardening and application upgrades

This guide covers the hardening in `codex/security-hardening`. A new app from this
checkout receives the scaffold changes. An existing app owns its generated source
and needs the configuration and code updates below.

## Upgrade an existing application

1. Use Go 1.26.12 or a newer supported security patch. Update the application to
   the fixed GoForge runtime when it is published. Update `github.com/jackc/pgx/v5`
   to at least v5.13.0 and `golang.org/x/text` to at least v0.41.0. Run
   `go mod tidy`, check the resulting module files, and rebuild every deployed
   Go executable, including the server, worker, scheduler, and console.
2. Bind the HTTP origin to `127.0.0.1:8080` and set `APP_URL` to the browser-facing
   HTTPS origin. Terminate TLS at the proxy. A deployment that needs a listener
   on a private container network can set `APP_ALLOW_NON_LOOPBACK_BIND=true` and
   restrict access to the proxy. Use `sslmode=verify-full` and a trusted CA for
   remote PostgreSQL. Local Compose can keep its loopback connection.
3. Adopt the generated `auth.SessionCookie` policy. Production uses the Secure,
   host-only `__Host-goforge_session` cookie with path `/`. Local HTTP development
   uses `goforge_session`. Schedule a fresh sign-in for existing users when
   changing the production cookie name.
4. Update registration clients for a separate sign-in step. The JSON endpoint
   returns `202 Accepted` and the same message for both a newly created account
   and an existing address. The browser endpoint redirects both to `/login`.
   Registration leaves authentication to login. Public enrollment still allows
   indirect account inference through a subsequent sign-in. Applications that
   need stronger account privacy should verify email ownership before allowing
   a newly enrolled account to authenticate.
5. Bring over the generated auth route middleware, health controller, and
   database startup wrapper. Apply `Cache-Control: private, no-store` to custom
   authenticated JSON routes as well. If earlier startup logs contain a database
   credential, restrict access to those logs and rotate that credential.

The development proxy narrows historical wildcard addresses to loopback. For
deliberate remote development access, set `FORGE_DEV_ALLOW_REMOTE=true` and an
explicit browser-facing `APP_URL`. Put remote browser access behind a TLS proxy
or an authenticated tunnel. The development proxy checks the request authority
before serving the app or live reload.

## What changed and how to verify it

| Area | Behavior to preserve |
| --- | --- |
| Anonymous auth forms | Before PostgreSQL session work, enforce 30 requests per minute per source, 240 per minute per process, and at most four in flight per process. |
| Readiness | Share one two-second database and migration probe per process. Cache success or failure for five seconds. |
| Login limits | Keep the durable per-source budget. Scope the smaller account budget to the normalized account and trusted client source. A different source keeps its own budget. |
| Startup and authenticated responses | Report safe database error categories and mark sensitive JSON responses private and non-cacheable. |
| Redirects and session cookies | Validate local paths before normalization. Reject ambiguous incoming session cookies and invalid `__Host-` cookie scope in the fixed runtime. |
| Build staging | Keep application inputs available to `go:embed` during staging and remove the temporary copy on error and cancellation. |

Run `go test -race ./...`, `go vet ./...`, and `govulncheck ./...` in the framework
and in a new generated app. Exercise registration, login, recovery, token
revocation, owner-scoped access, and deployment settings with PostgreSQL. See the
[decision log](DECISIONS.md#d053--harden-new-applications-and-verify-the-supported-go-baseline)
and [scorecard](SCORECARD.md#security-hardening-branch--2026-12-09) for branch evidence.

## Runtime publication and scaffold adoption

To exercise the full hardening before publication, build Forge from the branch
and use `forge new --replace` with the checkout path. The no-replace scaffold
still resolves verified public runtime v0.23.0. Its application-owned changes
work with that version. The framework redirect and session changes need a
published runtime. Publish and verify that runtime first, then update the
scaffold module and checksums and repeat the no-replace qualification before
shipping the hardened CLI.
