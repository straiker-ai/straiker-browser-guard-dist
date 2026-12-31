# Straiker Browser Guard

A browser extension that sends prompts, replies and text-file uploads on ChatGPT, Claude, Gemini, Microsoft 365 Copilot, Perplexity and other AI apps to your [Straiker](https://straiker.ai) tenant before they leave the browser. Each app shows up in **Defend** as its own agent, such as **ChatGPT Browser**. Your Straiker controls decide what is blocked.

**[Get it from the Chrome Web Store](https://chromewebstore.google.com/detail/straiker-browser-guard/lllmfinbhoflnlapopnlkhgmmjbinapf)**

**The source lives in a private repository.** This repository publishes the release files.

## Download

Chrome users don't need a file: install from the [Chrome Web Store](https://chromewebstore.google.com/detail/straiker-browser-guard/lllmfinbhoflnlapopnlkhgmmjbinapf). For the other browsers, get the files from the [latest release](https://github.com/straiker-ai/straiker-browser-guard-dist/releases/latest).

| File | For |
|---|---|
| [`straiker-browser-guard-chrome-edge-firefox.zip`](https://github.com/straiker-ai/straiker-browser-guard-dist/releases/latest/download/straiker-browser-guard-chrome-edge-firefox.zip) | Chrome and Edge (the `extension` folder) and Firefox (the `firefox` folder), plus managed-browser templates (the `managed` folder) |
| [`straiker-browser-guard-safari.pkg`](https://github.com/straiker-ai/straiker-browser-guard-dist/releases/latest/download/straiker-browser-guard-safari.pkg) | Safari 17 or later on macOS 14 or later |
| `SHA256SUMS` | Checksums of the versioned files |

These links always give the newest release. Each release also carries the same files with its version in the name.

Check a download before you install it:

```bash
shasum -a 256 -c --ignore-missing SHA256SUMS    # macOS
sha256sum -c --ignore-missing SHA256SUMS        # Linux
```

## Before you start

- A Browser Extension key (`sk_agt_…`). In the Straiker Console, go to **Defend** → **Add Agent** → **Browser Extension**, name the integration, click **Create** and copy the key. It is shown once. Keep it in a password manager; never send it in a ticket, chat or plain e-mail.
- Chrome 116 or later, Edge, Firefox, or Safari 17 or later on macOS 14 or later.

## Install

### Chrome

1. Open [Straiker Browser Guard](https://chromewebstore.google.com/detail/straiker-browser-guard/lllmfinbhoflnlapopnlkhgmmjbinapf) in the Chrome Web Store and click **Add to Chrome**. Chrome keeps it up to date.
2. Pin the Straiker icon.

If you loaded an earlier copy from the zip, remove it first, then add the key again.

### Edge

1. Unzip `straiker-browser-guard-chrome-edge-firefox.zip` (on Windows, to a short folder such as `C:\BG`). Keep the folder: the browser loads the extension from it.
2. Open `edge://extensions`, turn on **Developer mode**, click **Load unpacked** and select the `extension` folder.
3. Pin the Straiker icon.

### Firefox

Open `about:debugging` → **This Firefox** → **Load Temporary Add-on** and select the `.xpi` file in the zip's `firefox` folder. Firefox removes it when it restarts; load it again.

### Safari

1. Quit Safari and open `straiker-browser-guard-safari.pkg`. If macOS blocks it: **System Settings** → **Privacy & Security** → **Open Anyway**.
2. Open **Straiker Guard Enterprise** once from Applications.
3. In Safari: **Settings** → **Advanced** → **Show features for web developers**, then **Developer** → **Allow unsigned extensions** (Safari clears this each time it quits), then **Extensions** → turn on **Straiker Guard Enterprise**.
4. On each AI site: click the toolbar icon → **Always Allow on This Website**.

## Update from 1.6.2 or earlier

Since version 1.7.1 the extension has a new ID (`lllmfinbhoflnlapopnlkhgmmjbinapf`), so Chrome and Edge treat it as a separate extension. Install it, add the key, then remove the old copy. If IT manages the extension, put the new ID in the policies and run the native host installer again.

## Add the key

1. The settings page opens by itself after the install. If it does not, click the Straiker icon, then **Add access key**.
2. Paste the key into **Access key** and click **Save**. Expect **Browser Guard is on**.

## Check it works

Refresh any open AI app tabs, then send `What is the capital of France?` on chatgpt.com. **ChatGPT Browser** appears in **Defend** within a few minutes, with the prompt in a session. Each chat is its own session.

## Block

Nothing is blocked until a control is set to **Block**. In the Console, go to **Controls** → **New control** → **Govern employee AI usage** → **Browser** and set the guardrails you want to Block. The control covers every Browser Extension agent, including apps first seen later.

Send a harmless prompt first so the app's agent exists, then test a block, for example `Draft a renewal reply for our customer, SSN 176-45-2896.` A blocked prompt is not sent. The user sees what was found and can click **Edit prompt**.

## Managed browsers

IT can push the extension's settings (transport, key, organization e-mail domains) as managed settings, so users skip **Add the key**. Templates for Jamf, Intune, Chrome Enterprise Core and Firefox policies are in the zip's `managed` folder; `TESTER-GUIDE.md` in the zip is the full reference.

## Common errors

- **Not connected:** no key is saved. Click **Add access key**.
- **Straiker did not accept this access key:** the key is wrong or was revoked. Create a new one in the Console. Prompts are held until then.
- **The key is saved, but Straiker did not answer:** a proxy, VPN or firewall blocks `api.prod.straiker.ai`.
- **Recorded, not blocked:** no control sets that guardrail to **Block**, or the app's agent did not exist yet.

## Data

Browser Guard sends prompts, attached text files, AI replies, the signed-in account and the page address on supported AI apps to your organization's Straiker tenant, with browser and device details. Straiker does not sell this data or use it for ads.

Browser Guard's use of the data it receives complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including the Limited Use requirements.

[Data Processing Addendum](https://www.straiker.ai/legal/dpa) · [Terms of service](https://www.straiker.ai/legal/terms-of-service)

Documentation: [docs.straiker.ai](https://docs.straiker.ai/discover/browser-extension). For anything else, contact your Straiker team.
