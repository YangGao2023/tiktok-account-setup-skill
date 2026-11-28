[English](README.md) | [简体中文](README.zh-CN.md)

# tiktok-account-setup(TikTok 开号)

给**任何能操作电脑的 AI 智能体**用的免费技能（豆包电脑版「办公任务」、Claude Code、Codex、Antigravity 全通用）。开一个面向美国的 TikTok 号并设对关键开关:个人或商业号、AI 生成标签、商业内容披露、功能门槛、网页上传与定时、自动化规则。

全部是人眼能看清的纯文字说明书，没有隐藏脚本，不往外发数据。

## 不会操作？10 秒让你的 AI 自动装好（零基础推荐）

你不用懂 GitHub、不用敲一行代码。打开你电脑上任意 AI 智能体，直接把下面这句话发给它：

> `帮我从 https://github.com/YangGao2023/tiktok-account-setup-skill 下载并把 tiktok-account-setup 技能装进你正在用的技能目录（比如 ~/.claude/skills、~/.codex/skills、~/.gemini/config/skills，如果是豆包电脑版就帮我准备好导入），装完告诉我。`

<details>
<summary>方式二：手动安装（给熟悉命令行的开发者）</summary>

Claude Code：
```bash
git clone https://github.com/YangGao2023/tiktok-account-setup-skill
cp -r tiktok-account-setup-skill/tiktok-account-setup ~/.claude/skills/
```

Codex：把同一个文件夹复制到 `~/.codex/skills/`。Windows 复制到用户目录下的 `.claude\skills` 或 `.codex\skills`，新开对话即可。豆包电脑版也可在「技能 → 我的技能 → 上传技能」直接导入。

</details>

## 效果示例与视频

随对应视频一起补上。

## 更多技能

这个技能是一整套 AI 做视频技能里的一个：爆款拆解、科技讲解、剧本、分镜、表演、剪辑、封面、发布、复盘，可以自由组合使用。见 [ai-video-skills](https://github.com/YangGao2023/ai-video-skills)。

## 在手机上用这个技能：YAAH

YAAH 是一个 iPhone App，让你用语音或打字，指挥你自己 Mac 或 Windows 电脑上正在运行的 Claude Code 和 Codex。AI 需要权限时，请求会出现在手机上，你点允许或拒绝。只要电脑开着、连着网，你不在电脑前也能一步步看它在做什么。

- App Store：https://apps.apple.com/us/app/yaah-ai-agents/id6780028804
- 网站：https://yaah.ai

<p>
<img src="assets/yaah-01-home.jpg" alt="YAAH 首页" width="220">
<img src="assets/yaah-02-assistant-chat.jpg" alt="跟助手对话" width="220">
<img src="assets/yaah-04-agent-task.jpg" alt="助手在干活" width="220">
</p>

## 许可证

MIT，见 [LICENSE](LICENSE)。可以修改、可以商用；名字不在许可范围内，见 [TRADEMARK.md](TRADEMARK.md)。
