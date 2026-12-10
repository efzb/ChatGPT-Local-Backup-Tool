# ChatGPT Local Backup

[简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **English** | [日本語](README.ja.md) | [한국어](README.ko.md)

A standalone Chrome / Edge extension, version **1.3.0**. Export conversations, projects and attachments through your signed-in ChatGPT website. No Tampermonkey or API key is required.

[Download CRX](../../ChatGPT-Local-Backup-Extension.crx) · [Download unpacked version](../../ChatGPT-Local-Backup-Extension.zip) · [Offline reader guide](../viewer/README.en.md)

## Installation and updates

The unpacked version is recommended:

1. Download and extract `ChatGPT-Local-Backup-Extension.zip`. Keep the extension folder in a permanent location.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
3. Enable **Developer mode**, choose **Load unpacked**, and select the folder containing `manifest.json`.
4. Disable the older userscript for this tool, then refresh any open ChatGPT tabs.
5. Click **Local backup** at the bottom right to show or hide the panel. You can also pin the extension and use its toolbar icon.

Browsers that permit local CRX installation may accept the CRX dragged onto their extensions page. If off-store installation is blocked, use the unpacked method above.

After replacing unpacked extension files, click **Reload** on the extensions page and refresh ChatGPT. Replacing files alone does not update the script already running in an open tab.

## Interface language

Supports Simplified Chinese, Traditional Chinese, English, Japanese and Korean. Automatic mode follows the language preferences exposed by the system/browser, with English as the fallback.

Select a language at the top of the backup panel and click **Apply**. The preference is remembered. Choose **System default** to return to automatic mode. Conversation text, project names and export paths are not translated.

## Export conversations

Sign in to ChatGPT, open the panel, and optionally run **API diagnostics** first.

| Action | Purpose |
| --- | --- |
| All conversations | Export discovered personal and project chats, optionally including archived chats |
| Projects only | Export project conversations |
| Current conversation | Export the historical conversation open in the current tab |
| Download missing conversations | Compare with a local backup and export absent conversation IDs |
| Retry failed items | Retry recorded failures or unfinished conversations and attachments |
| Fallback: visible page text | Export text loaded in the current DOM; it may be incomplete |

Filter by title/project name, set an export limit, and optionally enable attachment downloads. Keep the ChatGPT tab open while exporting. Pause, resume, and stop-and-save are supported.

## Compare a local folder or ZIP

1. Choose **Choose local folder** or **Choose local ZIP**.
2. Wait for the existing-conversation count.
3. Click **Download missing conversations**. Extract the resulting incremental ZIP into the original backup's **root folder**.

Matching uses conversation IDs, not titles. Different IDs with identical titles are still downloaded; renaming an existing chat does not make it missing. The export limit is applied after existing IDs are excluded.

Supported inputs include individual conversation JSON, official `conversations.json` arrays or `conversations` arrays, and this exporter's Markdown/HTML filenames containing full UUIDs. Attachments, trash, history copies and reports are excluded from the inventory. Malformed JSON is reported and is not counted as an existing conversation.

Local files are read only: they are neither modified nor uploaded. The inventory is not persisted; reselect it after refreshing. This checks whether a conversation exists, not whether it changed or has complete attachments. Before another incremental export, select the folder containing the merged backups.

## ZIP layout

When project membership is identified, current and missing-conversation exports use this layout:

Fictional example: the project is named `TravelPlanning` and the conversation is titled `KyotoItinerary`. The IDs are illustrative as well.

```text
TravelPlanning_1a2b3c4d/
├── KyotoItinerary_11111111-2222-4333-8444-555555555555.html
├── KyotoItinerary_11111111-2222-4333-8444-555555555555.json
├── KyotoItinerary_11111111-2222-4333-8444-555555555555.md
└── files/
    └── KyotoItinerary_11111111-2222-4333-8444-555555555555/
        └── …
```

The project folder combines the project name and the last eight project-ID characters. Conversation filenames combine the title and full conversation ID. Attachment folders appear when attachments are successfully downloaded. Personal chats belong at the ZIP root; project membership cannot be inferred from a title alone.

Extract into the complete backup root, **not into a project subfolder**, to avoid a duplicate project level. Current, incremental and retry packages have separate `_current-index-*`, `_incremental-index-*` and `_retry-index-*` indexes/reports, preserving the original `index.html`.

## Retry failed items

Logs and reports identify the affected conversation title, ID, link and attachment ID. Retry preserves the original paths and skips attachments already recorded as successful. When merging the retry ZIP into the original root, allow its corresponding conversation files to replace the previous copies.

The retry queue and successful attachment path metadata are saved in extension-local storage. Keep the downloaded ZIPs: metadata is not a copy of the attachment bytes. A 404 commonly means a resource was deleted or is unavailable. A 429 triggers rate-limit waits; if retries still fail, try again later.

## Data handling and limits

- Uses the website's signed-in session; login tokens are not persisted or logged.
- Explicit team workspace selection is unsupported; use your personal workspace.
- API changes, access permissions and resource expiry can prevent exports or attachment downloads.
- JSZip is bundled locally; no online CDN is needed. Third-party libraries retain their own notices.
- Do not publish signing `.pem` files, personal backups or credentials to GitHub.

[Back to documentation home](../../README.md)
