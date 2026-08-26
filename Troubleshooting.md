# Troubleshooting

## Settings Page Is Missing

Check that the app is enabled:

```bash
sudo -u www-data php occ app:list | grep domain_login_branding
```

Confirm the app directory is named exactly `domain_login_branding` and owned by the Nextcloud web-server user.

## Branding Appears on the Wrong Domain

1. Confirm each `trusted_domains` entry.
2. Open Domain Login Branding settings.
3. Disable every domain that should remain native.
4. Save and retest in a private browser window.

The smoke test can verify isolation:

```bash
bash tests/run-smoke.sh
```

## Branding Does Not Appear

- Confirm the selected hostname is enabled.
- Use the exact hostname without protocol or path.
- Clear browser cache or test in a private window.
- Confirm the login page loads a URL beginning with `/apps/domain_login_branding/stylesheet/`.
- Check asset URLs return HTTP 200.

## Login Form Is Missing or Misaligned

- Remove custom CSS temporarily.
- Select a built-in palette and save.
- Confirm your Nextcloud version is supported.
- Check browser console errors.
- Restore the previous app backup if the issue started after an upgrade.

## Maintenance Mode or HTTP 503

```bash
sudo -u www-data php occ maintenance:mode --off
sudo -u www-data php occ status
```

AIO:

```bash
docker exec --user www-data nextcloud-aio-nextcloud php occ maintenance:mode --off
docker exec --user www-data nextcloud-aio-nextcloud php occ status
```

## Support Request

Include Nextcloud version, app version, installation type, affected hostname, browser version, screenshots, and redacted log errors.

- Email: [Maalig@pmpksamy.com](mailto:Maalig@pmpksamy.com)
- Website: [https://pmpksamy.com/](https://pmpksamy.com/)
- Issues: [GitHub Issues](https://github.com/iampmpksamy/NextCloud_Domain_Login_Branding/issues)
