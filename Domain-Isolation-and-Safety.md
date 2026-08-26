# Domain Isolation and Safety

The app is designed to avoid accidental global branding.

## Matching Rules

- A hostname must exist in Nextcloud `trusted_domains`.
- Branding applies only to an explicitly enabled exact hostname.
- Wildcards are rejected.
- Protocols, paths, query strings, spaces, and malformed domains are rejected.
- A disabled or missing entry receives no plugin stylesheet.

## Example

With these trusted domains:

- `globalconnect.6dainas.cloud`
- `globalconnect.vrjcrown.com`

If only `globalconnect.vrjcrown.com` is enabled:

- `globalconnect.vrjcrown.com/login` receives VRJ Crown branding.
- `globalconnect.6dainas.cloud/login` stays on the native Nextcloud login.

## Safe Asset References

Asset fields accept:

- Public paths beginning with `/`, such as `/custom_apps/domain_login_branding/img/logo.png`.
- Valid HTTPS URLs.

Unsafe characters, non-HTTPS remote URLs, and excessively long references are rejected.

## Additional CSS

Custom CSS is domain-specific and limited to 10,000 characters. Test it in a private window before production use.

## Reporting Security Concerns

Email [Maalig@pmpksamy.com](mailto:Maalig@pmpksamy.com). Do not publish credentials, cookies, request tokens, private keys, or complete production configuration files.
