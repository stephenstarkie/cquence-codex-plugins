# Finance Tools for Codex

Read connected bank accounts, cached balances, transaction history and consent
status through your own Endute account. All six MCP tools are read-only.

The plugin runs on Apple silicon macOS, includes its .NET runtime, and reads the
API key from the signed-in Mac user's Keychain. It contains no banking data or
API key. Endute account coverage, subscriptions and bank consent remain managed
in Endute. Personal and company accounts must be kept distinct in analysis.

## Install

Add the CQuence marketplace in Terminal:

```sh
codex plugin marketplace add stephenstarkie/cquence-codex-plugins --ref main
```

Restart the desktop app, choose the **cquence-codex-plugins** marketplace in
Plugins, and install **Finance Tools**. Do not run the earlier local Finance Tools
plugin alongside the marketplace version.

## Connect your own Endute account

Ask Codex to **connect Finance Tools to Endute**. The plugin opens Endute in
your browser and a native hidden-entry dialog for your API key. Create a key
in your own Endute account and paste it into that dialog. The plugin verifies
read access and saves it in your Mac's Keychain. It never asks you to send the
key through chat. Cancelling or a failed verification preserves the existing
saved credential. Endute's API uses keys and does not offer OAuth.

`finance_connection_status` checks local credential configuration, without
contacting Endute. `finance_disconnect` offers a native confirmation to remove
the local key; it does not revoke the key at Endute or change bank consent or
billing. The plugin can start and offer these tools before you are connected.

### Optional manual Keychain setup

Create an API key at https://connect.endute.com/ and save it using the prompt:

```sh
/usr/bin/security add-generic-password -s FinanceTools.Endute -a endute-api-key -T "" -w
```

Paste the API key only at the password prompt. Do not paste it into chat or
include it in Codex configuration. If this Keychain item already exists, reuse
it or update its password in Keychain Access. macOS may ask you to allow access
when the server starts. An explicit `ENDUTE_API_KEY` overrides Keychain for
development and automated tests; it is not needed for normal installation.

Each Mac uses its own Keychain and its own Endute account. Installing the plugin
does not share the publisher's accounts, key, subscriptions or bank consents.

## Use

Ask: "Use Finance Tools to list my connected accounts and check their balances
and data freshness." Balances are cached and include a bank fetch timestamp.
Transaction results are paginated; pending records are separate snapshots.
