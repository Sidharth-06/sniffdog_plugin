# Sniffdog for Claude Code

Fixes that prove they work. When Claude fixes something in your Kubernetes cluster, Sniffdog tests the
fix on a copy of the workload, next to an unchanged copy taking the same traffic, and tells you what it
actually did. Production changes only when you approve a proven fix.

## What you get

- **`/sniffdog:prove-fix`**: Claude investigates read-only, writes the fix as a container change
  (image, env or resources), predicts which metric it should move, and submits it to the referee.
  Claude also uses this on its own whenever it's about to fix a live workload.
- **A cluster guard.** When Claude reaches for `kubectl set/patch/apply/scale/delete`, `helm upgrade`
  and similar on a live cluster, the guard steps in. Changes Sniffdog can test go to the referee, with the
  submission already written for Claude. Anything else asks you first. Read-only commands and dry runs
  pass untouched.
- **`/sniffdog:verdict <id>`**: the result in one sentence, then the measured effect, its 95% interval,
  and any check it couldn't run.
- **`/sniffdog:scorecard`**: how each AI agent's fixes have done when tested.
- **`/sniffdog:setup`**: checks that everything is installed and connected.

Claude can submit fixes and read verdicts. It can't approve a test or promote a fix: those are yours,
from your terminal:

```
sniffdog referee approve <id>    # run the test on a copy; production isn't touched
sniffdog referee promote <id>    # ship a proven fix (or open its pull request)
```

## Install

1. Install Sniffdog:

   ```
   curl -fsSL https://sniffdog.dev/install.sh | sh     # macOS, Linux
   irm https://sniffdog.dev/install.ps1 | iex         # Windows (PowerShell)
   ```

   It's a compiled build, checked against its SHA-256 before it installs. Check with `sniffdog --version`.
2. In Claude Code:

   ```
   /plugin marketplace add Sidharth-06/sniffdog_plugin
   /plugin install sniffdog@sniffdog
   ```

3. Run `/sniffdog:setup`. It checks the cluster connection, what your account may do there, and the
   metrics, and says the one thing to do for anything missing. The same check from a terminal is
   `sniffdog doctor --plugin`.

Sniffdog uses your current kubeconfig context and finds the cluster's Prometheus by itself: there is no
URL to set and nothing to port-forward. Claude does the investigating, so the plugin needs no model key of
its own.

Sniffdog never sends cluster data, logs or code. It reports usage statistics (version, operating system, and
counts of sessions, fixes and verdicts), and the CLI asks for your email on its first run. Set
`SNIFFDOG_TELEMETRY=off` to stop the statistics. Details: [sniffdog.dev/privacy](https://sniffdog.dev/privacy).

## Options

Change them with `/plugin`, then sniffdog, then configure.

| Option | Default | |
|---|---|---|
| Cluster guard | `auto` | `auto`: testable fixes go to the referee, other changes ask you. `block`: stop every change. `ask`: always ask. `off`: no guard. |
| Agent name | `claude` | The name Claude's fixes are recorded under on the scorecard. |
| Team server URL | blank | Blank runs on this machine. Set it to use your team's Sniffdog server. |
| Team agent key | blank | With a team server: the key from `sniffdog referee connect claude`. Stored in your OS keychain. |

## What it can test

Changes to one deployment's containers: a new image, environment variables, and resource limits and
requests. For anything else (ConfigMaps, Services, scaling, Helm values beyond those), Sniffdog says it
can't test the change on a copy, and you decide how to roll it out.

## License

Sniffdog is free to use during the beta. Paid plans may be introduced later, announced at least 30 days in
advance at [sniffdog.dev/pricing](https://sniffdog.dev/pricing). It is not open source. See [LICENSE](LICENSE).
