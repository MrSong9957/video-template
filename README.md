# video-template

AIGC 视频生成仓库样板。新视频项目从本仓库克隆起步。

## 目录

- `AGENTS.md` — Agent 工作规则入口。
- `.agents/skills/` — 13 个视频与提示词技能。每个子目录一个技能，入口为 `SKILL.md`。

## 使用方式

- 直接描述任务即可自动匹配技能，也可点名调用；拿不准先用总入口 `video-router`。
- 视频提示词统一按 `video-router/references/prompt-template.md` 写，提交前用 `video-prompt-review` 审核。

## 技能一览

| 技能 | 用途 | 使用场景 |
|---|---|---|
| `video-router` | 总入口：端到端成片流程、路由分发、共享资料 | 不知道用哪个技能，或要做完整成片 |
| `novel-to-script` | 小说改编为短剧/剧集/电影/短片剧本 | 有小说正文、节选或详细梗概 |
| `opening-retention` | 强化开场、冲突与集尾钩子 | 已有剧本或情节明确的梗概 |
| `character-acting` | 真人写实表演设计与修正 | 真人剧情创作、提示词或成片表演有问题 |
| `xuanhuan-fight-scene` | 玄幻漫剧 30–60 秒武打片段 | 制作玄幻漫剧打斗高潮 |
| `kungfu-fight-prompt` | 写实功夫一对二打斗提示词 | 需要 4 轮 10 镜一对二功夫提示词 |
| `text-to-image-prompt` | 文生图提示词组装与生成（默认 16:9） | 写文生图提示词或生成图片 |
| `scene-multi-angle` | 场景多角度空镜资产 | 已有场景基准图，补充拍摄机位 |
| `particle-effects` | 技能、法术、能量爆发粒子特效设计 | 设计或修改粒子效果本身 |
| `byted-sol-seedance-prompt` | Seedance 2.0 视频提示词撰写 | 写或优化视频提示词 |
| `byted-ark-seedance-pe` | Seedance 提示词优化与排障 | 粗糙提示词改写，或被拒/效果调优 |
| `video-prompt-review` | 提交前独立审核（只审不改） | 提示词送审、复审、成片反馈回填 |
| `safety-copyright-check` | 安全与版权风险诊断 | 审核/版权/相似度被拦，或需生成前预检 |

## 典型流程

- 完整成片：`video-router` → 补齐资产 → 写 30 秒提示词 → `video-prompt-review` → 生成 → 按反馈迭代。
- 小说改剧本：`novel-to-script` → 需要加强钩子再用 `opening-retention`。
- 真人剧情：`character-acting` + 资产图 + `video-prompt-review`。
- 玄幻打斗：`xuanhuan-fight-scene`；写实功夫用 `kungfu-fight-prompt`，特效补 `particle-effects`。
