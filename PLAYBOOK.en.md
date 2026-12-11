# One Standard for AI — Claude, Codex and a bot together

[Português](README.md) · English · [Español](README.es.md)

You'll use a written rule to generate a notice in Claude, Codex, and through a bot, with one shared check before delivery. Then you'll pair the rule with the tools that enforce it across all three: a push lock, the same command hook, and a drift check.

```mermaid
flowchart LR
  P["Rule and request data"] --> C["Claude"]
  P --> X["Codex"]
  P --> B["Bot picks one of the engines"]
  C --> V["Same check"]
  X --> V
  B --> V
  V --> R["Reviewed notice or explained error"]
  R --> T["Push lock (git)"]
  G["Same command hook"] -.-> C
  G -.-> X
  D["Drift check"] -.-> G
  D -.-> T
```

## Before you start

Install Python 3.10 or later. For the step that runs the engines, use the Claude Code and Codex CLIs with your accounts already signed in. This kit is free, and the local check runs offline. CLI usage is subject to your account terms. The local procedure was verified on Linux on December 9, 2026.

## Kit files

The kit's file contents and messages ("Terminei", "Falhou", "[falta]") are in Portuguese; that is expected.

```text
kit/PADRAO.md       Rule for writing the notice
kit/AVISOS.md       Progress replies in the terminal and the bot
kit/caso.json       Fictional notice data
kit/exemplo.txt     Reference output
kit/aviso.py        Entries, generation and check
kit/trava/pre-push  Push lock: runs the command in .padrao-confere
kit/gancho.py       Hook shared by both terminals (before each command)
kit/travas.json     List of hook blocks
kit/drift.py        Checks that the three entries use the same pieces
kit/auditar.py      One-shot audit: drift, check, lock log, old rule and bypasses
.padrao-confere     Command the lock runs (one line)
modelos/CLAUDE.md   Starting instructions for Claude Code
modelos/AGENTS.md   Starting instructions for Codex
modelos/claude-settings.json  Turns on the hook in Claude Code
modelos/codex-hooks.json      Turns on the hook in Codex
modelos/bot-prompt.md        Sample bot prompt (used by the drift check)
modelos/github-padrao.yml    The same check on the server (GitHub Actions)
tests/test_aviso.py  Notice tests
tests/test_juntos.py Tests for the lock, the hook and drift
```

## 1. Open a folder for the trial

🧠 You do this.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-mesmo-padrao.git
cd ia-mesmo-padrao
python3 -m unittest discover -s tests -v
```

Look for `Ran 22 tests` and `OK`. The test uses a reference response, so it works even when the CLIs are closed.

## 2. Write the rule on one page

🧠 You do this.

Open [PADRAO.md](kit/PADRAO.md). The notice requires four fields: service, maintenance window, impact, and next step. Copy the maintenance window verbatim so the reader gets the correct maintenance time. The wording of the impact statement can vary. In Nei's project, the same principle applies to larger tasks such as producing a guide or publishing a project.

```bash
python3 kit/aviso.py conferir kit/caso.json kit/exemplo.txt
```

Check all four lines. If the output shows `Falhou`, check the prefixes, service, maintenance window, and follow-up channel.

## 3. Point both terminals to the same rule

🤖 Claude Code or Codex does this with your approval.

> Open kit/PADRAO.md and kit/AVISOS.md. Read modelos/CLAUDE.md and modelos/AGENTS.md. Show me how each tool will find the rule in my project. Preserve my current instructions. Wait for my approval before adding the reference to the shared rule and running the example case.

In a new project without instruction files, copy both templates. In a project that already has instructions, add the reference and the check step to the files already in use.

Run the commands below from the root of the clone to try both entry points. In another project, also copy the `kit/` directory to the root or update the references in both templates to point to your rule. Restart the interactive sessions and ask each to show the four fields before creating the notice.

```bash
[ -f CLAUDE.md ] || cp modelos/CLAUDE.md CLAUDE.md
[ -f AGENTS.md ] || cp modelos/AGENTS.md AGENTS.md
python3 kit/aviso.py claude kit/caso.json
python3 kit/aviso.py codex kit/caso.json
```

Both commands should return the same service, maintenance window, and follow-up channel. In the demo, the program passes the rule explicitly to both engines. The template files show how to give the equivalent instruction in interactive sessions.

## 4. Connect your existing bot

⚙️ Your bot forwards the request after receiving all four fields. Verify that the entry point works before connecting the messaging app.

```bash
python3 kit/aviso.py bot kit/caso.json --motor claude
python3 kit/aviso.py bot kit/caso.json --motor codex
```

Check that both runs use the same format. Whenever your bot receives a request of the chosen type, turn the four fields into an object, call `processar` from the `kit.aviso` module, and pass it a function that calls the configured engine. Use the returned text as the reply to the user. If an error occurs, explain that the notice needs review. Your bot continues to handle the messaging app, its configuration, and who can request tasks.

To import the module into your bot, add the root of this clone to the service's `PYTHONPATH`.

```python
from kit.aviso import executar, processar

def gerar_aviso(dados):
    return processar(dados, lambda pedido: executar("claude", pedido))
