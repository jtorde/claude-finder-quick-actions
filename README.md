# Claude Finder Quick Actions

Two macOS Finder Quick Actions that open the selected folder in Claude Desktop.

![Quick Actions menu in Finder showing "Open in Claude Code" and "Open in Claude Cowork"](images/quick-actions-menu.png)

## Actions

| Action | What it does | Multiple folders selected |
| --- | --- | --- |
| **Open in Claude Code** | Starts a new session in the Code tab with the folder as the working directory. | One session per folder. |
| **Open in Claude Cowork** | Starts a new Cowork session with the folder attached. | All folders attached to one session. |

## Requirements

- macOS with [Claude Desktop](https://claude.com/download) installed

## Install

1. Double-click `Open in Claude Code.workflow`, then click **Install**.
2. Do the same for `Open in Claude Cowork.workflow`.

macOS copies them to `~/Library/Services`. If macOS blocks a file because it was downloaded, right-click it and choose **Open**.

## Use

Right-click a folder in Finder and choose **Quick Actions → Open in Claude Code** or **Open in Claude Cowork**.

Claude Desktop asks you to confirm the folder each time. It treats any folder passed in through a link as untrusted.

## How it works

Each action runs a short shell script that URL-encodes the folder path and opens a `claude://` link:

```bash
open "claude://code/new?folder=<encoded path>"
open "claude://cowork/new?folder=<encoded path>"
```

See [Open Claude Desktop with a link](https://support.claude.com/en/articles/14729294-open-claude-desktop-with-a-link) for the link formats.

## Limitations

The actions start a new session. They do not create a Cowork project, because Claude Desktop has no link for that. To make a project from a folder, use **Projects → + → Use an existing folder** in Claude Desktop.

## Uninstall

Delete the two `.workflow` files from `~/Library/Services`. To hide an action without deleting it, choose **Quick Actions → Customize…** in Finder and untick it.
