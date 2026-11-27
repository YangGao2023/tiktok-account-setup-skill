[English](README.md) | [简体中文](README.zh-CN.md)

# tiktok-account-setup(TikTok 开号)

给 Claude Code 和 Codex 用的免费技能。开一个面向美国的 TikTok 号并设对关键开关:个人或商业号、AI 生成标签、商业内容披露、功能门槛、网页上传与定时、自动化规则。

全是文字,没有要运行的脚本,也不往外发任何数据。

## 效果示例

随这个技能的视频一起补上。

## 视频

即将发布。

## 安装

Claude Code:

```
git clone https://github.com/YangGao2023/tiktok-account-setup-skill
cp -r tiktok-account-setup-skill/tiktok-account-setup ~/.claude/skills/
```

Codex:把同一个文件夹复制到 `~/.codex/skills/`。Windows 上复制到用户目录下的 `.claude\skills` 或 `.codex\skills`。新开一个对话,直接用大白话说要做什么。

## 更多技能

这个技能是一整套 AI 做视频技能里的一个:剧本、分镜提示词、表演、剪辑、封面、发布、复盘。见 [ai-video-skills](https://github.com/YangGao2023/ai-video-skills)。

## 在手机上用这个技能:YAAH

YAAH 是一个 iPhone App,让你用语音或打字,指挥你自己 Mac 或 Windows 电脑上正在运行的 Claude Code 和 Codex。AI 需要权限时,请求会出现在手机上,你点允许或拒绝。只要电脑开着、连着网,你不在电脑前也能一步步看它在做什么。

- App Store:https://apps.apple.com/us/app/yaah-ai-agents/id6780028804
- 网站:https://yaah.ai

<p>
<img src="assets/yaah-01-home.jpg" alt="YAAH 首页" width="220">
<img src="assets/yaah-02-assistant-chat.jpg" alt="跟助手对话" width="220">
<img src="assets/yaah-04-agent-task.jpg" alt="助手在干活" width="220">
</p>

## 许可证

MIT,见 [LICENSE](LICENSE)。可以修改、可以商用;名字不在许可范围内,见 [TRADEMARK.md](TRADEMARK.md)。
