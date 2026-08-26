# Installation

## Requirements

- Nextcloud 33.
- Nextcloud administrator access.
- Shell or Docker access.
- HTTPS production hostname already routed to Nextcloud.
- Hostname present in Nextcloud `trusted_domains`.

The app directory must be named exactly `domain_login_branding`.

## Standard Nextcloud

```bash
cd /var/www/nextcloud/custom_apps
git clone https://github.com/iampmpksamy/NextCloud_Domain_Login_Branding.git domain_login_branding
cd /var/www/nextcloud
chown -R www-data:www-data custom_apps/domain_login_branding
sudo -u www-data php occ app:enable domain_login_branding
sudo -u www-data php occ status
```

Adjust paths and the web-server account for your operating system.

## Nextcloud AIO

Run on the Docker host:

```bash
git clone https://github.com/iampmpksamy/NextCloud_Domain_Login_Branding.git domain_login_branding

docker cp \
  domain_login_branding \
  nextcloud-aio-nextcloud:/var/www/html/custom_apps/domain_login_branding

docker exec nextcloud-aio-nextcloud \
  chown -R www-data:www-data /var/www/html/custom_apps/domain_login_branding

docker exec --user www-data nextcloud-aio-nextcloud \
  php occ app:enable domain_login_branding

docker exec --user www-data nextcloud-aio-nextcloud php occ status
```

A first installation normally requires no container restart.

## Add a Trusted Domain

Inspect the current list:

```bash
sudo -u www-data php occ config:system:get trusted_domains
```

AIO:

```bash
docker exec --user www-data nextcloud-aio-nextcloud \
  php occ config:system:get trusted_domains
```

Use the next unused index when adding a hostname:

```bash
sudo -u www-data php occ config:system:set trusted_domains 2 \
  --value="cloud.example.com"
```

Do not overwrite an existing index. DNS, reverse proxy, and TLS must also be configured for the hostname.

## Next Step

Continue to [Configuration](Configuration).

For help: [Maalig@pmpksamy.com](mailto:Maalig@pmpksamy.com) or [pmpksamy.com](https://pmpksamy.com/).
