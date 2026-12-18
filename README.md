# Local Chrome Control

[中文说明](README.zh-CN.md)

A Chrome extension and a local MCP server that let an AI agent read and operate web pages, but only in the tabs you approve.

**Status:** version 0.3.1 is on the [Chrome Web Store](https://chromewebstore.google.com/detail/mppejcndepnklbbjjjdgbobmjfhhddfe). It supports macOS and Windows 10/11, with Chrome 125 or later. The extension also needs a small companion program on your computer; see [Install](#install).

## How it works

```text
MCP client
  → local MCP server (Node.js, stdio)
  → local connection for the current user (Unix socket on macOS, named pipe on Windows)
  → Chrome Native Messaging
  → the tabs you approved
```

It works with MCP clients that can start a stdio server, and has been used with Codex. It runs on the Node.js standard library alone, opens no HTTP control port, and does not change your proxy settings.

The server provides 15 tools:

| Purpose | Tools |
|---|---|
| Connections and tabs | `sessions_list`, `status`, `tabs_list`, `tab_claim`, `tab_release` |
| Read a page | `page_snapshot`, `page_screenshot` |
| Act on a page | `page_click`, `page_fill`, `page_type_text`, `page_select`, `page_scroll`, `page_press_key`, `page_navigate` |
| Check an unclear result | `request_status` |

The repository also includes an [agent skill](skills/control-local-chrome/SKILL.md) that tells the agent how to use these tools safely.

## What the agent can and cannot do

You choose a mode each time you approve a tab:

| Mode | What it allows |
|---|---|
| Read-only | Read the page and take screenshots. No clicking, typing, scrolling, or navigation. |
| Standard | Read and write on the current site only. |
| Extended | Read and write on ordinary websites in that one tab, except the domains on your blocklist. |

- **Approval is per tab and expires.** It lasts 30 minutes by default; 15, 60, and 120 minutes are also available.
- **One task controls a tab at a time.** A task claims the tab first, and the claim expires after 10 minutes without activity.
- **Actions are not repeated blindly.** Every write has its own request ID. If the result is unclear, the tool reports that instead of trying again.
- **Stopping is easy.** The Stop button in the popup, Chrome's own control for stopping debugging, closing the tab, or the time limit all end control. Reconnecting does not bring it back.
- **Page text is not permission.** Nothing written on a page, and no MCP request, can change the mode or the blocklist.
- **Left out on purpose:** typing passwords, uploading files, running arbitrary JavaScript, reading cookies or history, and controlling Chrome's internal pages. CAPTCHAs and security prompts are left to you.

## Privacy

The link between the extension and the MCP server stays on your computer. Page text and screenshots are returned to your MCP client, which may send them to its model provider under its own terms. Diagnostic logs do not record page text, typed values, screenshots, URLs, or keys.

The blocklist stops the agent from reading or acting on a site. It does not hide that site's pixels in a screenshot.

Chrome permissions used: `activeTab`, `debugger`, `nativeMessaging`, `storage`, and `alarms`. `debugger` is a powerful permission, and Chrome itself would allow more than this project uses. The code limits it to the tabs you approved, the sites in scope, and the tools listed above.

## Install

You need Chrome 125 or later, Node.js 22.22.2 or later, and an MCP client that can start a stdio server.

1. Add the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/mppejcndepnklbbjjjdgbobmjfhhddfe).
2. Download the [companion program](https://github.com/Tianchen-tech/local-chrome-control/releases/download/v0.3.1-store.1/local-chrome-control-0.3.1-store-companion.zip) from the [matching release](https://github.com/Tianchen-tech/local-chrome-control/releases/tag/v0.3.1-store.1) and extract it to a folder you will not move.
3. Open a terminal in that folder and run the commands for your system. Without `--install`, the installer only shows what it would create. Check that `allowed_extension` is `chrome-extension://mppejcndepnklbbjjjdgbobmjfhhddfe/`.

   macOS:

   ```bash
   node scripts/prepare.mjs
   node scripts/install.mjs
   node scripts/install.mjs --install
   ```

   Windows PowerShell:

   ```powershell
   node .\scripts\windows-setup.mjs
   node .\scripts\windows-setup.mjs --install
   ```

4. Add the printed `mcp_command` and `mcp_args` to your MCP client as a stdio server.
5. Open the page you want to share, click the extension, choose a mode, and approve the tab.

The popup is in Chinese for now. **允许控制此标签页** means "Allow control of this tab", **停止控制** means "Stop control", and the modes are **只读** (Read-only), **标准** (Standard), and **扩展** (Extended).

Run `node scripts/doctor.mjs` to check the connection. To remove it, stop control in the popup, then run the install command for your system with `--uninstall` instead of `--install`.

### Developer preview

The `main` branch and the [0.3.1 source release](https://github.com/Tianchen-tech/local-chrome-control/releases/tag/v0.3.1) are for development. You load their `extension` folder unpacked in `chrome://extensions`, and it has a different extension ID. Both versions use the same companion registration, so uninstall one before you install the other.

## Tests

```bash
npm ci                  # installs jsdom, used only for tests
npm test                # permissions, tab claims, duplicate protection, transport, MCP protocol
npm run check           # syntax, extension manifest, and tool definitions
npm run verify:browser  # real Chrome with a temporary profile and local test pages
```

GitHub Actions runs these on macOS and Windows with Node.js 22 and 24, and [the 0.3.1 run passed](https://github.com/Tianchen-tech/local-chrome-control/actions/runs/37720997445). Standard mode was also checked by hand in a personal Chrome profile on Windows 11.

These tests use local pages. They do not show that complex sites such as Gmail, Notion, or Slack are fully supported, and other personal Windows setups still need checking.

## Current limits

- Works with the main page, open Shadow DOM, and iframes allowed by the mode. Closed Shadow DOM is not supported.
- Pages that change need a new snapshot before the next action.
- The installation depends on the folder's location. If you move it, repeat the install steps.

## More documentation

- [Reviewer guide](docs/REVIEWER.md): a step-by-step test with local pages, in English
- [Windows setup and troubleshooting](docs/WINDOWS.md), [test records](docs/WINDOWS-CI.md), [control modes](docs/CONTROL-MODES-0.2.1.md), and [0.3.1 release notes](docs/RELEASE-0.3.1.md), in Chinese
- [Setup and support](https://tianchen-tech.github.io/local-chrome-control/setup.html) and [privacy policy](https://tianchen-tech.github.io/local-chrome-control/privacy.html), in Chinese

Published by Tianchen Shen. This is an independent project, not affiliated with Google or OpenAI.
