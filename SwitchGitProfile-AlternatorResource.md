# Switch Git Accounts using the Alternator

The **Alternator** resource type is designed for situations where a tool cycles through a list of states with a single command — think `gh auth switch`, `kubectl config use-context`, or any CLI that rotates between profiles. This guide walks through setting it up for switching between a personal GitHub.com account and a work GitHub Enterprise account.

---

## How the Alternator Works

An Alternator has two scripts:

| Script | Purpose |
|--------|---------|
| **Status Script** | Runs on every polling cycle. Prints the current state label to stdout (e.g. `Personal` or `Work`). Exit code `0` = success. |
| **Action Script** | Runs when you click the switch button in the menu bar. Cycles to the next state. |

BarKeeper displays whatever the status script prints as a pill badge in the menu bar row. When you click the **⇄** button, the action script runs and the status is refreshed automatically.

---

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and available in your login shell
- Two GitHub accounts authenticated:

```bash
# Authenticate your personal GitHub.com account
gh auth login --hostname github.com

# Authenticate your work GitHub Enterprise account
gh auth login --hostname github.mycompany.com
```

Verify both accounts are known to `gh`:

```bash
gh auth status
```

You should see both hostnames listed. `gh auth switch` cycles between them.

---

## Configuration

### Via the Settings UI

1. Open BarKeeper → **Settings** → **+**
2. Set **Name**: `GitHub Profile`
3. Set **Type**: `Alternator`
4. Paste the **Status Script** and **Action Script** below
5. Click **Add**

---

## Scripts

### Status Script

```bash
gh auth status --active 2>&1 | grep -q '<PrivateAccountName e.g.: abeckDev>' && echo "Personal" || echo "Work"
```

**How it works:**
- `gh auth status` prints status for all authenticated accounts; the active one is flagged with `Active account: true`.
- We extract the hostname of the active account and map it to a human-readable label.
- The script always exits `0` so BarKeeper treats it as a successful read. Any output printed is shown as the badge label.

### Action Script

```bash
gh auth switch
```

`gh auth switch` rotates the active account to the next one in the list. If you have more than two accounts, it cycles through all of them in order.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Badge shows `—` (dash) | Status script exited non-zero or printed nothing | Run the status script in Terminal: `$SHELL -l -c '<paste script>'` |
| Badge always shows `Unknown` | `gh auth status` output format changed, or no active account | Run `gh auth status` and check the output format matches what the script parses |
| Switch button does nothing | Action script failed | Hover over the row in BarKeeper to see the error tooltip; run `gh auth switch` manually to check |
| `gh: command not found` | `gh` is not on the login shell `PATH` | Verify with `$SHELL -l -c "which gh"`. Install via `brew install gh` if missing |
| Wrong account shown after switching | `gh auth switch` cycled to an unexpected account | Run `gh auth status` to see all accounts and their order |

---

## Best Practices

- **Keep status scripts fast.** The status script runs on every polling cycle. `gh auth status` is a local operation (no network call), so it's safe to poll frequently. If your status script hits the network, set the polling interval to 15+ minutes in **Settings → Polling**.
- **Test scripts in a login shell first.** BarKeeper runs scripts with `$SHELL -l -c "..."`. Always verify with the same invocation: `zsh -l -c '<your script>'`.
- **Avoid storing secrets in scripts.** BarKeeper's config is stored in plaintext. Rely on `gh`'s own credential store (Keychain) rather than embedding tokens in scripts.
- **Use descriptive labels.** The status script's output becomes the badge label visible in the menu bar. Short, clear labels like `Personal`, `Work`, or `ACME` are easier to read at a glance than hostnames.