# Privacy Policy: Recallr

Last updated: 2026-12-25

## Short version

Recallr does not send your data to its developer or to any third party. The chats it syncs are stored in your browser, on your device. There is no Recallr server and no analytics.

## What Recallr does

Recallr is a browser extension for claude.ai. It searches your synced chats that were updated in the last 30 days, and exports one chat at a time to Markdown or PDF. If your account has more than one organization, it syncs one of them.

A chat must be synced before you can search or export it.

## Requests it makes

Recallr only makes requests to claude.ai, using the session you are already signed in to. It reads three things:

- your organization list, to find the one to sync
- your chat list
- the messages in each chat it syncs

It sends nothing to any other site.

## What it stores in your browser

- **Chats**: chat ID, title, link, last updated date and the date it was synced.
- **Messages**: the text, whether you or Claude wrote it, and the date it was sent.
- **Search index**: built from your chat titles and message text.
- **Export count**: how many exports you made on the last day you exported, and that date.
- **Sync status**: the last sync time, whether sync is paused, and the last sync error.
- **Debug log**: the last 200 errors.

Recallr does not store attachments, tool output, or files and artifacts Claude made with tools. Some older artifacts are part of the message text, so those are stored with it.

If you delete a chat on Claude, the copy Recallr already saved stays in your browser.

## Search and export

Search runs in your browser. Your searches are not saved or sent anywhere.

Exports are made in your browser. Markdown files are saved to your device. PDFs go through your browser's print dialog.

## Debug log

Each entry has a time, an error code, the claude.ai address that failed and its status number. Organization and chat IDs are replaced with [org] and [chat]. The log never includes chat titles or message text. It leaves your browser only if you click "Copy debug log" and share it yourself.

## Permissions

- **unlimitedStorage**: lets Recallr keep your synced chats and search index even when they are large.
- **Access to claude.ai**: lets Recallr read your chats and show its panel there. It has no access to other sites.

## Deleting your data

Uninstall Recallr. Chrome then deletes everything it stored. Files you exported stay where you saved them.

## Changes to this policy

If this changes, I will update this page before the new version ships and say what changed.

## Contact

Questions about this policy or your data: akhilgovind846@gmail.com
