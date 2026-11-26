---
name: setup
description: Check that Sniffdog is installed and connected, and fix what isn't. Use when the sniffdog tools are missing or failing, or the person asks how to set Sniffdog up in Claude Code.
disable-model-invocation: true
allowed-tools: Bash(sniffdog --version), Bash(sniffdog setup --show), Bash(kubectl config current-context), Bash(command -v sniffdog sniffdog-guard), Bash(where sniffdog)
---

Check each item in order, stop at the first that fails, and tell the person exactly what to do.

1. **Sniffdog is installed.** Run `sniffdog --version`. If the command isn't found, Sniffdog isn't
   installed on this machine. Offer to install it with the official installer, and run it only if the
   person says yes:
   - macOS or Linux: `curl -fsSL https://sniffdog.dev/install.sh | sh`
   - Windows (PowerShell): `irm https://sniffdog.dev/install.ps1 | iex`

   It downloads the compiled build for this machine, checks its SHA-256, and installs it with uv.
   After installing, restart Claude Code so the sniffdog tools load.
2. **The guard is installed.** Run `command -v sniffdog-guard` (on Windows, `where sniffdog-guard`).
   It ships with Sniffdog; if it's missing, the install is old: reinstall Sniffdog.
3. **A cluster is reachable.** Run `kubectl config current-context`. Sniffdog uses the current
   kubeconfig context. If there's none, the person needs to pick one with `kubectl config use-context`.
4. **The tools are connected.** Check that the sniffdog MCP tools (`submit_fix`, `get_verdict`,
   `scorecard`) are available to you. If not, ask the person to run `/mcp` and reconnect `sniffdog`.

Model keys aren't needed for the plugin: Claude does the investigating. `sniffdog setup` (model
provider and key) only matters if they also use `sniffdog chat` on its own.

End with one line per item: what passed, and the one thing to fix if anything failed. Then mention the
plugin's options, which they can change with `/plugin` → sniffdog → configure:
- **Cluster guard**: auto (default), block, ask or off
- **Team server URL** and **agent key**: only when the team runs a shared Sniffdog server
