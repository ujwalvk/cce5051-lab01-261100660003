# Lab 01 · Git in practice: summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists the ones you missed.
- Paste REAL output from your terminal inside the ```text blocks. Trim long output, but don't edit it.
- "In your own words" answers: 2 to 4 sentences that explain why, not only what.
- Commit this file as you go, with a message such as: docs(summary): add step 2
-->

- **Name:** Ujwal
- **ID:** 261100660003
- **Repository:** https://github.com/ujwalvk/cce5051-lab01-261100660003<!-- https://github.com/<your-username>/cce5051-lab01-<your-id> -->
- **Git version:**  2.50.1.windows.1<!-- output of: git --version -->

---

## Step 1 · Commits that tell a story

**`git log --oneline` after step 1:**

```text
39e3d5a (HEAD -> main, origin/main, origin/HEAD) docs(summary): add step 1
d3b2ccc chore:ignore env files
89193e7 feat(events): add the open source sprint
78a2263 fix(events): correct the hackathon title
9d26c45 Initial commit
```
**`git diff` and `git diff --staged` both showed something different. In your own words, what does each one compare?**
| Command | What it compares |
|---|---|
| `git diff` | Compares the working directory with the staging area. It shows changes that have not yet been staged using `git add`. |
| `git diff --staged` | Compares the staging area with the last commit (`HEAD`). It shows changes that have been staged but not yet committed. |

---

## Step 2 · A commit hook the whole team shares

**What the hook did with each message:**

| Message | Result |
|---|---|
| `added new event` | **Refused** – Does not follow the required commit message format. |
| `Feat: add an event` | **Refused** – Commit type must be lowercase. |
| `feat(events): add a long list of every single event that the cloud club is planning for this term` | **Refused** – Subject exceeds the 72-character limit. |
| `fix(events): sort events by day` | **Accepted** – Follows the required commit message format. |

**`git ls-files -s .githooks`:**

```text
100755 e1e99d3ea25f3f8434216868d116e6870f97dfbc 0       .githooks/commit-msg
100755 2ad641e26e77b20a649455db5cb4717afbd69cfb 0       .githooks/pre-commit
```
**In your own words: why does a teammate who clones your repository not get your hooks automatically, and what one command do they need to run?**
Git does not automatically enable hooks when someone clones a repository, even though the hook files are present in the repository. Each teammate must configure Git to use the shared hooks directory. They need to run `git config core.hooksPath .githooks` once after cloning.

## Step 3 · A teammate pushes first

**The error `git push` printed when it was rejected:**

```text
TODO
```

**The conflict as Git left it in `events.py` (with the marker lines):**

```text
TODO
```

**`git log --oneline --graph -5` after you pushed the merge:**

```text
TODO
```

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**
TODO

## Step 4 · A pull request

**Link to your merged pull request:** TODO

**Who reviewed it, and what did they ask for?** TODO

**`git log --oneline --graph -5` on main after `git pull`:**

```text
TODO
```

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

```text
TODO
```

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
TODO

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
TODO

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text
TODO
```

---

## If you finished early (optional)

<!-- Delete this section if you did not do it. -->

**Stretch A · main is protected. The error a direct `git push` to main printed:**

```text
TODO
```

**Stretch B · the commit `git revert` made, and why revert suits a branch others already pulled:**
TODO

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
TODO
