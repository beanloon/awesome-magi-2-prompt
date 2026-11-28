# MAGI-2 提示词 / MAGI-2 Prompts

[中文](#中文) · [English](#english)

在 **[magi-2.co](https://magi-2.co)** 用这些写法生成视频。  
Turn these prompts into video at **[magi-2.co](https://magi-2.co)**.

## 成片 / Clips

下面可以直接播放。`videos/` 里是从官方页面下载的原片。较长的几条在这个页面用较小的预览，避免 README 加载整段 1080p 原片。

### 穿越五种画风 / Through Five Art Styles

https://github.com/user-attachments/assets/1b603e1a-cdc1-4d8d-89ee-ba07485fe942

原片：[`videos/showcase/through-five-art-styles.mp4`](videos/showcase/through-five-art-styles.mp4)

### 进入巨大的花世界 / Into the Giant Flower World

https://github.com/user-attachments/assets/81734441-a642-4259-a9f4-5c760ed3c537

![Character and scene references](references/giant-flower-world.webp)

原片：[`videos/showcase/giant-flower-world.mp4`](videos/showcase/giant-flower-world.mp4) · 参考图：[`references/giant-flower-world.webp`](references/giant-flower-world.webp)

### 精确时间线与切镜 / Precision Timeline & Shot-Cut Control

https://github.com/user-attachments/assets/f37e3a4d-ebaa-4d39-b3fb-0253223ecbeb

这段就是冬日城市追逐。提示词原文在 [`prompts/official/winter-city-chase.json`](prompts/official/winter-city-chase.json)。

原片：[`videos/showcase/timeline-shot-cuts.mp4`](videos/showcase/timeline-shot-cuts.mp4)

### 从 Preview 到 MAGI-2 / From “Preview” to “MAGI-2”

https://github.com/user-attachments/assets/ce719376-5bbc-4e87-9aff-e7d87c5ee9a9

原片：[`videos/showcase/preview-to-magi-2.mp4`](videos/showcase/preview-to-magi-2.mp4)

### 九宫数独 / 9×9 Sudoku

https://github.com/user-attachments/assets/c920b0df-d469-41fc-bad5-93808263314b

原片：[`videos/probes/sudoku.mp4`](videos/probes/sudoku.mp4)

### 船上对白 / Boat dialogue

https://github.com/user-attachments/assets/22f43ac2-0d2c-4d5e-aec0-b8e4a5dcfa36

原片：[`videos/probes/boat-dialogue.mp4`](videos/probes/boat-dialogue.mp4)

### 月洞 / Lunar Cave

强化学习前 / Before RL

https://github.com/user-attachments/assets/8e44a289-c833-499c-a6d7-6cb96ebc6890

强化学习后 / After RL

https://github.com/user-attachments/assets/96ac433f-1327-4f32-b80a-8a3a9bd5b672

原片：[`videos/comparisons/lunar-cave-before.mp4`](videos/comparisons/lunar-cave-before.mp4) · [`videos/comparisons/lunar-cave-after.mp4`](videos/comparisons/lunar-cave-after.mp4)

### 阁楼工坊 / Attic Workshop

强化学习前 / Before RL

https://github.com/user-attachments/assets/680be19d-66f6-41cd-858f-b6c934d700e6

强化学习后 / After RL

https://github.com/user-attachments/assets/48719c48-135d-4109-af98-d5c97dbc0801

原片：[`videos/comparisons/attic-workshop-before.mp4`](videos/comparisons/attic-workshop-before.mp4) · [`videos/comparisons/attic-workshop-after.mp4`](videos/comparisons/attic-workshop-after.mp4)

### 高山湖 / Alpine Lake

强化学习前 / Before RL

https://github.com/user-attachments/assets/b499dc73-734b-4ac9-a6bf-99d80cacc22b

强化学习后 / After RL

https://github.com/user-attachments/assets/e781e80d-91aa-4244-a2ee-3802551ae00a

原片：[`videos/comparisons/alpine-lake-before.mp4`](videos/comparisons/alpine-lake-before.mp4) · [`videos/comparisons/alpine-lake-after.mp4`](videos/comparisons/alpine-lake-after.mp4)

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

成片在上面的 [成片](#成片--clips) 里直接播放。对比条目各有一段强化学习前、一段强化学习后。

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

The clips play in [Clips](#成片--clips) above. Each comparison has one clip from before reinforcement learning and one from after.

### Layout

- `prompts/showcase/`: four capability demos
- `prompts/probes/`: pre-training probes run with prompt enhancement off
- `prompts/comparisons/`: the same shot before and after reinforcement learning
- `prompts/official/winter-city-chase.json`: the full prompt published by the official account, with the clip at `videos/showcase/timeline-shot-cuts.mp4`
- `videos/`: the clips for the entries above
- `references/giant-flower-world.webp`: the character and scene references used for the flower-world demo
