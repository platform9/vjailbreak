---
title: "User Credential Management"
description: "A guide on how to manage user credentials using the vJailbreak CLI."
---

## Overview

Use `vjbctl` to manage user credentials: list, create and delete users, change passwords, and refresh credentials.

:::note
Signing in to the UI with the default `admin` / `password` forces you to set a new password first.
:::

## Assumptions

Before you start, ensure the following prerequisites are fulfilled:

- vJailbreak is installed and configured properly.

## Command Reference

The following commands are available for user credential management:

```bash
# List users
vjbctl user list

# Create a new user
vjbctl user create <username>

# Delete a user
vjbctl user delete <username>

# Change a user's password
vjbctl user change-password <username>

# Refresh user credentials
vjbctl user refresh
```

:::tip
Append `--no-restart` to `vjbctl user` subcommands (e.g., `create`, `delete`, `change-password`) to defer applying changes. Then run `vjbctl user refresh` once to apply all pending changes for better efficiency.
:::

## Usage

:::note
`vjbctl user create`, `delete` and `change-password` restart the vJailbreak UI automatically, so the change takes effect once the UI has restarted. If you used `--no-restart`, run `vjbctl user refresh` to apply the pending changes.
:::

### List users

```bash
vjbctl user list
```

### Create a user

Create a user. You are prompted for the password, which must be at least 8 characters:

```bash
vjbctl user create <username>
```

### Delete a user

Delete a user and remove their credentials from the system:

```bash
vjbctl user delete <username>
```

### Change a user's password

Change the password for an existing user:

```bash
vjbctl user change-password <username>
```

You are prompted for the current password, then the new password. Passwords must be at least 8 characters.

### Batch multiple changes efficiently

To avoid a UI restart after every change, you can batch multiple operations using `--no-restart` and then apply them all at once with a single refresh:

```bash
# Defer applying changes while making multiple updates
vjbctl user create <username> --no-restart
vjbctl user change-password <username> --no-restart
vjbctl user delete <username> --no-restart

# Apply all pending changes
vjbctl user refresh
```

### Refresh user credentials

Restart the vJailbreak UI so that it loads the current users and passwords:

```bash
vjbctl user refresh
```

## Examples

The following sequence demonstrates a typical workflow for updating user credentials:

```bash
# Inspect existing users
vjbctl user list

# Create a new user
vjbctl user create john.doe

# Update password for a specific user
vjbctl user change-password jane.doe

# Remove a deprovisioned user
vjbctl user delete temp.user
```
