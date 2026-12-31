
# [Outline] Steering Long Sessions - Study Cheatsheet

## Sources
- Steering Long Sessions.html — Full course content from Claude Code in Action
- Quiz results from conversation — 5 wrong answers to highlight as focus areas

## Core Thesis
A single-page, landscape, information-dense cheatsheet that serves as a quick-reference study guide for all concepts in the "Steering Long Sessions" module, with special emphasis on areas the user got wrong in the quiz.

## [Draft] Layout & Design
- **Format:** Single-page, landscape orientation, DOCX
- **Style:** Clean, modern educational design; dense but not overwhelming; uses tables, icons, and concise text
- **Color coding:** Use a subtle highlight/callout for the 5 quiz weak areas (Q10, Q13, Q17, Q20, Q29)

## [Outline] Section 1: Core Principle (Top Banner)
- Long tasks need two habits: **Scope the work first** → **Steer while it runs**
- Quick visual flow: Plan → Compact → Rewind → Goal → Loop → Worktrees

## [Outline] Section 2: Scoping Work — Plan Mode (Table)
| Concept | Details |
|---------|---------|
| What it does | Claude researches without editing files |
| Key rule | Read the plan thoroughly — don't skim |
| Why | Fewer surprises during execution; iterating on a plan is faster than cleaning up mistakes |

## [Outline] Section 3: Steering Tools (Main Table — largest section)
A table covering all 5 steering tools with columns: Tool, Command, What It Does, Key Details, ⚠️ Watch Out

| Tool | Command | What It Does | Key Details | ⚠️ Watch Out |
|------|---------|-------------|-------------|--------------|
| **Compact** | `/compact [instructions]` | Summarizes conversation, replaces old context | Add instructions after command to steer summary (e.g., `/compact Focus on the --version flag implementation`) | Important info can get dropped — always add focus instructions |
| **Rewind** | Double-tap Escape (empty prompt) | Reverts to a checkpoint | ⭐ **Every USER PROMPT creates a checkpoint** (not Git commits!); Options: Restore code+conversation, Restore conversation, Restore code, Summarize from here, Summarize up to here | Restoring code can discard YOUR later changes too — commit first |
| **Goal** | `/goal [condition]` | Sets completion condition; Claude keeps working until met | Example: `/goal all tests in src/billing pass, and the type checker reports zero errors`; Cancel with **`/goal clear`** (not /goal stop!) | ⭐ **Evaluator only reads the transcript** — conditions must be checkable from Claude's output |
| **Loop** | `/loop [prompt]` | Runs a prompt on interval (fixed or self-paced) | Polls external processes (CI, deploy); Fixed interval runs until cancelled or 30 days | ⭐ **Press Escape** to stop self-paced loop (not /loop stop!) |
| **Worktrees** | `claude --worktree [name]` | Gives each session its own file tree | Prevents conflicts between parallel agents; Clean worktree auto-removed on exit; Named worktree — Claude asks first | ⭐ **Git-ignored files** don't count as changes (not committed files!) — can be deleted with worktree |

## [Outline] Section 4: Rewind Menu Deep Dive (Small reference box)
- **Summarize FROM here** = summarizes everything AFTER the checkpoint (free up space from side conversations)
- ⭐ **Summarize UP TO here** = summarizes everything BEFORE the checkpoint (compress long setup phase, keep implementation intact)

## [Outline] Section 5: Worktree Extras (Small reference box)
- `.worktreeinclude` file: lists git-ignored files to copy into each worktree (e.g., `.env`, local configs)
- Copy is made at worktree creation — later changes to original don't propagate

## [Outline] Section 6: ⚠️ Quiz Focus Areas (Highlighted callout box at bottom)
Five key facts the user got wrong, presented as memorable one-liners:
1. **Checkpoints** = created by every user prompt (NOT Git commits)
2. **Summarize UP TO here** = compresses everything BEFORE the checkpoint
3. **Cancel a goal** = `/goal clear` (NOT `/goal stop`)
4. **Stop a self-paced loop** = Press **Escape** (NOT `/loop stop`)
5. **Git-ignored files** don't count as changes (NOT committed files)

## [Outline] Section 7: Quick Summary — 5 Habits
1. Scope your work first, then steer
2. Direct your compaction so the summary keeps what matters
3. Use the rewind menu to course correct when Claude drifts
4. Set a goal when you can describe "done" better than you can describe the steps
5. Run parallel work in worktrees
