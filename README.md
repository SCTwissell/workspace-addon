# Workspace add-on

Lets your own Claude or Codex work in the Workspace page you have open in your browser. It runs on your computer and talks only to that page. You choose in Workspace what it may do, and you can stop it at any time.

The easiest way: in Workspace, open **Your AI**, copy the text and paste it into a new chat. Your AI installs the add-on after you approve.

**Codex**

```
codex plugin marketplace add SCTwissell/workspace-addon
codex plugin add workspace-link@workspace
```

**Claude Code**

```
claude plugin marketplace add SCTwissell/workspace-addon
claude plugin install workspace-link@workspace
```

**Claude app:** download [Workspace.mcpb](https://github.com/SCTwissell/workspace-addon/raw/main/Workspace.mcpb), double-click it and press Install.

Restart the app afterwards. Codex and Claude Code need Node.js 18 or newer on a Mac or Linux computer. Windows is not tested.
