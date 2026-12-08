# 📌 Code review best practices
*December 08, 2026 · Daily Dev Insight*

## 🧠 Overview

Code review is not a gate; it's a conversation about risk. The best reviews aren't hunting for typos or arguing about brace style (that's what linters are for). They answer one question: *"Will this change make the system easier or harder to change six months from now?"* Bugs get caught along the way, but the real payoff is shared context, a consistent design, and fewer "who wrote this?" mysteries.

Most review pain comes from process, not people. Giant pull requests get rubber-stamped because nobody can hold 2,000 lines in their head. Vague comments like "this feels off" stall authors. Slow turnaround quietly destroys momentum. The fix is mostly mechanical: keep changes small, automate the boring stuff, and treat review latency as a team metric just like build time.

Be opinionated about what reviewers should spend attention on: correctness, design, tests, and failure modes first; naming and style last. If a human is commenting on formatting, your tooling has failed. And remember the author is not their code. Phrase feedback as questions or concrete suggestions, and explain the *why*.

## 💡 Key Concepts

- **Small PRs win.** Aim for under ~400 changed lines. Review quality drops sharply beyond that, and big diffs hide big bugs.
- **Automate the nitpicks.** Formatters, linters, type checkers, and CI should block style issues before a human ever looks.
- **Review for risk, not preference.** Label comments as `blocking`, `suggestion`, or `nit` so authors know what actually matters.
- **Respond fast.** Aim for a first response within one business day. Slow reviews cause context loss and merge conflicts.
- **Reviewing is teaching and learning.** Ask questions, praise good solutions, and link to docs instead of just asserting rules.

## 🐍 Python Example

A small script that flags oversized PRs and risky changes (source changes without test changes) by inspecting a git diff. Drop it into CI as a pre-review check.

```python
import subprocess
import sys

MAX_LINES = 400  # beyond this, review quality drops

def changed_files(base: str = "origin/main") -> dict[str, int]:
    """Return {filename: lines_changed} using git numstat."""
    out = subprocess.run(
        ["git", "diff", "--numstat", f"{base}...HEAD"],
        capture_output=True, text=True, check=True,
    ).stdout
    stats = {}
    for line in out.splitlines():
        added, removed, name = line.split("\t", 2)
        if added == "-":  # binary file, skip
            continue
        stats[name] = int(added) + int(removed)
    return stats

def is_test(path: str) -> bool:
    return "test" in path.lower()

def main() -> int:
    stats = changed_files()
    total = sum(stats.values())
    src = [f for f in stats if f.endswith(".py") and not is_test(f)]
    tests = [f for f in stats if is_test(f)]

    warnings = []
    if total > MAX_LINES:
        warnings.append(f"PR changes {total} lines (limit {MAX_LINES}). Consider splitting it.")
    if src and not tests:
        warnings.append(f"{len(src)} source file(s) changed but no tests were touched.")

    for w in warnings:
        print(f"⚠️  {w}")
    if not warnings:
        print(f"✅ PR looks reviewable ({total} lines, {len(tests)} test file(s)).")
    return 1 if warnings else 0

if __name__ == "__main__":
    sys.exit(main())
```

## 🟨 JavaScript Example

A tiny helper that parses review comment prefixes (the "conventional comments" style) and decides whether a PR can merge. Runs on Node 18+.

```javascript
// Conventional-comment labels: blocking items must be resolved before merge.
const LABELS = ["blocking", "suggestion", "nit", "question", "praise"];

function parseComment(text) {
  // Matches e.g. "blocking: this leaks a connection on error"
  const match = text.match(/^(\w+):\s*(.+)$/s);
  if (match && LABELS.includes(match[1].toLowerCase())) {
    return { label: match[1].toLowerCase(), body: match[2].trim() };
  }
  // Unlabelled comments default to "question" so authors aren't blocked by ambiguity
  return { label: "question", body: text.trim() };
}

function summarize(comments) {
  const parsed = comments.map(parseComment);
  const counts = Object.fromEntries(LABELS.map((l) => [l, 0]));
  for (const c of parsed) counts[c.label]++;

  return {
    counts,
    canMerge: counts.blocking === 0,
    blockers: parsed.filter((c) => c.label === "blocking").map((c) => c.body),
  };
}

// Example usage
const review = [
  "blocking: retry loop has no backoff, will hammer the API on failure",
  "nit: rename `d` to `duration`",
  "praise: nice use of a table-driven test here",
  "Why not reuse the existing cache helper?",
];

const result = summarize(review);
console.log(result.counts);
console.log(result.canMerge ? "✅ Ready to merge" : "⛔ Blockers:", result.blockers);
```

## ⚖️ When To Use / When To Avoid

| Situation | Verdict |
|---|---|
| Production code, shared libraries, security-sensitive paths | ✅ Always do a full review |
| Onboarding new teammates | ✅ Reviews double as mentoring |
| Cross-team API or schema changes | ✅ Get reviewers from both sides |
| Throwaway prototypes and spikes | ⚠️ Light touch; don't polish what you'll delete |
| Auto-generated code or lockfile bumps | ⚠️ Review the generator or config, not the output |
| Using review to enforce style | ❌ Automate it instead |
| Waiting on a single "gatekeeper" reviewer | ❌ Spread ownership to avoid bottlenecks |

## 📚 Further Reading

- [Google Engineering Practices: The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html), the clearest statement of what reviewers should optimize for
- [GitHub Docs: About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
- [Conventional Comments](https://conventionalcomments.org/), a lightweight labeling standard for review feedback
- [Python docs: subprocess](https://docs.python.org/3/library/subprocess.html), for building your own review automation
- [Microsoft Research: Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*