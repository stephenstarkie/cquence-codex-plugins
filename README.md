# Apple Tools for Codex

Apple Tools is a CQuence Robotics plugin that lets Codex work with Mail, Messages, Notes, Contacts, Calendar, Reminders and Photos on your Mac. Ask in ordinary language to find information, prepare a draft, add a reminder or update a simple note. Changes use previews and confirmation.

The plugin contains two signed and notarized Mac apps. They use Apple Events and native Apple frameworks to work with the accounts already signed in on that Mac. You do not need a source checkout, a separate .NET installation or shared Apple credentials.

Version **0.1.5** provides **59 tools**: 38 in the Apple Events server and 21 in the Frameworks server.

## Install

You need an **Apple silicon Mac (M1 or later), macOS 14 or later**, and a current Codex desktop installation. These instructions use Codex in the ChatGPT Mac app.

1. Open Terminal and add this marketplace:

   ```sh
   "/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex" plugin marketplace add stephenstarkie/cquence-codex-plugins --ref main
   ```

   If `codex` is already on your PATH, you can use `codex` in place of the quoted application path. If the app is installed somewhere else, adjust that path.

2. Restart the ChatGPT app. Open **Plugins**, choose the **cquence-codex-plugins** marketplace, and install **Apple Tools**. Check that the installed version is **0.1.5** or later.
3. Start a new Codex chat on this Mac. Grant the macOS permissions for the apps you want to use when prompted.

This repository is public. Downloading the plugin does not require a GitHub account or token. The plugin supplies its two MCP servers; you do not need to add their executable paths to `config.toml` or install a separate `.pkg`.

## Start using it

Start with a read-only request:

> Using Apple Tools, check Notes access and list my Notes accounts and folders. Do not change anything.

Then ask for the task you want. For example:

- “Show my appointments for tomorrow.”
- “Find photos taken last weekend and show a preview of the one I select.”
- “Find the reminder lists on this Mac and show the outstanding items in Shopping.”
- “Find the note called Weekly plan in Recipes.”
- “Create a note called Weekly plan in Recipes with this text. Show me the preview before saving it.”
- “Add Buy milk to my Shopping reminders.”
- “Find emails from this sender in my Inbox and prepare an unsent reply for me to review.”

Codex should discover the relevant account, folder, list or recipient before acting. Review the destination and content in each write preview and approve the exact change. If a result is reported as unverified or timed out, inspect the authoritative app before trying again: the operation may already have completed.

## What it can do

| App | Supported operations |
| --- | --- |
| Mail | Discover accounts and mailboxes, read and search messages, inspect or save attachments, prepare unsent drafts, and perform reviewed filing moves. Mail drafts are not sent by these tools. |
| Messages | Discover accounts and existing groups, verify recipients, and send reviewed text or attachments. A send request is not a delivery receipt. |
| Notes | Discover accounts and folders, read notes, create folders and notes, append or replace simple note text. |
| Contacts | Search contacts, discover accounts, and create or update reviewed contact details. |
| Calendar | List calendars and events, and create or update reviewed events. |
| Reminders | List lists and reminders, read individual reminders, create or update reminders, and set completion explicitly. |
| Photos | Search still photos by capture date, show small previews, and export a reviewed original file into an existing folder. |

Notes text editing supports simple notes. Locked notes, checklists, tables, attachments and rich formatting are not rewritten by these tools. Use Notes itself for those edits. Shared note or folder changes require acknowledgement that collaborators will see them. A locally verified save does not prove that iCloud has finished syncing.

Photos access is requested explicitly. Searches exclude hidden photos and use bounded date ranges. Downloads from iCloud are opt-in. Original-file exports require a preview and confirmation, never overwrite, and may contain private metadata. These tools do not edit the Photos library or upload files.

## Move from the old individual MCP servers

Install and check the plugin first. Then quit the ChatGPT app and back up `~/.codex/config.toml`.

If present, remove the complete old `[mcp_servers.NAME]` configuration sections for:

```text
apple_notes
apple_contacts
apple_mail
apple_reminders
apple_calendar
apple_mail_draft
apple_tools_native
apple_tools_frameworks
```

Include any nested configuration belonging to those entries. Keep unrelated servers and plugins. Reopen the app and start a new chat so the plugin supplies the Apple tools without duplicate manual servers.

Check your regular workflows before retiring the old setup. This plugin provides the operations listed above; it does not promise every command exposed by older servers.

## Install on another Mac

Repeat the installation in that person's own Codex account and Mac session. They grant their own macOS permissions and use their own Apple accounts. Do not copy another person's Codex configuration or credentials.

Installing the plugin does not grant access to someone else's Notes folders, calendars or reminder lists. Share those through the appropriate Apple app first, and check that they appear in the recipient's app.

## Permissions and privacy

Mail, Messages and Notes use macOS Automation permission. Contacts, Calendar, Reminders and Photos have their own access permissions. If access is denied, check **System Settings > Privacy & Security** and the relevant app or Automation entry. Full Disk Access is not required.

The tools run on the Mac and return requested information to Codex. That information is then handled as part of the Codex conversation; this is not a claim that everything stays on the device. Reviewed sends and changes can also sync through the connected Apple accounts.

The release repository contains the apps, their runtime libraries, plugin configuration and shared instructions. It does not contain your Apple app data, Apple account credentials, signing private keys or the release publisher's GitHub token. The apps are compiled .NET software and can be inspected or decompiled.

## Update

Refresh the marketplace source:

```sh
"/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex" plugin marketplace upgrade cquence-codex-plugins
```

Reopen Plugins, apply the available Apple Tools update, and restart the app. Check the installed version and make a read-only request in a new chat. Publishing a new version to GitHub does not by itself prove that your running desktop has loaded it.

## Troubleshooting

- **`codex: command not found`:** use the full application path in the commands above.
- **Git asks for a GitHub username:** check that you are using `stephenstarkie/cquence-codex-plugins`, the public release repository.
- **The marketplace is not visible:** restart the desktop app and check the marketplace picker in Plugins.
- **Apple tools appear twice:** remove the old manual server entries after verifying the plugin works, then restart.
- **Codex cannot show the required confirmation form:** use a current desktop client that supports MCP confirmation forms. Writes are not performed without the required confirmation.

GitHub is the download source for this marketplace. Making the repository public does not automatically list or advertise the plugin in Codex's public directory.
