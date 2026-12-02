# App Auto-Patch Configuration Helper

Downloads of **App Auto-Patch Configuration Helper**, a Mac app for admins that builds the
configuration profile for [App Auto-Patch](https://appautopatch.app). Answer one question per
step, or go straight to every setting App Auto-Patch reads; it ends with a summary of what your
users will see, the profiles to deploy, and an optional upload to Jamf Pro.

This repository holds the releases only. Read more on the
[Configuration Helper page](https://appautopatch.app/configuration-helper/).

## Download

Get the [latest release](../../releases/latest):

- `AAPConfigurationHelper-<version>.pkg` installs **App Auto-Patch Configuration Helper** in
  `/Applications`.
- `AAPConfigurationHelper-<version>.zip` holds the same app, to drag to Applications yourself.

Both are signed with a Developer ID and notarized by Apple. Requires macOS 14 or later, on Apple
Silicon or Intel.

To check a download, put it next to the release's `SHA256SUMS` and run:

```bash
shasum -a 256 -c SHA256SUMS
```

Each release also has a `latest.json` describing it, which the website reads.

## Jamf permissions

The helper uploads to Jamf in two ways, and each has its own sign-in.

### Configuration profiles (Jamf Pro API)

In Jamf Pro, create an API client under *Settings › API Roles and Clients* with a role that has
these privileges, or use a user account that has them:

- Read macOS Configuration Profiles
- Create macOS Configuration Profiles
- Update macOS Configuration Profiles
- Read Categories

Enter the server, the sign-in method and the client ID or username in the helper's *Settings ›
Jamf Pro*. The client secret or password is kept in your login keychain, never in a project file.

### Blueprints (Jamf Platform API)

Blueprints need Jamf Pro 11.15 or later in Jamf Cloud, with Jamf Account. Create an integration
in Jamf Account under *Integrations*, scoped to a Platform environment, with these permissions:

- Blueprints: Create, Read, Update, Deploy (`blueprints:create`, `blueprints:read`,
  `blueprints:update`, `blueprints:deploy`)
- Device groups: Read (`device-groups:read`)

Enter its region (`us`, `eu` or `apac`), environment ID, client ID and client secret in the
helper's *Settings › Jamf Platform*. To copy the environment ID, click the environment in the
integration's details. An integration expires six months after it's created.

## License

[MIT](LICENSE).
