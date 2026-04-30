# README Refresh Design

Date: 2026-04-30

## Goal

Refresh the profile README so it reads like a clean English-first developer dashboard. The page should quickly explain who EmptyDust/fengling is, what they are focused on, what they build with, and where to find their work, while keeping automated GitHub and WakaTime statistics useful but secondary.

## Approved Direction

Use the "Signal-first dashboard" layout:

1. Hero section with a concise identity line: "Hi, I'm EmptyDust / fengling".
2. Short English intro describing a Shanghai-based student interested in AI, systems, and practical tools.
3. Compact badges for focus areas and tools.
4. A small "Current Focus" section for Deep Learning, Multi-Agent systems, Python/Java/C++ fundamentals, and a SUEP helper.
5. A "Tech Stack" section with language/tool badges.
6. Blog and contact links in a compact section.
7. GitHub stats cards after the human introduction.
8. WakaTime development metrics in a collapsible details block.
9. Preserve the existing anime-style header image at the top of the README.

## Content Rules

- Use English as the primary language.
- Keep the copy concise and scannable.
- Preserve existing contact links and blog URL unless they are intentionally removed later.
- Keep ACGN and Weiqi as personal interests, but make them secondary to the developer profile.
- Do not add generated artwork, custom SVG banners, or new runtime dependencies.
- Keep the existing header image URL: `https://bu.dusays.com/2025/03/21/67dc3ca22d617.jpg`.

## WakaTime Compatibility

The workflow updates content between:

```md
<!--START_SECTION:waka-->
<!--END_SECTION:waka-->
```

The implementation must preserve those markers exactly. It may move the entire WakaTime section into a cleaner collapsible block, but it must not rely on manual edits inside the generated section because future workflow runs will overwrite that content.

## Verification

Before committing the implementation:

1. Confirm the README still contains exactly one `START_SECTION:waka` marker and one `END_SECTION:waka` marker.
2. Confirm the GitHub stats image URLs still target the `emptydust` username.
3. Confirm Markdown structure is readable with balanced `<details>` tags.
4. Run `git diff --check`.
5. Inspect the final README diff for accidental edits inside generated metrics beyond wrapper placement.
