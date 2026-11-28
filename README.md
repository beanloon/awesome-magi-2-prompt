# MAGI-2 提示词 / MAGI-2 Prompts

[中文](#中文) · [English](#english)

在 **[magi-2.co](https://magi-2.co)** 用这些写法生成视频。  
Turn these prompts into video at **[magi-2.co](https://magi-2.co)**.

## 中文

这些条目整理自 Sand.ai 的 [MAGI-2 技术文章](https://sand.ai/blog/magi-2/)（2026-11-24）和 MAGI 官方账号 [@magiai_hq](https://x.com/magiai_hq)（2026-11-26）。每一条都尽量把提示词和它对应的成片放在一起。

文章里的四段能力演示、数独探针、船上对白，以及三组强化学习前后对比，成片都在 `videos/`。官方原文提示词公开了两段：数独探针，以及官方账号发出的冬日城市追逐。追逐这段就是文章里的时间线演示，画面上标着 15 个镜头、每 2 秒一次硬切，和提示词里的镜头表一致。其余条目官方只给了说明，没有给出可原样粘贴的提示词，目录里会标成「未公开」，不会补写。

### 来源

| 来源 | 收录 |
| --- | --- |
| [Sand.ai MAGI-2 技术文章](https://sand.ai/blog/magi-2/) | 4 段演示、2 个预训练探针、3 组 1080p 对比，以及花世界的参考图 |
| [@magiai_hq，2026-11-26](https://x.com/magiai_hq) | 冬日城市追逐的完整提示词，对应文章里的时间线成片 |

本仓库是带出处的编目，不主张这些提示词和视频的著作权。视频与提示词归原发布方所有。使用时请保留出处。magi-2.co 是独立站点，与 Sand.ai、Higgsfield 无关。

### 怎么用

打开 [`prompts/index.md`](prompts/index.md) 按条目看海报、成片和提示词，或直接读 [`prompts/catalog.json`](prompts/catalog.json)。

有原文提示词的条目形如：

```json
{
  "id": "sudoku",
  "prompt": "Solve this 9×9 Sudoku puzzle step by step, filling each empty cell one by one while keeping all given digits unchanged.",
  "prompt_status": "verbatim",
  "video": "videos/probes/sudoku.mp4"
}
```

`prompt_status` 为 `not_published` 时，`official_description` 是文章里的说明，不是模型输入。

点开 `videos/` 里的 mp4 即可播放。对比条目各有一段强化学习前、一段强化学习后。

### 目录

- `prompts/showcase/`：四种能力演示
- `prompts/probes/`：关闭提示词改写后的预训练探针
- `prompts/comparisons/`：同一镜头的强化学习前后
- `prompts/official/winter-city-chase.json`：官方账号发布的完整提示词，成片在 `videos/showcase/timeline-shot-cuts.mp4`
- `videos/`：上面这些条目对应的成片
- `references/giant-flower-world.webp`：花世界演示使用的角色与场景参考图

## English

These entries are collected from Sand.ai’s [MAGI-2 technical post](https://sand.ai/blog/magi-2/) (November 24, 2026) and the official MAGI account [@magiai_hq](https://x.com/magiai_hq) (November 26, 2026). Each entry keeps the prompt next to the video that belongs to it.

The four capability demos, the Sudoku probe, the boat dialogue, and the three before/after reinforcement-learning pairs are in `videos/`. Sand.ai published the verbatim model input for two cases: the Sudoku probe, and the winter city chase posted by the official account. That chase is the timeline demo in the article. The video overlay says 15 shots with a hard cut every 2 seconds, and those shot titles match the published prompt. Every other entry has an official description and no pasteable prompt. Those are marked `not_published`. Nothing here is filled in after the fact.

### Sources

| Source | What is included |
| --- | --- |
| [Sand.ai MAGI-2 post](https://sand.ai/blog/magi-2/) | 4 demos, 2 pre-training probes, 3 1080p comparisons, and the flower-world reference sheet |
| [@magiai_hq, November 26, 2026](https://x.com/magiai_hq) | The full winter-city-chase prompt, paired with the timeline clip from the article |

This repository is an attributed catalog and does not claim copyright in the prompts or videos. Those remain with their publishers. Keep the attribution. magi-2.co is an independent site and is not affiliated with Sand.ai or Higgsfield.

### How to use

Browse [`prompts/index.md`](prompts/index.md) for the poster, video, and prompt, or read [`prompts/catalog.json`](prompts/catalog.json).

An entry with a published prompt looks like this:

```json
{
  "id": "sudoku",
  "prompt": "Solve this 9×9 Sudoku puzzle step by step, filling each empty cell one by one while keeping all given digits unchanged.",
  "prompt_status": "verbatim",
  "video": "videos/probes/sudoku.mp4"
}
```

When `prompt_status` is `not_published`, `official_description` is the post’s description, not the model input.

Open an mp4 under `videos/` to play it. Each comparison has one clip from before reinforcement learning and one from after.

### Layout

- `prompts/showcase/`: four capability demos
- `prompts/probes/`: pre-training probes run with prompt enhancement off
- `prompts/comparisons/`: the same shot before and after reinforcement learning
- `prompts/official/winter-city-chase.json`: the full prompt published by the official account, with the clip at `videos/showcase/timeline-shot-cuts.mp4`
- `videos/`: the clips for the entries above
- `references/giant-flower-world.webp`: the character and scene references used for the flower-world demo