```

If the bot also pushes, set `PADRAO_AGENTE=bot` in the service environment. Without it, the lock logs the push under the engine that ran underneath (`claude` or `codex`), and the audit does not show the bot.

Choose the engine in the service configuration. Keep the publishing decision outside the generation function. For tasks that produce files, check those files before allowing the publishing workflow to proceed.

## 5. Standardize status messages and keep them separate from the deliverable

🧠 You decide when the task is complete. ⚙️ The bot reports the status it observes.

Read [AVISOS.md](kit/AVISOS.md). It also says to end by listing everything still pending from the full request and where each item will continue: on its own, in the bot, in the terminal, or with you. Say “you can close the terminal” only when everything can continue without the session. Reference this rule in the interactive instructions for both terminals and in your bot's messaging layer. Verify it by submitting one valid case and one with missing fields. The first returns the notice. The second explains why it failed. Say “I'm done” only after the check passes.

The `kit/AVISOS.md` file guides the messaging layer. On success, the demo returns the notice by itself. Run `python3 kit/aviso.py conferir kit/caso-incompleto.json kit/exemplo.txt`. The output should start with `Falhou: o pedido precisa dos quatro campos`, and the command should exit with code 1.

## 6. Enable the push lock

🧠 You enable it. ⚙️ Git runs the check automatically on every push.

Identical instructions can still produce different results. An AI can read the correct rule and still deliver something that breaks it. The lock runs in Git, so it applies to pushes from Claude, Codex, the bot, and any scheduler.

```bash
git config core.hooksPath kit/trava
cat .padrao-confere
```

The `.padrao-confere` file contains one line with the check command, which runs the test suite in this repository. If the check fails, Git blocks the push and reports why. The lock hands control back to the repository's existing local hooks, such as the git-lfs hook. To make a deliberate exception, use `PADRAO_LIBERA="<motivo>" git push`. The exception is recorded in `.git/padrao-trava.log`.

The lock is only as good as its check. At ARCKHÉ AI, the old check did not look at the new guide structure, so the lock would have let a wrong guide through: it was tightened to measure the whole standard. Two rules prevent the same gap here: (1) every item in `PADRAO.md` has a test in `.padrao-confere`; (2) the exception (`PADRAO_LIBERA`, or any "skip the check" option) applies only to a closed list of old cases, never to new work. When the standard changes, keep a single template: move the old one to a history folder so no AI copies it by mistake.

**Every push leaves a trail.** Each line in `.git/padrao-trava.log` records the result, who pushed (`agente=claude`, `codex`, `humano`, or the name in `PADRAO_AGENTE` for any other agent), the rule version (`padrao=`, the first 12 characters of the `kit/PADRAO.md` hash), the commit and, when blocked, the reason. A delivery whose hash differs from the current `PADRAO.md` was made with the old rule: that is the sign of a session that needs to be reopened.

**The same check on the server.** Whoever controls the machine can switch the local lock off, including the AI itself (`git config --unset core.hooksPath` or `--no-verify`). To close that door, copy `modelos/github-padrao.yml` to `.github/workflows/padrao.yml`: GitHub runs the same `.padrao-confere` on every push and pull request. To block merges, turn on a `main` branch rule in Settings → Branches with "Require status checks" and select `padrao`. This repository uses the template.


## 7. Enable the same hook in both terminals

🧠 You enable the hook and approve it once in Codex.

> Open modelos/claude-settings.json and modelos/codex-hooks.json. Show me how to enable the kit/gancho.py hook in Claude Code and Codex while preserving my existing hooks. Wait for my approval before making the change.

Claude and Codex call `kit/gancho.py` before each command. The locks are listed in `kit/travas.json`, one per line, along with the message returned to the AI. In Codex, open an interactive session and approve the new hook in `/hooks`. Codex requires this approval to run the hook. Verify it with a command from the list, such as `git push --no-verify`. Both terminals should block the command with the same message.

## 8. Check whether any part has fallen out of sync

⚙️ Run this after every change and optionally on a daily schedule.

```bash
python3 kit/drift.py . --bot modelos/bot-prompt.md
```

The check verifies that `CLAUDE.md` and `AGENTS.md` reference the rule and the status instructions, that both terminals have the hook, that the lock is enabled, and that the bot prompt references the same rules. Each out-of-sync item appears on its own `[falta]` line.

For the full audit (drift, check, who pushed, old rule and lock bypasses), run `python3 kit/auditar.py . --bot modelos/bot-prompt.md`. The reading table is in the "How to audit" section of the README.

## Scheduling and monitoring

The demo runs on demand and exits after returning the result. If your bot uses a queue, log the request ID, rule version, engine, status, and reason for any failure. When the rule version changes, start new sessions or reload the context and repeat the same case through all three entry points. A session that has been open for hours will still use the old rule. The push lock catches any violations that slip through. If you need to maintain a separate copy, generate it from the source and compare the result before putting the version into production.

## Troubleshooting

- The maintenance time changed. The check fails and reports why. Correct the result using the original request.
- The program couldn't find the CLI or session. Run the CLI command in your terminal and check which account it will use.
- The impact summary was inaccurate. Compare it with the request. Add specific checks for the facts your case requires.
- The bot took a different path. Check that it calls the same review function before sending the response.
- A push went through with changes that broke the standard. Check `git config core.hooksPath` and `.padrao-confere`, then run `python3 kit/drift.py .`.
- Codex let the command run. Open Codex in the terminal and approve the new hook in `/hooks`.

## Your next adaptation

Choose a report, a customer support reply, or a post. Define which fields must match, keep a known test input, and have all three tools complete the task before expanding the workflow.