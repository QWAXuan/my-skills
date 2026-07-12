---
name: fgfr-daily
description: FGFR日报 — PubMed FGFR基因×FGFR抑制剂×肿瘤文献自动检索与日报生成系统
---

# FGFR日报 Skill

本 Skill 管理 **FGFR日报** 项目：自动从 PubMed 检索 FGFR（成纤维细胞生长因子受体）与肿瘤相关的最新文献，生成 Markdown 日报并推送到 GitHub。

## 快速入口

| 做什么 | 命令 |
|--------|------|
| 立即跑一次日报 | `python "Project/.scripts/daily_pubmed_search.py"` |
| 指定日期跑 | `python "Project/.scripts/daily_pubmed_search.py" --date=2026-07-12` |
| 试跑（不推 GitHub） | `python "Project/.scripts/daily_pubmed_search.py" --dry-run` |
| 查看最新日报 | `cat "Project/YYYY-MM-DD.md"`（替换为当天日期） |
| 查看运行日志 | `cat "Project/.scripts/daily_run.log"` |
| 查看检索策略 | `cat "Project/.scripts/SEARCH_STRATEGY.md"` |

## 项目结构

```
D:/Software/CluadeCode/
├── Project/
│   ├── .scripts/
│   │   ├── daily_pubmed_search.py   # 主脚本（Python 3.12）
│   │   ├── run_daily_search.sh       # Shell 启动器
│   │   ├── SEARCH_STRATEGY.md        # 检索策略文档
│   │   ├── daily_run.log             # 运行日志
│   │   └── .last_run_date            # 上次运行日期标记
│   ├── YYYY-MM-DD.md                 # 日报文件（按日期命名）
│   └── ...
├── .claude/
│   ├── skills/fgfr-daily/SKILL.md   ← 本文件
│   └── settings.json                 # 含 SessionStart 钩子自动运行
└── ...
```

## 自动运行机制

项目通过 `.claude/settings.json` 的 `SessionStart` 钩子实现**每次启动 Claude Code 时自动运行一次**（每天最多一次，由 `.last_run_date` 控制）：

- **触发时机**：每次 Claude Code 启动
- **防重复**：检查 `.last_run_date` 是否等于当天日期
- **运行后**：标记当天已运行，避免同一日重复执行

## 检索策略

PubMed 检索式结构：
```
(FGFR基因 OR FGFR抑制剂) AND (肿瘤)
```

- **FGFR基因**（8 个词）：FGFR1-4, FGFRL1, FGFR, 全称 MeSH + [tiab]
- **FGFR抑制剂**（40+ 个词）：已上市 4 种 + 在研 20+ 种 + 通称
- **肿瘤**（27 个词）：MeSH + 各癌种变体
- **时间窗口**：`reldate=1`（前 1 天收录的文献）
- **最大返回**：100 篇

## 日报内容格式

每篇文献包含：
- 元数据表（作者、期刊、发表日期、DOI、PMID、PMC ID）
- 关键词 / MeSH 词
- 英文摘要（原文）
- 中文内容概述（调用翻译 API 自动生成）

**输出路径**：`Project/YYYY-MM-DD.md` + 推送到 GitHub 仓库 `daily/YYYY-MM-DD.md`

## GitHub 仓库

- **仓库**：`QWAXuan/FGFR_Cancer`
- **分支**：`master`
- **日报路径**：`daily/YYYY-MM-DD.md`

## 每日调度

可以通过 CronCreate 或 /loop 设置定时任务。当前自动运行依赖于 SessionStart 钩子（每次 Claude Code 启动时触发），如需在运行时定时跑也可以用：

```
/loop 24h Run FGFR日报 now
```

## 常见操作

### 1. 查看今日是否已运行
检查 `.last_run_date`：
```
Get-Content "Project/.scripts/.last_run_date"
```

### 2. 手动运行并查看输出
```
python "Project/.scripts/daily_pubmed_search.py"
```

### 3. 查看最新一期日报
```
Get-ChildItem "Project/20*.md" | Sort-Object Name -Descending | Select-Object -First 1 | Get-Content
```

### 4. 检查运行日志
```
Get-Content "Project/.scripts/daily_run.log"
```

### 5. 查看某一篇文献的详情
用 Read 工具打开对应的日报文件，或者打开 PubMed 链接查看原文。

## 环境依赖

- **Python 3.12**（路径：`C:/Users/yuxua/AppData/Local/Programs/Python/Python312/python.exe`）
- **gh CLI**（GitHub API 推送）
- **翻译 API**：通过 Claude Code 全局 settings.json 中的 `ANTHROPIC_AUTH_TOKEN` 调用 DeepSeek API
- **标准库**：urllib, xml.etree, json, base64, subprocess（无需 pip 安装额外包）
