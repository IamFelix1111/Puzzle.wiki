# SwappingPuzzle

<img src="icon.svg" width="128" height="128" style="float: right" alt="SwappingPuzzle 图标"/>

墙壁会不停移动的迷宫游戏：纯 JavaScript + Canvas，无框架、无构建步骤。同一个页面既作为 Electron
桌面应用运行，也能直接在浏览器里打开，还可以安装为渐进式网页应用（PWA）。窗口标题和仓库名是 **Puzzle**。

## 特性

- **活的迷宫**：20 × 20 的迷宫由随机化 Kruskal 算法（并查集）生成，始终是完美迷宫——
  每个格子都能到达，任意两格之间恰好一条路径
- **换墙**：默认每秒一次，每次把 10 段墙平移或旋转到新位置；换完仍是完美迷宫，
  但你刚要走的那条路可能已经没了
- **安全区**：以圆点为中心、行和列偏移都不超过 2 的格子（默认 5 × 5）不会参与换墙
- **平滑移动**：WASD / 方向键控制圆点，单次移动是一段 100 ms 的滑动；按住不放时
  滑动时长取两次移动的间隔，连续移动衔接成一段匀速滑动
- **跨平台**：Electron 桌面应用、任意浏览器、PWA 安装；除 Electron 本身外没有任何依赖
- **可配置**：迷宫大小、换墙数量与间隔、动画时长、颜色等全部集中在 `config.js`

## 文档

- [[用法]] — 操作、换墙规则、在线游玩与安装为应用
- [[配置]] — `config.js` 各项设置
- [[结构]] — 源码模块地图
- [[运行与部署]] — 本地运行、GitHub Pages / Netlify 发布、PWA
- [[实现说明]] — 迷宫生成、换墙算法、渲染与动画的细节

## 链接

- [项目主页](https://iamfelix1111.github.io/SwappingPuzzle) — 功能介绍（多语言）
- [在线游玩](https://iamfelix1111.github.io/Puzzle/) · [Netlify 镜像](https://swapping-puzzle.netlify.app/)
- [Issues](https://github.com/IamFelix1111/Puzzle/issues) — 问题与建议；没有 GitHub 账号也可以用
  [问题反馈表单](https://iamfelix.netlify.app/new-issue?project=SwappingPuzzle&back=https://iamfelix1111.github.io/SwappingPuzzle/)

## 许可证

[GNU Lesser General Public License v3.0](https://github.com/IamFelix1111/Puzzle/blob/master/LICENSE)
