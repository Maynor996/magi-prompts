# Awesome MAGI-2 & MAGI-2.5 Prompts

> 自动聚合 GitHub 上精选的 Sand.ai **MAGI-2** / **MAGI-2.5** 视频生成提示词仓库，每日同步更新、统一格式、去重索引。

🔗 **相关站点：** [https://norcanvas.com/](https://norcanvas.com/)

🕒 **最近更新：** `2026-12-31 06:48:12` (UTC) · ⏱️ 每日自动更新（北京时间 06:00）

## 📊 统计

| 指标 | 数量 |
| --- | ---: |
| 提示词总数（去重后） | **407** |
| MAGI-2 | 337 |
| MAGI-2.5 | 70 |
| 合并重复条目 | 192 |
| 聚合源数量 | 11 |

## 📚 快速浏览

- [MAGI-2 提示词目录（含全部图片与提示词）](catalog/MAGI-2.md)
- [MAGI-2.5 提示词目录（含全部图片与提示词）](catalog/MAGI-2.5.md)
- [结构化数据 data/prompts.json](data/prompts.json)（便于程序调用）
- [按模型拆分：MAGI-2](data/magi-2.json) · [MAGI-2.5](data/magi-2.5.json)

## 🖼️ 精选案例：图片 + 提示词

> 共 **0** 条附带预览图；下方直接展示精选图文，完整 407 条请进入上方目录。

### MAGI-2（展示 0 条）


---

### MAGI-2.5（展示 0 条）


---

## 🔗 聚合来源

| 来源 | 模型 | 条目数 | 说明 |
| --- | --- | ---: | --- |
| [awesome-magi-2-prompts](https://github.com/RaphaelAI-OpenLab/awesome-magi-2-prompts) | MAGI-2 | 141 | MAGI-2 提示词大全 |
| [magi-2-prompt-templates](https://github.com/Caho1/magi-2-prompt-templates) | MAGI-2 | 115 | MAGI 2 Prompts & Real Cases |
| [awesome-magi-2-prompts](https://github.com/BeatAPI/awesome-magi-2-prompts) | MAGI-2 | 52 | Awesome MAGI-2 Prompts |
| [awesome-magi-2-5-prompts](https://github.com/freebeatfit/awesome-magi-2-5-prompts) | MAGI-2.5 | 52 | Awesome MAGI-2.5 Prompts (52) |
| [magi-2-prompt-templates](https://github.com/Caho1/magi-2-prompt-templates) | MAGI-2 | 26 | MAGI 2 Starter Templates |
| [awesome-magi-2.5-use-cases-and-prompts](https://github.com/cheercheung/awesome-magi-2.5-use-cases-and-prompts) | MAGI-2.5 | 9 | Awesome MAGI-2.5 Use Cases and Prompts |
| [awesome-magi-2-5-prompts](https://github.com/BeatAPI/awesome-magi-2-5-prompts) | MAGI-2.5 | 6 | MAGI-2.5 Video Examples and Prompts |
| [magi-2.5](https://github.com/MoonXW/magi-2.5) | MAGI-2.5 | 3 | MAGI-2.5 Prompt Playbook |
| [awesome-magi-2](https://github.com/magi-2-ai/awesome-magi-2) | MAGI-2 | 2 | Awesome MAGI-2 (6-field templates & directing guide) |
| [magi-skills](https://github.com/SandAI-org/magi-skills) | MAGI-2 | 1 | MAGI-2 Prompt Guide (官方 Skill 示例) |

## 🏷️ 热门分类

| 分类 | 数量 |
| --- | ---: |
| `product-commercials` | 63 |
| `multi-shot-storytelling` | 27 |
| `omni-reference` | 25 |
| `anime-animation` | 17 |
| `audio-dialogue` | 17 |
| `animation` | 16 |
| `dialogue-lip-sync` | 15 |
| `commercial-ugc` | 14 |
| `action-single-take` | 13 |
| `comedy-skits` | 13 |
| `fantasy-surreal` | 13 |
| `fantasy` | 12 |
| `image-to-video` | 12 |
| `reference-driven` | 11 |
| `comedy` | 9 |
| `short-film` | 9 |
| `action` | 8 |
| `cinematic-animation` | 8 |
| `short-films` | 8 |
| `dialogue` | 7 |

## ⚙️ 更新机制

`.github/workflows/daily-update.yml` 每天定时执行 `scripts/aggregate.py`：
1. 按 `sources.json` 拉取上游提示词与模板文件，镜像保存到 `collected/`；
2. 解析为统一结构（标题 / 模型 / 分类 / 来源 / 作者 / 提示词正文）；
3. 按提示词内容哈希去重，保留优先级更高的来源，并记录重复来源；
4. 重新生成 `data/*.json`、`catalog/*.md` 与本 `README.md`，有变更则自动提交。

也可以手动在 Actions 页面点击 **Run workflow** 立即同步。

## 📄 版权与署名

本仓库仅做**索引与整理**，不主张任何提示词的所有权。所有提示词版权归原作者及原仓库所有，
每条记录均保留源仓库链接与原帖链接；请遵守各上游仓库的 License 与署名要求。
本仓库自身的聚合脚本与文档采用 MIT License。
