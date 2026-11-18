[中文](Home) | [English](Home-English)

# 水面时光 · Time on the Water

《水面时光》是一个在浏览器里玩的 3D 钓鱼游戏：抛竿、等咬口、遛鱼上岸。整个项目只有一个 index.html，three.js 与后期处理全部内联，没有 CDN、npm 或后端，下载后双击也能玩。

- 在线试玩（GitHub Pages）：<https://daiyu3659.github.io/fish/>
- 备用线路（Netlify）：<https://effervescent-valkyrie-652067.netlify.app>
- 源码仓库：<https://github.com/daiyu3659/fish>
- 许可：AGPL-3.0；内联的 three.js / 后期模块与 FXAA 着色器遵循各自许可，清单见仓库 THIRD-PARTY-NOTICES.md

![水面时光桌面首页：湖面、远山与开始界面](https://daiyu3659.github.io/fish/docs/screenshots/01_desktop_zh_start.png)

## 页面导航

| 页面 | 内容 |
| --- | --- |
| [[玩法与鱼种]] | 一局游戏的完整流程、抛竿与遛鱼数值、15 种鱼的参数、鱼鉴与存档规则 |
| [[操作与界面]] | 桌面与手机操作、左右手持竿、控鱼面板与张力色条、浮漂小窗、各个弹窗 |
| [[技术架构与渲染管线]] | 单文件结构、场景分层、水面与天空着色器、后期链、降级与回退方式 |
| [[本地运行与部署]] | 本地启动、GitHub Pages 工作流、Netlify、缓存与更新生效方式 |

英文版：[[Home English|English pages]]

## 三步上手

1. **抛竿**：按住鼠标左键或长按屏幕蓄力，松开抛出。蓄力越久落点越远，范围 7–46 m。
2. **扬竿**：浮漂下沉的瞬间点击（桌面也可以按空格）。不同鱼种的咬口窗口不同，最短只有 0.6 s。
3. **遛鱼**：按住收线、松手放线，让竖向色条上的指针停在绿色区间，收线进度走满就起鱼。

界面右上角可以切换右手 / 左手、查看鱼获、开关音效、切换中英文。鱼获、功德、鱼鉴、语言和持竿手会保存在浏览器本地。

## 仓库一览

| 内容 | 说明 |
| --- | --- |
| index.html | 游戏本体，6,680 行 / 927,570 字节；内联 three.js r160、后期模块、界面与全部逻辑 |
| favicon.svg | 矢量图标 |
| README.md / README.en.md | 中文 / 英文说明 |
| THIRD-PARTY-NOTICES.md | 第三方组件、版本、许可与版权行 |
| LICENSE | AGPL-3.0 全文 |
| docs/screenshots/ | 中英、桌面与移动端截图 |
| .github/workflows/pages.yml | 推送到 main 后发布 GitHub Pages |

## 关于这份 wiki

- 内容以仓库 main 分支为准（最后一次提交 2026-11-13）。代码行为与 README 的概括不一致时，以代码为准，并在对应页面注明差异。
- 本地开发目录里存在 stage1–6 渲染实验稿（SSAO、平面反射、自动曝光等），这些**没有合入仓库**，wiki 不把它们写成现有功能，只在 [[技术架构与渲染管线]] 的「未合入的本地实验」一节说明。
- 标注「仓库未提供」的地方，表示当前版本没有对应实现，或没有足够依据可以确认。
