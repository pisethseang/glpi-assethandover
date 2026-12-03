# GLPI 12 Asset Handover & Return -- v1.2.1 history fix

This patch uses the user's deployed v1.2.0 plugin as its starting point.

## Problem

The `asset_history` endpoint returned valid event arrays but older handover and return records had `date_creation: null`. The form's history JavaScript called `localeCompare` and `substring` on that null value, so the UI reported `Could not load history.` despite HTTP 200.

## Patch

- Add a null-safe event date helper; prefer creation timestamp, otherwise handover/return date.
- Sort oldest to newest; use record ID to break same-date ties.
- Display an event's date even when creation timestamp is missing; avoid displaying an invented time.

## Installation (GLPI 12, UAT first)

1. Back up the existing `assethandover` folder and your GLPI database.
2. Replace the `assethandover` plugin files, retaining the folder name.
3. Restart the application container or clear OPcache, as appropriate.
4. Verify GLPI Setup > Plugins lists version 1.2.1. If GLPI requests a plugin update, follow its UI.
5. Open an existing handover/return form and check Asset History now shows events in chronological order.
6. Verify create, edit, return, print, CSV export, and permissions.

For a Docker container named `glpi` with a non-mounted plugin directory:

```sh
docker cp glpi:/var/www/html/plugins/assethandover ./assethandover-backup
unzip -q assethandover_GLPI12_v1.2.1_history_fix.zip -d ./assethandover-release
docker cp ./assethandover-release/assethandover/. glpi:/var/www/html/plugins/assethandover/
docker restart glpi
```

For bind-mounted plugin folders, update the host mount instead.

## Rollback

Restore your saved `assethandover` folder and restart the container. No data changes require rollback.

## Verification scope

All PHP files passed `php -l`. Node.js regression tests verified null-date sorting and fallback date rendering. This release has not been installed into a running GLPI instance by the builder.
