# 🎯 DSA Mastery System — SDE-1 Interview Prep

> A single, self-contained Excel workbook that turns 45 days into an interview-ready DSA foundation. **Pattern-first, not problem-count-first.** Built for SDE-1 / new-grad / early-career roles — not competitive programming.

[![Made with Excel](https://img.shields.io/badge/format-.xlsx-217346)](#-download)
[![Problems](https://img.shields.io/badge/problems-168-2E5AAC)](#-whats-inside)
[![Plan](https://img.shields.io/badge/plan-45%20days-5B3FA6)](#-the-45-day-flow)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 📋 Table of contents

- [Why this exists](#-why-this-exists)
- [Download](#-download)
- [Quick start (3 steps)](#-quick-start-3-steps)
- [What's inside](#-whats-inside)
- [The 45-day flow](#-the-45-day-flow)
- [How the tracking works](#-how-the-tracking-works)
- [The mastery ladder](#-the-mastery-ladder)
- [Who it's for](#-who-its-for)
- [FAQ](#-faq)
- [Honest disclaimers](#-honest-disclaimers)
- [Contributing](#-contributing)
- [License](#-license)

---

## 💡 Why this exists

Most people "grind LeetCode" by solving random problems until something sticks. That's slow and it doesn't transfer to **unseen** problems in a real interview.

This system is built on one idea: **interviews test pattern recognition, not memorized solutions.** So instead of 500 random problems, you get **168 carefully ordered ones** that each teach a reusable pattern, plus the scaffolding to actually internalize those patterns — a day-by-day plan, spaced repetition, concept-combining checkpoints, and pattern-hidden mock questions.

Everything lives in **one Excel file**. No app, no login, no subscription. Open it and go.

---

## 📥 Download

1. Click **`workbook/DSA_Mastery_System_SDE1.xlsx`** above (or use the green **Code → Download ZIP** button for the whole repo).
2. Open it in **Excel**, **Google Sheets** (File → Import → Upload), **LibreOffice Calc**, or **Numbers**.
3. Start on the **START HERE** tab.

> 💚 **Tip:** If you use Google Sheets, the dropdowns and the live dashboard formulas all carry over. After importing, make your own copy so your progress saves.

---

## 🚀 Quick start (3 steps)

| Step | Do this |
|------|---------|
| **1. Plan** | Open **45-DAY PLAN**. It tells you exactly which problems to solve each day. Don't improvise the order — prerequisites matter. |
| **2. Solve & track** | Open **Problem Database**, find today's problems, click the link, solve. Set the **Status** dropdown to `In Progress` / `Solved`. The **Dashboard** updates itself. |
| **3. Revise** | Each problem has **Rev D1 / D7 / D30** columns. Re-solve on that schedule and grade yourself. This is what makes it *stick*. |

That's the whole loop. Everything else is support material for when you're stuck or want to go deeper.

---

## 📦 What's inside

**15 interconnected sheets, 168 problems, 0 formula errors.**

| # | Sheet | What it gives you |
|---|-------|-------------------|
| 1 | **START HERE** | How to use the workbook + legend for every convention |
| 2 | **DASHBOARD** | Live progress: solved/remaining, % by difficulty, list coverage, per-topic completion — auto-updates from your Status column |
| 3 | **45-DAY PLAN** | Day-by-day schedule (~3–5 problems/day) with checkpoints, reviews, and mock days baked in |
| 4 | **CURRICULUM** | 25 phases — what each concept is, why it exists, the intuition, recognition signals, common mistakes, complexity |
| 5 | **PATTERN RECOGNITION** | 18 patterns mapped to the **trigger words** that reveal them in a problem statement |
| 6 | **Problem Database** | The master tracker — 168 problems, ~24 columns each (lists, company frequency, prereqs, clues, revision, status, notes), live links + dropdowns |
| 7 | **TOP 50 (2 WEEKS)** | ROI-ranked shortlist if you're short on time |
| 8 | **TOP 100 (30 DAYS)** | The next tier up — covers the vast majority of SDE-1 rounds |
| 9 | **MASTERY JOURNEYS** | 35 keystone problems, each walked **brute force → why it fails → optimization → pattern → complexity → insight → takeaway** |
| 10 | **CHECKPOINTS** | 24 concept-*combining* gates (3 per topic group) — pass them before moving on |
| 11 | **MOCK INTERVIEWS** | 30 **pattern-hidden** prompts with a cover-able answer key — train recognition under pressure |
| 12 | **ALGORITHMS** | 16 reusable templates (Kadane, sliding window, binary search, DFS/BFS, topo sort, union-find, DP, knapsack, LIS/LCS…) |
| 13 | **C++ STL** | 12 containers — declaration, key ops, complexity, interview usage |
| 14 | **DSA THEORY** | 6 "when do I use A vs B?" trade-off comparisons interviewers love to ask |
| 15 | **REVISION SYSTEM** | The spaced-repetition rationale + the 4-rung mastery ladder |

**The problem set at a glance**

| Metric | Count |
|--------|-------|
| Total problems | **168** |
| Easy / Medium / Hard | **47 / 108 / 13** (≈28% / 64% / 8%) |
| Distinct topics | **24** (Arrays → Advanced DP) |
| Blind 75 covered | **76** |
| NeetCode 150 covered | **133** |
| Grind 75 covered | **70** |

---

## 🗓️ The 45-day flow

The plan is grouped into weekly themes that build on each other:

```
Week 1   Linear            Arrays · Strings · Hashing
Week 2   Windows           Two Pointers · Sliding Window · Prefix Sum
Week 3   Search & Linear   Binary Search · Stack · Monotonic Stack · Queue · Linked List
Week 4   Hierarchical      Trees · BST · Heap / Priority Queue
Week 5   Recursion         Backtracking · Recursion · Intervals · Greedy
Week 6   Graphs & DP       Graphs · BFS · DFS · Topo Sort · Union Find · Dynamic Programming
Week 7   Polish            Advanced DP · full mock loops · rapid pattern drills
```

Checkpoint and mock days sit between groups so you consolidate before piling on new material.

---

## ✅ How the tracking works

The **Problem Database** is the engine. Two dropdown columns drive everything:

- **Status** → `Not Started` / `In Progress` / `Solved`
  The Dashboard's counts, percentages, and per-topic bars all read from this.
- **Rev D1 / D7 / D30** → `Pending` / `Hints` / `No-Hints` / `Can Explain` / `Pattern<30s`
  Log how well each revision pass went.

You never touch a formula. Set the dropdowns; the Dashboard reflects reality.

> If numbers ever look stale in desktop Excel, press **F9** (recalculate) or reopen the file.

---

## 🪜 The mastery ladder

Solving a problem once isn't learning it. Grade every solved problem honestly:

| Rung | You can… | Interview-ready? |
|------|----------|------------------|
| 1 | Solve **with hints** | ❌ first contact only |
| 2 | Solve **without hints** | ⚠️ getting there |
| 3 | **Explain** it out loud (brute → why it fails → optimal → complexity) | ✅ this is the communication bar |
| 4 | **Recognize the pattern in < 30s** | 🏆 the real goal — lets you solve *unseen* problems |

Rung 4 is the whole point. Everything in the workbook is engineered to push you there.

---

## 👤 Who it's for

✅ **Good fit**
- New-grad / SDE-1 / early-career candidates
- Full-stack or backend devs comfortable writing basic code who haven't done structured DSA
- Anyone with a fixed runway (4–8 weeks) who wants a *plan*, not a pile of links

❌ **Not the goal here**
- Competitive programming (Codeforces / ICPC) — this excludes segment trees, suffix arrays, network flow, heavy math, etc. by design
- Senior / system-design-heavy loops (DSA is only one piece of those)

---

## ❓ FAQ

**Do I need to know C++?**
No. The templates and STL sheet use C++ because it's common in interviews, but every problem is language-agnostic — solve in Python, Java, JS, Go, whatever. The *patterns* are what transfer.

**Can I use this in Google Sheets?**
Yes. File → Import → Upload the `.xlsx`. Dropdowns and dashboard formulas work. Make your own copy so progress saves.

**168 problems in 45 days — is that realistic?**
That's ~4/day with built-in lighter checkpoint/review days. It's intense but doable. If your runway is shorter, work the **TOP 50** or **TOP 100** sheets instead — they're pre-ranked by ROI.

**The company frequency tags — are those official?**
No (see disclaimers). They're prioritization heuristics, not leaked data.

**I'm totally new and Day 1 already feels hard.**
Read the matching **CURRICULUM** phase and **PATTERN RECOGNITION** row *before* solving, and lean on **MASTERY JOURNEYS** for the keystone problems. The point isn't to solve instantly — it's to learn the reasoning.

---

## ⚠️ Honest disclaimers

- **Company frequency** (Amazon/Microsoft/Google/etc.) and **list memberships** (Blind 75 / NeetCode 150 / Grind 75) are **best-effort heuristics for prioritization**, not official or scraped data. Use them to decide *what to do first*, not as ground truth.
- **In-depth brute→optimal write-ups** exist for the **35 keystone problems**. For the other ~133, use the per-problem *Question Clues* column and the **PATTERN RECOGNITION** sheet — the keystones are deliberately chosen as templates for their sibling problems.
- Problem links point to **leetcode.com**; LeetCode owns that content. This repo contains only the curriculum, ordering, and study scaffolding.

---

## 🤝 Contributing

Improvements welcome — this gets better with real interview feedback. See **[CONTRIBUTING.md](CONTRIBUTING.md)**. Good first contributions:

- Corrections to a problem's pattern, prerequisites, or difficulty
- Better recognition signals / clue words
- Additional mastery-journey write-ups for non-keystone problems
- Fixes to any list-membership or frequency tag with a source

Open an issue or a pull request. Keep changes in the spreadsheet consistent with the existing column structure so the Dashboard formulas keep working.

---

## 📄 License

[MIT](LICENSE) — free to use, copy, modify, and share. If it helps you land an offer, pass it forward. 🚀
