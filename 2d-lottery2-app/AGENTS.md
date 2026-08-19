<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.





# 1. Project Overview

This repository contains the 2D Lottery application.

The project documentation under:

Project/Documentations/

is the primary functional and technical reference for implementation.

Agents MUST read the relevant documentation before modifying related functionality.

---

# 2. Source of Truth

The official repository is:

kzo7262025/2D-Second

The GitHub repository is the source of truth for project source code and version history.

Do not create an unrelated repository or alternate source of truth for this project.

---

# 3. Documentation Rules

Before implementing a feature:

1. Read the relevant documentation.
2. Inspect the existing implementation.
3. Identify affected modules.
4. Confirm that the proposed implementation follows documented requirements.

If code behavior and documentation conflict:

- Do not silently change business rules.
- Identify the conflict.
- Follow the documented requirement unless an authorized decision changes it.
- Update documentation when the approved implementation changes the specification.

---

# 4. Repository Structure

The main application is located under:

2d-lottery2-app/

Important areas include:

- src/              Application source
- public/           Static assets
- Project/          Project documentation
- package.json      Dependencies and scripts
- package-lock.json Locked dependency versions
- AGENTS.md         Agent instructions

Do not introduce unnecessary structural changes.

---

# 5. Git Rules

## Main Branch

`main` is the stable integration branch.

Agents SHOULD use a dedicated branch for feature or fix work.

Examples:

- feature/wallet-foundation
- feature/authentication
- feature/betting-flow
- fix/session-validation
- docs/github-agent-rules

Do not force-push to `main`.

---

# 6. Commit Rules

Commits MUST represent a logical change.

Preferred format:

type: short description

Examples:

feat: add wallet service foundation
fix: prevent duplicate bet submission
docs: update wallet specification
refactor: simplify authentication service
test: add wallet transaction tests
chore: update dependencies

Avoid vague commit messages such as:

- update
- changes
- test
- fix
- latest
- final

---

# 7. Change Scope

Agents MUST keep changes within the requested task scope.

Do not modify unrelated modules, files, architecture, or business rules.

Before committing:

- inspect git status
- inspect git diff
- verify changed files
- remove unintended changes

---

# 8. Pull Request Rules

Feature and fix work SHOULD be submitted through a Pull Request.

A PR should contain:

- Summary
- Technical changes
- Files/modules changed
- Testing performed
- Potential risks
- Breaking changes
- Database migration requirements

---

# 9. Testing Rules

Before completing a task, run the appropriate validation.

At minimum, when applicable:

- lint
- type checking
- unit tests
- integration tests
- build

Do not claim a test passed unless it was actually executed.

---

# 10. Security Rules

Never commit:

- API keys
- access tokens
- passwords
- database credentials
- JWT secrets
- private keys
- Telegram bot tokens
- production credentials
- `.env` files containing secrets

Use environment variables and `.env.example` where appropriate.

---

# 11. Dependency Rules

Before adding a dependency:

1. Check whether an existing dependency already provides the required functionality.
2. Confirm compatibility.
3. Keep dependency additions minimal.
4. Update package-lock.json consistently.

Do not add unnecessary packages.

---

# 12. Database Rules

Database changes MUST be handled through controlled migrations.

Agents MUST NOT:

- silently modify production data
- delete production tables
- introduce destructive migrations without approval
- bypass the database access layer

Every schema change must be documented and reversible where practical.

---

# 13. Financial Safety Rules

The following areas are HIGH RISK:

- Wallet
- Balance
- Deposit
- Withdrawal
- Betting transaction
- Settlement
- Commission
- Financial ledger

Agents MUST preserve transactional integrity.

Do not:

- directly modify balances without a ledger/transaction record
- bypass authorization
- introduce non-atomic financial operations
- silently change financial business rules
- remove auditability

Financial changes require careful testing and review.

---

# 14. Betting Rules

Betting logic MUST follow the documented Business Rules & Betting Rules Specification.

Agents MUST NOT invent:

- odds
- payout rules
- bet limits
- settlement rules
- cancellation rules
- result rules

If a required rule is missing, report the gap instead of inventing business behavior.

---

# 15. Authentication & Authorization

Authentication and authorization MUST follow the documented specification.

Agents MUST:

- validate authenticated identity
- enforce role permissions
- protect privileged operations
- avoid trusting client-provided roles or permissions
- protect sensitive endpoints

Admin and Agent operations require explicit authorization checks.

---

# 16. Destructive Operations

Without explicit authorization, Agents MUST NOT use destructive operations such as:

git reset --hard
git clean -fd
git push --force
git push --force-with-lease
git branch -D

Agents MUST NOT delete important project files or Git history without approval.

---

# 17. Environment Rules

Do not commit environment-specific secrets.

Use:

.env.example

for configuration templates.

Local and production configuration MUST remain separate.

---

# 18. Documentation Update Rules

If implementation changes:

- API behavior
- database structure
- architecture
- security behavior
- business rules
- wallet behavior
- betting behavior
- authentication behavior

the relevant documentation MUST be reviewed and updated when appropriate.

---

# 19. Agent Workflow

Every task should follow:

1. Read AGENTS.md
2. Read relevant documentation
3. Inspect existing code
4. Identify affected files
5. Create an implementation plan
6. Implement the change
7. Run validation
8. Review git diff
9. Review security impact
10. Commit the change
11. Push or create a PR
12. Report the result

---

# 20. Agent Reporting

After completing a task, report:

Task:
What was requested.

Implementation:
What was changed.

Files:
Files added, modified, or deleted.

Testing:
Commands/tests executed and their results.

Git:
Branch, commit, and PR information.

Risks:
Known limitations or risks.

Documentation:
Documentation updated or not required.

---

# 21. General Principle

Agents may implement code, but MUST protect:

- project integrity
- Git history
- security
- financial correctness
- business rules
- documentation consistency
- auditability

When uncertain, inspect the documentation and existing code before making assumptions.

Do not invent business requirements.

        
<!-- END:nextjs-agent-rules -->
