# Cloudflare Access login (optional)

Local deployments still use the existing local login by default. To deploy behind
Cloudflare Access, create a self-hosted Access app for the exact site hostname
and allow only your intended users. Keep the origin private (for example, a
loopback listener behind Cloudflare Tunnel). Set these variables in the server's
environment; do not commit deployment-specific configuration:

    LIFE_AUTH_MODE=cloudflare
    LIFE_CF_ISSUER=https://your-team.cloudflareaccess.com
    LIFE_CF_AUD=<64-character application audience tag>
    LIFE_CF_OWNER_EMAIL=owner@example.com
    LIFE_CF_VIEWER_EMAILS=viewer@example.com
    APP_ORIGIN=https://your-dashboard.example.com

The origin verifies the signed Cloudflare assertion on every authenticated API
request. It does not trust plain email headers or accept the local session cookie
in Cloudflare mode. The owner can edit the dashboard. Viewers see the same
dashboard data, but cannot write or download the full data export. This mode is
not multi-tenant. Browser-based setup of the AI provider secret is limited to
local mode; configure any provider credentials on the server.

Use the same Access app for the entire hostname (including /api). The reverse
proxy must forward Cf-Access-Jwt-Assertion and may not cache authenticated
responses. Logout uses Cloudflare Access. Leave LIFE_AUTH_MODE unset for the
existing local login; set it only after the Access and origin settings are ready.

See Cloudflare's [JWT validation guide](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)
for the issuer and audience settings. Run the verifier tests from this directory
with Node.js 22.18 or newer: node --test tests/cloudflare-access.test.ts.

To manage viewers in a central roster, set LIFE_CF_VIEWER_CHECK_URL to its HTTPS
authorization endpoint. The dashboard verifies the Access JWT locally before
sending it to this endpoint in a JSON POST body with the key "token". Only a 204
response permits a viewer request; errors and redirects deny access. The
endpoint must independently verify the signature and exact dashboard audience.
With this setting, the roster replaces the static viewer email list. Owner
access still requires a valid dashboard JWT and does not depend on the roster.
