# Upgrade and Rollback

## Back Up First

Save both the app folder and app configuration.

### Standard Nextcloud

```bash
sudo -u www-data php occ config:app:get domain_login_branding branding_config \
  > domain-login-branding-config.json
cp -a custom_apps/domain_login_branding domain_login_branding-backup
```

### Nextcloud AIO

```bash
docker exec --user www-data nextcloud-aio-nextcloud \
  php occ config:app:get domain_login_branding branding_config \
  > domain-login-branding-config.json

docker cp \
  nextcloud-aio-nextcloud:/var/www/html/custom_apps/domain_login_branding \
  ./domain_login_branding-backup
```

## Upgrade Procedure

1. Replace the app files.
2. Restore `www-data` ownership.
3. Run `occ status`.
4. If `needsDbUpgrade` is true, schedule a maintenance window and run `occ upgrade`.
5. Ensure maintenance mode is off.
6. Test both branded and native login domains.

```bash
sudo -u www-data php occ upgrade --no-interaction
sudo -u www-data php occ maintenance:mode --off
sudo -u www-data php occ status
```

`occ upgrade` checks the entire Nextcloud installation and may disable incompatible apps. Always review its output.

## Emergency Recovery

Disable the plugin to restore native login rendering:

```bash
sudo -u www-data php occ app:disable domain_login_branding
```

AIO:

```bash
docker exec --user www-data nextcloud-aio-nextcloud \
  php occ app:disable domain_login_branding
```

Then restore the backed-up app directory and configuration if required.
