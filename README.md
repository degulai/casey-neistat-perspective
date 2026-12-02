# Casey Neistat Perspective Skill

                   其他语言 / Other Languages:

              **简体中文** | [English](README_EN.md)

大家好！我是[degulai](https://github.com/degulai)我深度研究并开源分享的 AI Vlog 导演与叙事顾问，基于 Casey Neistat 的公开创作实践，提炼其叙事思维、拍摄手法与剪辑逻辑。适合生活、旅行、创业、人物故事及商业内容创作，支持手机拍摄、短视频和中长视频。

希望这份 Skill 能帮助每一位创作者，把平凡的日常拍成值得观看的故事。

## 能做什么

- 从普通生活发现一条值得讲的故事线
- 设计拍摄框架、镜头和现场收声方案
- 根据现场真实变化调整脚本和拍摄计划
- 从积累的素材中建立清楚的剪辑结构
- 诊断叙事、节奏、观众预期与结尾

包含 6 个可执行动作、3 个判断模型、8 条启发式、25 张带来源的案例卡、拍摄和剪辑模板。

## 安装

### Codex 一键安装

```bash
npx skills add degulai/casey-neistat-perspective -a codex
```

### 手动安装

[下载完整 Skill ZIP](casey-neistat-perspective.zip)，解压后将整个 `casey-neistat-perspective` 文件夹放入兼容 Agent Skills 的个人技能目录。例如在 Codex 中使用 `~/.agents/skills/casey-neistat-perspective/`。

安装后新建会话，调用 `$casey-neistat-perspective`，或说：

> 用 Casey 的视角，帮我设计一个 90 秒 Vlog。我只有手机，一个人拍摄，今天要去逛市场。

> 调用 Casey Skill。现场发生的事情和原脚本完全不同，帮我重新确定主线。

## 文件结构

- [SKILL.md](SKILL.md) — 核心工作方式与案例索引
- [案例库](references/casebook.md) — 25 个真实创作选择
- [拍摄模板](references/workflow-templates.md) — 拍前、拍中、粗剪和复盘
- [表达与声音](references/voice.md) — 旁白与现场声
- [提炼记录](references/extraction.md) — 方法、模型及失效条件
- [验证记录](FIDELITY.md) — 任务对照测试、封存题及能力边界

## 研究与许可

本项目是独立的、非官方的教育工具，依据公开资料研究创作方法，与 Casey Neistat 无隶属或代言关系。平台建议是待实际数据检验的适配，案例并非全部经过逐镜分析。引用作品、访谈及研究的版权归各自权利人所有。

感谢 [花叔 / 女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 的开源方法与框架。项目原创 Skill 文档采用 MIT 许可证，第三方著作和引文仍遵循各自的权利条件。欢迎提交 Issue 与 Pull Request。
