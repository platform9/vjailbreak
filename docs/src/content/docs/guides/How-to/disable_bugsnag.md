---
title: Disable Bugsnag for vJailbreak version < v0.7.0
description: Turn off Bugsnag on an existing vJailbreak appliance, and remove its console noise, by clearing the key in the analytics-keys secret
---

Releases older than v0.7.0 ship the UI with a Bugsnag API key and report browser errors to Bugsnag. Release v0.7.0 and later force the key to empty, so nothing is reported. An appliance that was deployed earlier and not upgraded to v0.7.0 or later keeps reporting to Bugsnag until you clear the key manually.

Clearing the Bugsnag API key is the way to disable it, and it is safe. The UI skips Bugsnag at start-up when the key is empty, and all other features keep working.

## Who needs this

- Appliances running a release older than v0.7.0.
- Appliances upgraded to v0.7.0 or later need no action: the new UI ignores the key even if the secret still holds one. Clearing the secret is still recommended, so the stale key is not left on the appliance.

## Steps

1. SSH to the vJailbreak appliance.
2. Check the current value (a non-empty result means Bugsnag is enabled):

   ```bash
   kubectl -n migration-system get secret analytics-keys -o jsonpath='{.data.bugsnag-api-key}'
   ```

3. Clear the key:

   ```bash
   kubectl -n migration-system patch secret analytics-keys \
     --type merge -p '{"data":{"bugsnag-api-key":""}}'
   ```

4. Reload the UI in the browser (hard refresh, Ctrl+Shift+R). The UI reads the secret on page load, so no pod restart is needed.

## Verify

1. Run the check from step 2 again. The output must be empty.
2. Open the browser developer console on the vJailbreak UI. The message `Bugsnag initialized` must not appear.
3. In the **Network** tab, no requests go to `*.bugsnag.com`.

## Roll back

Bugsnag cannot be re-enabled on a release that forces the key empty. On an older release, restore the original value from your build or support contact and patch it back with the same command.
