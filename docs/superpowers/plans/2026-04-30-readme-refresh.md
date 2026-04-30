# README Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the current profile README with an English-first signal-first developer dashboard while preserving WakaTime auto-update markers.

**Architecture:** This is a single-file documentation change. `README.md` owns all visible profile content, while `.github/workflows/main.yml` continues to update only the WakaTime block between the existing markers.

**Tech Stack:** Markdown, GitHub profile README image badges, GitHub Actions WakaTime markers.

---

### Task 1: Refresh README Layout

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace static README wrapper content**

Replace the current README with this structure:

```md
<div align="center">

# Hi, I'm EmptyDust / fengling

Shanghai-based student building practical tools and exploring AI systems.

[![Blog](https://img.shields.io/badge/Blog-emptydust.com-111827?style=flat-square&logo=firefoxbrowser&logoColor=white)](https://www.emptydust.com/)
[![Email](https://img.shields.io/badge/Email-yuxiubai2024%40foxmail.com-2563eb?style=flat-square&logo=gmail&logoColor=white)](mailto:yuxiubai2024@foxmail.com)
[![Gmail](https://img.shields.io/badge/Gmail-fenglingyexing%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:fenglingyexing@gmail.com)

</div>

## Current Focus

- Deep Learning and Multi-Agent systems
- Flutter and Golang app development
- A helper website for SUEP students
- Competitive programming with C++

## Tech Stack

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

## About

I also enjoy ACGN and Go. The name EmptyDust comes from an old Chinese online name; it roughly means not overthinking too much. You can call me fengling.

## GitHub Snapshot

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=emptydust&show_icons=true&count_private=true&include_all_commits=true&line_height=21&bg_color=0,EC6C6C,FFD479,FFFC79,73FA79&theme=graywhite&locale=en" alt="EmptyDust GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=emptydust&hide_title=true&hide_border=true&layout=compact&bg_color=0,73FA79,73FDFF,D783FF&theme=graywhite&locale=en" alt="EmptyDust top languages" />
</div>

<details>
<summary>Development Metrics</summary>

<!--START_SECTION:waka-->
Keep the current generated metrics block from the existing README between these two marker comments.
<!--END_SECTION:waka-->

</details>
```

- [ ] **Step 2: Preserve generated WakaTime content**

When replacing the README, keep the existing content currently between `<!--START_SECTION:waka-->` and `<!--END_SECTION:waka-->` instead of replacing it with the explanatory line shown in Step 1.

- [ ] **Step 3: Verify Waka markers**

Run:

```bash
rg -n "START_SECTION:waka|END_SECTION:waka" README.md
```

Expected: exactly two lines, one `START_SECTION:waka` and one `END_SECTION:waka`.

- [ ] **Step 4: Verify GitHub stats username**

Run:

```bash
rg -n "github-readme-stats.*username=emptydust" README.md
```

Expected: two matching image URLs.

- [ ] **Step 5: Verify details tags are balanced**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
text = Path("README.md").read_text()
assert text.count("<details>") == text.count("</details>")
print("details tags balanced")
PY
```

Expected: `details tags balanced`.

- [ ] **Step 6: Check diff whitespace**

Run:

```bash
git diff --check
```

Expected: no output and exit code 0.

- [ ] **Step 7: Commit implementation**

Run:

```bash
git add README.md
git commit -m "Refresh profile README"
```

Expected: commit succeeds with only `README.md` modified.
