A CLAUDE.md That Follows — Study Cheatsheet
Core Principle: The leaner the file, the more of it Claude follows. Every line competes for attention.

1. The Four CLAUDE.md Locations
Table



#


Location


Purpose


...


1	Managed Policy	Org-level rules by platform team	...
2	User (~/.claude/CLAUDE.md)	Personal preferences	...
3	Project (CLAUDE.md)	Shared team conventions	...
4	Local (CLAUDE.local.md)	Personal repo-specific notes	...
Open artifact
All four locations stack together at launch.

2. Hard Rules vs. Guidance ⚠️ Focus Area
Table



#


Aspect


CLAUDE.md (Guidance)


...


1	Nature	Polite request, soft convention	...
2	Reliability	Can be missed as file grows	...
3	Example	"Prefer named exports"	...
4	When to use	Conventions, style preferences	...
Open artifact
Key takeaway: If a rule must never be broken, put it in a hook, not CLAUDE.md.

3. Import Syntax ⚠️ Focus Area
Table



#


Key Point


Details


1	Syntax	@.claude/conventions/code-style.md
2	NOT this	import("path") or #include "path"
3	Purpose	Organization and readability only
4	Context load	Does NOT reduce it — everything loads up front at launch
5	Lazy loading?	No — imports are not lazy, all content loads immediately
Open artifact
4. Rule Writing Best Practices
Table



#


Principle


❌ Bad


...


1	Be specific and checkable	"Follow best practices for API routes"	...
2	Name the replacement	"Don't use default exports"	...
3	Word plainly	"IMPORTANT: YOU MUST always..."	...
4	Avoid emphasis	"NEVER do X!!!"	...
Open artifact
Why no shouting? Words like "IMPORTANT" and "YOU MUST" mostly cause Claude to over-apply the rule, not follow it better.

5. Maintenance Mindset ⚠️ Focus Area
Table



#


Key Point


Details


1	Treat as	Living code — not a static config file
2	When Claude does wrong	It's a bug report against your CLAUDE.md
3	NOT this	Not a Claude bug, not a hooks issue
4	Fix method	Tell Claude: "Add that to the CLAUDE.md file"
5	Philosophy	Update the file as a bug fix rather than manually correcting errors repeatedly
Open artifact
6. Quick Reference Checklist
Table



#


Action


Why


1	✅ Keep CLAUDE.md lean	Fewer rules = more reliably followed
2	✅ Move hard rules to hooks	Hooks enforce; CLAUDE.md suggests
3	✅ Organize with imports	Readability only — context stays the same
4	✅ Make rules specific and checkable	Vague rules are the #1 reason rules fail
5	✅ Name replacements, not just bans	Claude needs to know what TO do
6	✅ Word plainly, no shouting	Emphasis causes over-application
7	✅ Revise when Claude errs	Treat mistakes as CLAUDE.md bugs
Open artifact
7. Quiz Focus Areas (Q4, Q8, Q10, Q18)
Table



#


Question


What I Got Wrong


...


1	Q4: Hook vs. CLAUDE.md difference	Said hooks run after actions	...
2	Q8: --bare flag behavior	Said only imports load	...
3	Q10: Import syntax	Chose import("path")	...
4	Q18: When Claude does wrong	Said it means hooks are broken	...
Open artifact
Source: Claude Code in Action — "A CLAUDE.md That Follows"
