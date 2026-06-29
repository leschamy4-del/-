# Folder Organization Plan

## Purpose

This document defines how to reorganize the user's local Codex-related workspaces and project folders.

The goal is to separate:

- Global Codex rules and reusable capabilities.
- The Codex workbench for methods, templates, skills, and plugins.
- Real business/content projects.
- External reference repositories cloned from GitHub.

## Recommended Top-Level Structure

```text
/Users/zhumeidan/Documents/
  00_Codex工作台/
    README.md
    docs/
    templates/
    skills/
    plugins/
    project-index.md

  10_业务项目/
    智能风险评估项目/
    智能应急处置预案审查和编制/
    智能生产预案生成项目/

  20_内容与课程项目/
    课程设计与材料制作/
    视频制作/

  30_Codex与AI工具/
    codex 知识库+自媒体项目/
    插件安装项目/

  90_外部参考仓库/
    Office-PowerPoint-MCP-Server/
    ai-workflow/
    baoyu-design/
```

## Global Codex Layer

These should live outside individual projects:

```text
/Users/zhumeidan/.codex/AGENTS.md
/Users/zhumeidan/.agents/skills/
/Users/zhumeidan/.agents/plugins/
```

Use this layer for:

- Personal global Codex collaboration rules.
- Reusable skills that should work in every project.
- Personal plugin marketplaces.
- Cross-project defaults.

## Project Layer

Each real project should keep its own folder and may contain:

```text
AGENTS.md
README.md
docs/
src/
.agents/skills/
.codex/
```

Use project-level files only for rules and context specific to that project.

## Proposed Migration Map

| Current folder | Proposed destination | Notes |
| --- | --- | --- |
| `/Users/zhumeidan/Documents/智能风险评估项目` | `/Users/zhumeidan/Documents/10_业务项目/智能风险评估项目` | Git repo, no commits yet. Move carefully. |
| `/Users/zhumeidan/Documents/智能应急处置预案审查和编制` | `/Users/zhumeidan/Documents/10_业务项目/智能应急处置预案审查和编制` | Git repo, many untracked files. Move carefully. |
| `/Users/zhumeidan/Documents/智能生产预案生成项目` | `/Users/zhumeidan/Documents/10_业务项目/智能生产预案生成项目` | Git repo with modified files. Move carefully. |
| `/Users/zhumeidan/Documents/课程设计与材料制作` | `/Users/zhumeidan/Documents/20_内容与课程项目/课程设计与材料制作` | Git repo with many changes. Move carefully. |
| `/Users/zhumeidan/Documents/视频制作` | `/Users/zhumeidan/Documents/20_内容与课程项目/视频制作` | Currently contains this organization plan and AGENTS.md. |
| `/Users/zhumeidan/Documents/codex 知识库+自媒体项目` | `/Users/zhumeidan/Documents/30_Codex与AI工具/codex 知识库+自媒体项目` | Git repo with untracked scripts. |
| `/Users/zhumeidan/Documents/插件安装项目` | `/Users/zhumeidan/Documents/30_Codex与AI工具/插件安装项目` | Git repo, no commits yet; contains cloned plugin/tool repos. |
| `/Users/zhumeidan/Documents/GitHub/Office-PowerPoint-MCP-Server` | `/Users/zhumeidan/Documents/90_外部参考仓库/Office-PowerPoint-MCP-Server` | External GitHub clone. |
| `/Users/zhumeidan/Documents/GitHub/ai-workflow` | `/Users/zhumeidan/Documents/90_外部参考仓库/ai-workflow` | External GitHub clone. |
| `/Users/zhumeidan/Documents/GitHub/baoyu-design` | `/Users/zhumeidan/Documents/90_外部参考仓库/baoyu-design` | External GitHub clone. |

## Move Safety Rules

Before moving existing folders:

- Check Git status for each folder.
- Do not move folders during an active build, render, or dev server session.
- Move one category at a time.
- After moving, update Codex trusted workspace entries if needed.
- Re-open Codex from the new folder path when working in that project.
- Do not delete old folders until the new paths are verified.

## Suggested Execution Order

1. Create the top-level category folders.
2. Create `/Users/zhumeidan/Documents/00_Codex工作台`.
3. Write a project index in `00_Codex工作台/project-index.md`.
4. Copy the current general `AGENTS.md` content into `/Users/zhumeidan/.codex/AGENTS.md` as a global rule.
5. Move low-risk external reference repositories first.
6. Move real projects one by one after confirming Git status.
7. Refresh Codex trusted workspace paths.
8. Confirm each moved project can still open and run.

## Pending User Confirmation

Before moving folders, confirm:

- Whether the proposed category names are acceptable.
- Whether `视频制作` should remain a real project or become part of the Codex workbench.
- Whether external GitHub clones should be moved out of `Documents/GitHub`.
- Whether current project-level `AGENTS.md` should become global `~/.codex/AGENTS.md`.
