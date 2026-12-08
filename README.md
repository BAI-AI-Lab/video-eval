# video-eval

BAI AI Lab 视频生成模型评测的结果网站：https://bai-ai-lab.github.io/video-eval/

- 题库：T2V_Eval 核心题库，20 条文生视频（T2V）与 20 条图生视频（I2V）提示词，每条附一份逐项的是/否检查表，共 987 项；每一项只属于一个维度，事件、顺序、计数与镜头运动各有专门的判定方式。
- 原理：检查表的设计、十三个维度、judge 调用（DeepSeek Flash V4.1-1017，每个维度一次，16 帧）、计分与按提示词聚类的 bootstrap 区间。
- 结果：目前收录 Kling 4.0（已评分，2026-12-02）：各维度得分与 95% 区间、逐题得分、检查项类型、一镜到底的影响、同一提示词视频之间的差别、厂商声称对照与成本；每道题的 3 个视频和它们在每个检查项上的判定。
- MAGI-2（Sand AI）：全部 120 个视频（20 条 T2V 与 20 条 I2V 提示词，每题 3 个，都用 v2 提示词，2026-12-03 至 12-08 生成），尚未评分，只在题目页与概览中展示。
- 报告：`report-kling-4.0-2026-12-02.pdf`。数据：`data/results.json`。
- 视频：`v/<模型>/` 是被测模型官方 API 生成的视频的 480p 压缩副本；`img/` 是 I2V 输入图，取自 VBench-I2V 图集（原图来自 Pexels 与 Pixabay）。
- 版式：主页为 BAI Capital AI Lab 门户的版式；同样的内容另有 Apple 风格版式 `classic/`（https://bai-ai-lab.github.io/video-eval/classic/ ，支持深色模式），共用根目录的视频与数据。`bai/` 里是旧地址的跳转页，转到主页的对应页面。

本仓库的页面由 T2V_Eval 的 `web/build.py` 生成，不要手改；修改生成器后重新生成并推送。视频与输入图由 `web/site_media.sh` 在评测机上制作后拷入本仓库，生成页面时不会删除。

如有任何问题，联系 [Albert Huang](https://alberthx86.github.io/)。
