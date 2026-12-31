[Outline] A CLAUDE.md That Follows — Study Cheatsheet
Sources
A CLAUDE.md That Follows.html — Full course content from Claude Code in Action
Quiz results from conversation — 4 wrong answers to highlight as focus areas
Core Thesis
A single-page, landscape, information-dense cheatsheet that covers every key concept from the article, organized into visual sections with tables, callouts, and color-coded focus areas for the 4 quiz topics the user got wrong.

Layout
Format: DOCX, landscape orientation, single page
Design: Dense but clean, using tables, icons/symbols, and concise text
Color coding: Subtle highlights/callouts for the 4 focus areas (hooks vs CLAUDE.md, --bare flag, import syntax, bug report mindset)
[Outline] Section 1: Header Banner
Title: "A CLAUDE.md That Follows — Study Cheatsheet" Subtitle: "Claude Code in Action | Core Principle: The leaner the file, the more of it Claude follows."

[Outline] Section 2: The Core Concept (left column, top)
Brief explanation: CLAUDE.md is guidance, not enforced configuration. Every line competes for attention. Longer file = less reliable rule-following.

[Outline] Section 3: Four CLAUDE.md Locations (table)
Table with columns: Location | Purpose | Scope | Key Detail

Managed Policy — org-level, platform team controls, skipped with --bare ⚠️ FOCUS AREA
User (~/.claude/CLAUDE.md) — personal preferences, all projects on machine
Project (CLAUDE.md) — shared team file, checked into repo
Local (CLAUDE.local.md) — personal notes for one repo, add to .gitignore
[Outline] Section 4: Hard Rules vs. Guidance (⚠️ FOCUS AREA)
Table comparing CLAUDE.md (guidance/polite request/can be missed) vs. Hooks (code/runs before action/actually blocks action/real enforcement). Highlight: "Never push to main" → belongs in a hook, NOT CLAUDE.md.

[Outline] Section 5: Import Syntax (⚠️ FOCUS AREA)
Syntax: @.claude/conventions/code-style.md
NOT import() or #include
Purpose: Organization only — does NOT reduce context load
Everything loads up front at launch
[Outline] Section 6: Rule Writing Best Practices (table)
Table with columns: Principle | ❌ Bad Example | ✅ Good Example

Be specific & checkable: "Follow best practices for API routes" → "Put new API routes in src/api/handlers, one per file"
Name the replacement: "Don't use default exports" → "Use named exports, not default exports"
Word plainly: "IMPORTANT: YOU MUST..." → Plain, simple wording (emphasis causes over-application)
[Outline] Section 7: Maintenance Mindset (⚠️ FOCUS AREA)
Treat CLAUDE.md as living code
When Claude does wrong → it's a bug report against your CLAUDE.md (NOT a hooks issue, NOT a Claude bug)
Tell Claude: "add that to the CLAUDE.md file"
[Outline] Section 8: Bottom Line Checklist
Compact checklist of 5 key takeaways:

Move hard rules to hooks
Organize with imports (doesn't reduce context)
Make rules specific & checkable, name replacements
Word rules plainly — no shouting
Keep revising when Claude gets things wrong
[Outline] Footer
"⚠️ = Focus Area from Quiz (Q4, Q8, Q10, Q18)" with color legend
