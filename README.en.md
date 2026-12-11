# One Standard for AI — Claude, Codex and a bot together

[![One Standard for AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ia-mesmo-padrao/guia/en/)

[Português](README.md) · English · [Español](README.es.md)

## What it is

You use Claude, Codex and a bot for the same work, and you want all three to deliver to the same standard. Writing the rule once is the first step. This kit pairs that rule with a push lock and a command hook that apply to all three. A check shows when any component has fallen behind. The exercise creates a maintenance notice, and you can test everything locally.

[Read the guide](https://linnoff88-dev.github.io/arckhe-ia-mesmo-padrao/guia/en/) · [Build it from scratch](PLAYBOOK.en.md)

### How Nei did it at ARCKHÉ AI

On December 9, 2026, ARCKHÉ AI put the shared rule in Claude’s global file. Codex received a copy derived from that file, with a routine that alerts you when the source changes. The v3 bot began telling Claude and Codex to read the same rule and use the same skill for each task.

An audit that same day found that Codex had published seven guides that fell outside the standard even though it had the right rule. The skill still pointed to the old page template, sessions that had been open for hours hadn’t reread the rule, the check didn’t look at the new guide structure, and nothing was checked before the push. ARCKHÉ AI added four components to the method.

1. **A push lock.** Git runs the check before each push and blocks anything that falls outside the standard. Because the lock runs in Git, it applies to Claude, Codex, the bot and any scheduler. The lock is only as good as the check behind it: ours was tightened to cover the whole standard, and exceptions are logged and only apply to a closed list of old cases.
2. **The same hook in both terminals.** Before running a command, Claude and Codex check the same list of locks, including one that blocks the use of a local model without approval. Codex requires one-time approval for the new hook.
3. **The same final response rule.** When the task ends, the response lists everything still outstanding and where each item stands. It says whether the item is running on its own or waiting in the bot, in the terminal or for you. “You can close the terminal” applies only when nothing depends on the session.
4. **A drift check for all components.** The check covers the rule text, the skills, the hooks, the lock and what the bot reads. It flags any component that has fallen behind. A daily audit shows which repositories fell outside the standard that day.

Along with these components came a cleanup: the skill now has a single template, and the old one moved to a history folder where no AI picks it up by mistake.

On every push, the lock records who pushed and which rule version was in force, and the `modelos/github-padrao.yml` template runs the same check on the server, in case someone switches the local lock off.

The kit reproduces the method on a small scale. Each entry point uses the text in `kit/PADRAO.md` and runs the same check. The shared standard keeps the facts and agreed structure intact while each model chooses its own wording.

### Prompt to copy

> Read this README and PLAYBOOK.md. Explain how Claude, Codex and the bot use the same rule, the same lock and the same hook. Show the example notice and what the check can measure. Wait for me to say yes before installing or editing anything. Once I say yes, run the tests and show me where I could apply the method to one of my recurring tasks.

## Technical setup

Requires Python 3.10 or later and Git. The local check uses only the standard library. To generate output with AI, install the `claude` and `codex` CLIs and sign in to your accounts. The kit is free, and CLI access depends on your account. The exercise requires no messaging service.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-mesmo-padrao.git
cd ia-mesmo-padrao
python3 -m unittest discover -s tests -v
python3 kit/aviso.py conferir kit/caso.json kit/exemplo.txt
```

Components of the method

| Component | File | How to connect it |
|---|---|---|
| Rule | `kit/PADRAO.md` | `modelos/CLAUDE.md` and `modelos/AGENTS.md` |
| Final response rule | `kit/AVISOS.md` | the same two templates and the bot prompt |
| Push lock | `kit/trava/pre-push` + `.padrao-confere` | `git config core.hooksPath kit/trava` |
| Command hook | `kit/gancho.py` + `kit/travas.json` | `modelos/claude-settings.json` and `modelos/codex-hooks.json` |
| Drift check | `kit/drift.py` | `python3 kit/drift.py . --bot <prompt-do-bot>` |

Bot mode uses the same execution path when it receives input locally. To connect your bot, see [step 4 of the playbook](PLAYBOOK.en.md#4-connect-your-existing-bot).

## The process, from start to finish

1. 🧠 Choose a recurring task and record its rules in `kit/PADRAO.md`. Open `kit/caso.json` for details about the exercise task.
2. 🤖 Claude generates the output and the program checks it. Run `python3 kit/aviso.py claude kit/caso.json`.
3. 🤖 Codex generates the output and the program checks it. Run `python3 kit/aviso.py codex kit/caso.json`.
4. ⚙️ The bot entry point uses the same rule with the specified engine. Run `python3 kit/aviso.py bot kit/caso.json --motor claude`. Switch to `--motor codex` to verify the other route.
5. 🧠 Enable the push lock with `git config core.hooksPath kit/trava` and set the check command in `.padrao-confere`. After the next `git push`, the file `.git/padrao-trava.log` shows the check line: that is the sign the lock is on.
6. 🧠 Enable the same hook in both terminals and put the rule at the project root. The commands below only copy what does not exist yet; if you already have `.claude/settings.json` or `.codex/hooks.json`, merge the template's `hooks` block into your file instead of copying:
   ```bash
   mkdir -p .claude .codex
   [ -f CLAUDE.md ] || cp modelos/CLAUDE.md CLAUDE.md
   [ -f AGENTS.md ] || cp modelos/AGENTS.md AGENTS.md
   [ -f .claude/settings.json ] || cp modelos/claude-settings.json .claude/settings.json
   [ -f .codex/hooks.json ] || cp modelos/codex-hooks.json .codex/hooks.json
   ```
   In Codex, approve the hook once with `/hooks`.
7. ⚙️ The drift check tells you if any piece fell behind. The kit includes a sample bot prompt: `python3 kit/drift.py . --bot modelos/bot-prompt.md`. The last line should be "Terminei"; each `[falta]` names the piece to fix. Before step 6 it is normal to see `[falta]` lines: those are the pieces you have not set up yet. The programs print their messages in Portuguese ("Terminei" = done, "Falhou" = failed, "falta" = missing, "aviso" = warning).
8. 🧠 Read the impact statement and check that it reflects the request accurately. The local check validates the structure, the service, the maintenance window and the channel for updates. A person still needs to check that the summary accurately reflects the request.
9. ⚙️ When you change the standard, run `python3 -m unittest discover -s tests -v` and repeat the same case through all three entry points. Status notices follow [the shared rule](kit/AVISOS.md).
10. ⚙️ To audit, run `python3 kit/auditar.py . --bot modelos/bot-prompt.md` (see "How to audit" below). Schedule the command to keep watching.

## How to audit

One command answers the five audit questions in a single report:

```bash
python3 kit/auditar.py . --bot <your-bot-prompt>
```

| Question | What the report checks | Sign of a problem |
|---|---|---|
| Did any piece fall behind? | The drift check: rule, hook and lock for each entry point | `[falta] peça fora do lugar` |
| Does the check pass right now? | Runs the command in `.padrao-confere` | `[falta] conferência reprova agora` |
| Who pushed what? | The lock log, `.git/padrao-trava.log`, counted by agent and result | An agent that never shows up is not going through the lock (the bot only shows up by name with `PADRAO_AGENTE=bot`; otherwise it appears as the engine that ran) |
| Did anyone deliver with the old rule? | The `padrao=` of each accepted push against the current `kit/PADRAO.md` hash | `[aviso] … versão antiga da regra`: reopen that agent's session |
| Did anyone get around the lock? | `LIBERADO` and `tempo-esgotado` in the log, and whether the server check exists | `[aviso] trava furada` with the reason; `[aviso] sem conferência no servidor` |

`[falta]` fails the audit (the command exits 1); `[aviso]` needs attention but does not fail it. The report labels are in Portuguese. A push missing from the log was made with the lock off: the server check (GitHub Actions) shows whether that push passed. The program does not measure whether the content is faithful to the request: review a sample of deliveries. To audit continuously, schedule the command (cron, systemd or your bot's scheduler) and send the report wherever you read it.

## Evidence

The 22 tests cover the shared rule across all three entry points, formatting, altered data, invalid input, variations in wording and blocking output that fails the check. They also verify that the push lock blocks and allows pushes as expected, records overrides and preserves the local hook. The tests check that the same hook works with both Claude and Codex formats and that the drift check handles both a complete setup and a missing component, plus the log of who pushed with the rule version, the server check and the audit (project in order, lock bypass, old rule and failed check). The guide provides the learning path, the playbook shows how to adapt the method, and the repository contains the working kit.