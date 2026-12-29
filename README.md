# 把你的内容，变成一座能逛的 3D 小岛

[![Mia 本人的群岛操作录屏；它是案例，不是所有项目固定采用的画面](assets/islands.gif)](https://www.miazheng-growth.fun/zh.html)

[开始制作](START.md) · [设计与验收方法](DESIGN.md) · [下载指南与可选示例 ZIP](https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/Mia-Islands.zip) · [玩 Mia 的小岛](https://www.miazheng-growth.fun/zh.html) · [English demo](https://www.miazheng-growth.fun/)

我是 Mia。我把自己的 SaaS 增长经历、AI 工作流、开源作品和博客，放进了四座小岛。这份指南把制作方法分享给你：**用你的简历、店铺、品牌、产品或作品，做属于这个内容的互动世界。**

**默认根据新对象重新设计配色、布局、角色、岛屿造型与物件。** 上面的星空、亮绿按钮和人物属于 Mia 的案例。新的店铺不必住进她的港口，新的作品也不必长成同一座玻璃温室。最近做过的其他客户风格，同样不是通用答案。

## 怎么开始？

把下面这句话发给能读写项目文件的 Agent，附上你愿意展示的简介、简历、作品、品牌资料或店铺链接即可：

```text
Read https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/START.md and build an interactive island website for the material I provide. Design the palette, layout, character and actual island scenes around this new subject; deliver a working local preview and editable source.
```

中文也可以直接这样说：

```text
阅读 https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/START.md ，根据我提供的资料做一个能逛的小岛网站。先理解内容，再决定配色、布局、人物、每座岛的造型和交互，不要只替换示例文案。请交付可预览的网页和可编辑源码。
```

你可以接着补一句「这是我的店铺链接」「这是我的作品集」或「这是我的简历」。已有明确品牌规范、人物参考或想保留的布局，也一起告诉它。只想先看概念图时直接说明；概念图和可操作网页是两种交付。

Agent 应先看真实材料，解释设计判断，再把代表产品/作品做进场景。你能拖动探索、进入近景、点具体物件并看到相应变化。第一版可以简洁，但不应该只是原画面配上你的名字。

## 不同资料，应该长出不同的场景

例如，文创的调色盘可以成为岛的轮廓，收藏柜里能看到立体小物；摄影师可以让访客比较原片与成片；烘焙店可以围绕代表面包、烤炉和礼盒安排内容。这些只是方法例子，实际颜色、建筑和布局要从你提供的材料推导。

每座岛应说得清：**什么真实内容 → 为什么是这个形状 → 里面有什么 → 访客能做什么 → 画面怎样变化 → 去哪里看真实作品。**

制作前的简短设计表与完成后的检查方法，见 [DESIGN.md](DESIGN.md)。

## 需要什么工具？

使用能读取资料、创建与修改文件的 Agent，例如你已在使用的 Codex、Claude Code 或其他本地开发 Agent。能运行浏览器更方便验收。具体功能与权限以你当前使用的产品为准。

- 定制实时 3D 可以需要三维库和构建工具。优先复用项目已有工具，不保证每个定制网站都零依赖。
- 单张生图能帮助决定视觉方向，但不会自动变成可旋转、可操作的网页，也不能代替真实产品图。
- 资料打不开时，让 Agent 说明读到了什么；关键资料缺失再补充，不要让它编造品牌事实。
- 默认交付本地预览。发布网站、上传客户素材或付费生成，按你的具体授权执行。

## 下载包里有什么？

[Mia-Islands.zip](https://raw.githubusercontent.com/miazheng-max/build-your-own-3d-islands/main/Mia-Islands.zip) 包含最新的 START.md、AGENTS.md、DESIGN.md，以及可选的 starter 示例。下载后让 Agent 阅读 START.md，仍按当前对象定制，不必先套旧画面。

**starter 是「沿用场景的文案演示」，不是新的定制建模引擎。** 它展示多角度预渲染、拖动与故事翻页的基础体验，不包含完整的 Mia 原站开发工程。

![可选的旧场景摄影师文案演示：固定的夜景、建筑与人物，仅介绍文案不同；不是默认定制交付](assets/starter.jpg)

只有你明确说「保留这套画面，先换我的文字」时，Agent 才应复制 starter，仅改 profile.js。它不需要构建依赖，文件放在一起后可以双击 index.html；画面里的建筑和人物不会跟随文字自动改变。要求新配色、新布局、新角色或新建筑时，应实现对应的定制场景，或明确说明当前做不到的部分。

## 怎么判断做对了？

1. **遮掉文字，仍能认出为你做的吗？** 代表物件、地形、色彩和角色应能解释你的内容。
2. **岛里真的有东西可看、可操作吗？** 不能只有新名字和通用空房子，点物件后应有可见变化。
3. **手机上看得清、退得出吗？** 检查物件与文字、滚动和按钮，关闭故事后再次拖动也要可用。
4. **交付的是哪一种？** 实时三维、多角度预渲染、沿用场景的文案演示、静态概念图要分别说明；可编辑源码和未测试项也应交代。

发资料前请去掉私人电话、详细住址、证件号和保密内容。公开店铺链接可以用于这次阅读，不自动代表可以把整套客户资料上传到公共仓库。

---

## 幕后 · Mia 原站的制作记录（案例，不是通用视觉规范）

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
