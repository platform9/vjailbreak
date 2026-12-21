---
title: Upgrade vJailbreak
description: How to upgrade vJailbreak to a later version
---

vJailbreak supports in-place upgrades from one version to a later one, starting from v0.4.0 as the base.

How an upgrade works depends on the version you upgrade **from**, because the upgrade is driven by the appliance you are running:

| Upgrading from | Flow | What happens to your data |
| --- | --- | --- |
| v0.6.1 (to v0.7.0) | [Upgrade from v0.6.1](#upgrade-from-v061) | A mandatory cleanup deletes all custom resources, and the settings are reset to the new release's defaults |
| v0.7.0 or later | [Upgrade from v0.7.0 or later](#upgrade-from-v070-or-later) | Credentials, mappings, plans, templates, agents, migration history and changed settings are kept |

Both flows start the same way: when a newer version is available, the **Upgrade Available** button appears at the bottom left of the navigation sidebar. Click it to open the **Upgrade vJailbreak** dialog.

![Check for Updates](../../../../../public/images/upgrade_available.png)

The button is disabled while migrations are in progress, with the tooltip "Migrations are in progress, can't upgrade".

## Upgrade from v0.6.1

The supported upgrade path to v0.7.0 is from v0.6.1. If your appliance runs an older release, upgrade it to v0.6.1 first, or install v0.7.0 fresh. An older release loses the same data in this upgrade as v0.6.1 does, so a fresh v0.7.0 install gives the same result.

This upgrade is run by the upgrade code of the version you are upgrading from, so it still removes the existing custom resources before upgrading.

### Before you start

- Finish or delete every migration. In v0.6.1 and earlier, the **Upgrade Available** button stays disabled until every migration is **Succeeded**, **Failed** or **ValidationFailed**. This includes finished **Data only (no VM creation)** migrations, which you must delete before you can upgrade.
- Note your credentials, mappings, migration plans, templates and agents. The cleanup deletes them, and you re-create them after the upgrade.
- Note any settings you changed in **Global Settings**. The upgrade replaces the settings with the new release's defaults.

### 1. Run the pre-upgrade cleanup

The pre-upgrade checklist includes:
- Delete MigrationPlans
- Delete RollingMigrationPlans
- Scale down Agents
- Delete VMware credentials
- Delete PCD credentials
- Delete Custom Resources

Click **Cleanup**. A **Clean up before upgrade?** confirmation dialog opens, because the cleanup deletes all custom resources in the appliance and cannot be undone. Click **Yes, clean up**. Wait for every item to show a green checkmark and the "Cleanup completed successfully" message. If the cleanup has already run, the button reads **Re-run Cleanup**.

![Pre-Upgrade Cleanup](../../../../../public/images/cleaning_up_resources.png)
![Cleanup completed successfully](../../../../../public/images/cleaned_up_sucessfully.png)

### 2. Select the version and upgrade

Click the **Select a version...** dropdown and choose the target version. Then click **Upgrade**.

![Select Version](../../../../../public/images/upgrade_modal.png)

![Initiate Upgrade](../../../../../public/images/upgrade_in_progress.png)

### 3. Wait for completion

You see an "Upgrading" spinner and the warning **Processing. Please do not close or refresh this page.** When the upgrade completes, the dialog holds for 3 seconds and then refreshes the page.

![Wait for Completion](../../../../../public/images/upgrade_completed.png)

:::caution
Near the end of an upgrade from v0.6.1, the dialog may show "Failed to fetch upgrade progress". The upgrade keeps running. Wait a few minutes, refresh the page and log in again.
:::

### 4. After the upgrade to v0.7.0

- **Log in again and set a new password.** If you log in with a user that still has the default password `password`, such as `admin`, v0.7.0 opens a **Set a new password** page. The new password must be at least 8 characters, must not contain `:` or line breaks, and must not be the default password or the username.
- **Check Global Settings.** The settings were reset to the v0.7.0 defaults; re-apply any values you had changed.
- **Re-create your resources.** Add your VMware and PCD credentials again, then your mappings, plans, templates and agents.
- **SSH access is unchanged.** An appliance upgraded from v0.6.1 keeps its existing `ubuntu` password login. Key-based SSH is set up only on a fresh v0.7.0 install, so on an upgraded appliance the **SSH Access** tab in Global Settings shows "The SSH key is not available yet. The appliance is still finishing setup; please wait a few minutes and retry." Waiting does not help here: no key is created on an upgraded appliance.

## Upgrade from v0.7.0 or later

From v0.7.0, upgrades keep your data. There is no cleanup step. The release you upgrade to runs its own upgrade, checks its container images before it changes anything, and rolls back automatically if the new version does not start.

### What is kept

- VMware and PCD credentials, network and storage mappings, migration plans, templates, agents and the migration history.
- Settings you changed in **Global Settings**. A setting still at the old release's default takes the new release's default.

Before upgrading, vJailbreak also saves a copy of all its resources to `/var/lib/vjailbreak/backups/<backup-id>/` on the appliance, keeping the newest 3 copies. The copy contains no passwords or other credentials.

### Before you start

Finish, cancel or delete every migration and cluster conversion that has not finished. This includes migrations that have not started yet, migrations waiting for cutover, and paused cluster conversions. Finished **Data only (no VM creation)** migrations do not block the upgrade.

While a migration is unfinished, the **Upgrade Available** button stays disabled with the tooltip "Migrations are in progress, can't upgrade". If a migration is stuck and will never finish, delete it.

If a cluster conversion is unfinished, the upgrade is refused with a message like:

```
upgrade blocked: finish or cancel these first: ClusterMigration cluster-a: Paused (one that is stuck for good can be annotated vjailbreak.k8s.pf9.io/ignore-for-upgrade=true to let the upgrade go ahead)
```

If a cluster conversion is stuck and will never finish, you can let the upgrade go ahead by annotating it, as the message says:

```bash
kubectl -n migration-system annotate clustermigration <name> vjailbreak.k8s.pf9.io/ignore-for-upgrade=true
```

A release can also require a stop-over. If your version is too old to upgrade straight to it, the upgrade stops before changing anything, with "Upgrade failed at \"Pre-upgrade checks failed\": upgrade blocked: <installed-version> cannot upgrade straight to this release; upgrade to <version> first". Upgrade to the named version first.

### 1. Select the version and upgrade

In the **Upgrade vJailbreak** dialog, click the **Select a version...** dropdown, choose the target version and click **Upgrade**.

### 2. Wait for completion

The dialog shows the progress and the warning **Processing. Please do not close or refresh this page.** When the upgrade completes, the dialog holds for 3 seconds and then opens the **Migrations** page.

While the appliance's services restart, the dialog may show "Lost contact with the upgrade while services restart. Still trying; the upgrade keeps running, and refreshing this page is safe." Wait; the dialog reconnects by itself.

While the vAssessment component restarts, `https://<vjailbreak-ip>/vassessment/` shows a "vAssessment is starting" page that refreshes itself every 30 seconds.

### If the upgrade fails

The dialog shows where the upgrade stopped and why, and stays open until you click **Close**. While a failed upgrade is being undone, it shows "Upgrade failed: <reason>. Rolling back to the previous version...". The final message is one of these:

- `Upgrade failed at "<step>": <reason>`: the upgrade stopped before changing anything, so there was nothing to roll back. Fix the reason and upgrade again.
- `Upgrade failed at "<step>" and was rolled back to the previous version: <reason>`: the appliance is back on the version it was running. Fix the reason and upgrade again.
- `Upgrade failed at "<step>" and the rollback also failed: <reason>. Download a debug bundle and contact support.`

:::tip[Recommendation]
After an upgrade, do a **hard refresh** of your browser before using the UI.
:::

## Check for updates before the scheduled interval

If you do not want to wait for the next scheduled check, you can manually trigger the `vjailbreak-version-checker` CronJob to detect whether a newer version is available.

Temporarily modify the schedule to trigger it. Example (run after 5 minutes):
```yaml
# Change the schedule line in the cronjob to:
schedule: "*/5 * * * *"
```

After the CronJob runs, a new pod is created. Check the pod logs to verify whether an upgrade is available:
```bash
kubectl get pods -n migration-system
kubectl logs <cronjob-pod-name> -n migration-system
```

If a newer version is available, the logs indicate it.

![Trigger CronJob](../../../../../public/images/cronjob-logs-available.png)
