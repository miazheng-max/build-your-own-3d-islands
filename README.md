# 把你的简历，变成一座能逛的 3D 小岛

[![Mia 的网站操作录屏，拖动四岛全景、在增长港口点亮合作地图、飞往 AI 实验室投卡，再抵达灵感花园](assets/islands.gif)](https://www.miazheng-growth.fun/zh.html)

[下载轻量包 ZIP](https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/Mia-Islands.zip) · [亲手玩一下 Mia 的小岛](https://www.miazheng-growth.fun/zh.html) · [English demo](https://www.miazheng-growth.fun/) · [看第一版能做出什么](assets/starter.jpg)

我是 Mia。我把 7 年 SaaS 增长经历、AI 工作流、开源作品和博客，放进了四座小岛。现在，**你也可以用自己的简历，做一个同样有星空、暖灯和发光航线的个人主页。**

上面是我的网站操作录屏，已剪辑加速。Agent 帮你做的轻量版可以左右拖动看一整圈，点岛读自己的故事、翻页、打开作品。放信、投卡这类人物动作需要另外制作。

## 怎么开始？

把下面这句话发给你的 Agent，再附上简历。没有简历也可以，等它问你时，简单说说你做过什么。

```text
Read https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/START.md and turn my resume into an interactive island portfolio.
```

Agent 会帮你取岛名、写故事、生成网页。打开它给你的预览，左右拖动就能环绕群岛，点一座岛就能读你的故事。默认只在本地预览。

**小提醒**　发简历前先删去电话、住址、证件号和保密内容。你也可以只发想公开的几段经历。

## 哪些 Agent 可以用？

**电脑上已经装了 WorkBuddy、Codex 或 Claude Code？选你手头那个就好。** 它需要能打开链接、下载模板，并在工作文件夹里创建网页。遇到权限提示时，确认是这次任务的文件夹和模板。

| 你用的 Agent | 从哪里开始 |
|---|---|
| [WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Permission-Modes) | 桌面端新建任务，粘贴上面那句话。需要选工作空间时，选一个空文件夹即可。 |
| [Codex](https://learn.chatgpt.com/docs/environments/modes) | 在电脑上打开一个本地项目，发指令。下载模板时可能需要[允许网络访问](https://learn.chatgpt.com/docs/permissions)。 |
| [Claude Code](https://code.claude.com/docs/en/tools-reference)、[Cursor Agent](https://cursor.com/docs/agent/tools)、[Antigravity](https://antigravity.google/docs/getting-started/) | 打开一个空文件夹，在能修改文件的 Agent 模式里发送。 |
| [OpenClaw](https://docs.openclaw.ai/tools)、[Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/software-development/software-development-hermes-agent-skill-authoring) | 需要有联网下载和文件读写工具。如果运行在云端，让它把做好的网页打包发给你。 |

这些建议依据各平台的官方功能说明。轻量版网页已在浏览器中测试，尚未逐个平台跑完整个生成流程。

<details>
<summary>Agent 打不开链接，怎么办？</summary>

下载 [Mia-Islands.zip](https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/Mia-Islands.zip)，把文件直接发给 Agent，附上这句话。如果它不支持 ZIP 附件，先解压，再让它打开里面有 START.md 的文件夹。

```text
Read START.md in the Mia Islands kit and turn my resume into an interactive island portfolio.
```

[查看给 Agent 的完整说明](START.md)

</details>

<details>
<summary>只有生图工具，也能做吗？</summary>

[ChatGPT 生图](https://help.openai.com/en/articles/11084440-images-in-chatgpt)、[Gemini 生图](https://support.google.com/gemini/answer/14286560?hl=zh-CN) 和 [Midjourney](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference) 可以画角色和小岛效果图。要让网页能拖动、能点开故事，需要上面那类能改文件的 Agent。模板已经自带岛屿画面，做第一版可以跳过生图。

</details>

## 做出来会像 Mia 的小岛吗？

![虚构摄影师林屿的轻量版，保留四岛夜景和航线，换成了摄影经历](assets/starter.jpg)

这是包里可以直接打开的摄影师示例。先试试「雨天码头」，翻到第二页就知道，摄影师为什么会挑一张留着大片空墙的照片。

- **画面沿用原站。** 四座岛来自我的网站模型预先渲染的 36 个方向，拖动时会切换角度。画面里的建筑和小人物固定，不能单独操控。
- **故事由你决定。** Agent 可以改名字、职业、岛名、经历、故事页和作品链接。没有公开作品链接也能先在电脑上看。
- **想换成自己的角色或建筑？** 可以先用生图工具画一张[这样的风格参考](assets/home.jpg)。换掉一整圈里的建筑，需要重做多个角度的素材，或进一步开发实时 3D 场景。一张新封面只能改变封面。

<details>
<summary>我只有生图工具，想先看看自己的效果</summary>

把下面这句话和一段简短的职业介绍发给生图工具。支持参考图时，可以附上上面的风格参考。无需上传整份简历。

> 根据我提供的职业介绍，画一张横向的微缩浮岛个人主页概念图。深蓝星空里，一座主岛在前，三座小岛在后，青色和金色发光航线把它们连起来。为我的职业选择有代表性的建筑和道具，加入暖黄窗光、精细的植物、岩石和木质细节。画面左侧留出标题空间，不生成文字、标志或水印。

</details>

---

## 幕后 · 我是怎样把简历变成小岛的？

[搭建时间线](docs/timeline.md) · [四岛分镜与实现](docs/build.md) · [Agent 工作说明](AGENTS.md) · [摄影师分镜练习](examples/darkroom.md)

增长港口的故事从一封合作邀请开始。你点一下地图桌，妞妞就会放下信封。第一条航线通往英国，那是我拓展的第一家英国代理商。接着，中国亮起来，第一家中国合作伙伴帮我打开了 Shopify 市场。最后，航线延伸到美国。

**美国亮起的那一刻，动画就停了。** 我把履历放到了旁边的灯塔里。想了解我的人可以自己去翻，想去下一座岛的人也随时可以走。

这次我学到的第一件事，便是把「我做过什么」改写成「访客可以亲手做什么」。

## 我的四座岛分别放了什么

| 增长港口 | AI 实验室 | 创作者工坊 | 灵感花园 |
|:---:|:---:|:---:|:---:|
| ![灯塔和地图桌](assets/harbour.jpg) | ![温室里的主控台](assets/lab.jpg) | ![放映机和作品台](assets/studio.jpg) | ![花树下的书架](assets/garden.jpg) |
| 点地图寄出邀请 | 投入一张 GTM 任务卡 | 打开作品盒翻页 | 从书架挑一本书 |
| 看合作网络如何展开 | 看几个 Agent 如何分工 | 看我做的幻灯片 | 读一篇我的文章 |

上面是发布时用 WebKit 在手机尺寸下截取的网页画面。首屏用预渲染封面，进岛后由浏览器实时绘制。

- **增长港口**把「7 年 SaaS 增长经验」和「从第一美元到 $1M ARR」分开写。前者是从业年限，后者是增长里程碑。
- **AI 实验室**把调研、内容、配图、报告分给四个工作站。投卡触发的是预设演示，想深看可以另开工作流实录。
- **创作者工坊**源于我录口播时的一个小烦恼，画面里总是只有我在说话。于是我做了一个给 Claude Code 和 Codex 用的[幻灯片生成 Skill](https://github.com/miazheng-max/show-anywhere-slide)。岛上能翻到真实的黑五邮件案例。
- **灵感花园**保留原来的博客地址。从书架可以读到[我对增长团队新角色的思考](https://www.miazheng-growth.fun/blog/marketingrole/zh.html)，读完还能回到群岛。

## 我是怎么搭起来的？

第一天下午，我和 AI 画出了四座岛。到了傍晚，地图桌已经能点了。我原以为快做完了，结果光是妞妞怎么放下那封信，我就来来回回看了好几天。

<picture>
  <source media="(max-width: 640px)" srcset="assets/build-timeline-mobile.jpg">
  <img src="assets/build-timeline.jpg" alt="12 月 17 日至 24 日的七个节点。先画首页全景，再出四岛 24 格分镜，做出能点的港口，反复改人物和放信动作，接通四岛航线，测试手机手势，最后发布中英文网站并修复再次拖动的延迟。">
</picture>

[打开大图](assets/build-timeline.jpg) · [手机竖版](assets/build-timeline-mobile.jpg) · [看原稿、测试记录和上线提交](docs/timeline.md) · [看每一步具体怎么做](docs/build.md)

## 如果重做一次，我会先测这三件事

1. **只给访客一张地图，他知道可以点哪里吗？** 先做一个能点、能看完、能退出的物件。等它讲清楚一个故事，再花时间精雕人物。
2. **手机上不想玩的人，能不能直接往下滑？** 首屏保持安静，横拖才环绕，轻点才进岛。给作品和博客留普通链接。
3. **从博客回来，还能立刻拖第二次吗？** 我在电脑上第一次拖动很顺，退出再拖却要等一两秒。后来我把这一步单独写进了回归测试。

## 灵感与使用范围

最初的灵感来自 [AverrryHu / 3d-resume-islands](https://github.com/AverrryHu/3d-resume-islands) 和它的[改造指南](https://github.com/AverrryHu/3d-resume-islands/blob/main/guide/REMAKE.md)。我把它的思路整理成本地 Agent 指南，再围绕自己的内容设计交互、双语首页和移动体验。

轻量版用于本地体验和修改。公开发布前请核对角色、模型画面、作品等素材的使用授权，并检查网页中是否有私人信息。不要把含个人简历的整个文件夹上传到公开仓库。
