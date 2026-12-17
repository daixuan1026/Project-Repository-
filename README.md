# Private_data · 个人主页

戴旋（Dai Xuan）的个人主页 —— 单文件静态站点，无需构建、无外部依赖，克隆后双击 `index.html` 即可打开。

## 项目结构

```
Private_data/
├── index.html   # 整站（HTML + CSS + JS 全部内联）
└── README.md
```

## 本地预览

直接双击 `index.html`，或在项目目录下起一个静态服务：

```bash
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 页面结构

| 区块 | 内容 |
| --- | --- |
| Hero | 姓名、定位、能力标签、跳转按钮 |
| 数据条 | 能力方向 / 自建工具 / 每周节省工时 |
| 关于我 | 工作方式与方法论 |
| 能力结构 | 数据与分析、工程与自动化两组技能 |
| 代表项目 | 运营分析卡生成器、每日科技早报、可复用技能包 |
| 实践路径 | 能力成长时间线 |
| 联系 | 邮箱与 GitHub 链接 |

## 特性

- 单文件交付：HTML/CSS/JS 内联，不请求任何外部字体、图片或脚本，离线与内网均可直接用
- 深色 / 浅色双主题：默认跟随系统，右上角按钮可手动切换并记住选择
- 响应式布局：桌面两栏、平板单栏、手机单列，导航在窄屏自动收起
- 滚动渐显与技能条动画，`prefers-reduced-motion` 下自动关闭动效
- 装饰图形全部为内联 SVG，配色跟随主题变量

## 内容替换指引

页面内所有文案都集中在 `index.html`，常用位置：

- 姓名与定位：搜索 `戴旋`、`Dai Xuan`、`数据 · 流程 · 可视化`
- 自我介绍：`关于我` 区块的三段 `<p>`
- 技能与熟练度：`data-w="92"` 之类的数值即进度百分比，`<i>熟练</i>` 为右侧标注
- 项目卡片：`代表项目` 区块的 `<article class="work-card">`
- 时间线：`实践路径` 区块的 `<li class="tl-item">`
- 联系方式：`mailto:` 后面的邮箱地址，以及 `github.com/daixuan1026` 两处链接
- 主题色：`:root` 里的 `--accent`（浅色）与 `html[data-theme="dark"]` 里的 `--accent`（深色）

## 发布状态

GitHub Pages 已启用（`Deploy from a branch`：分支 `main`，目录 `/ (root)`），站点地址：

```
https://daixuan1026.github.io/Project-Repository-/
```

仓库地址：https://github.com/daixuan1026/Project-Repository-

首页命名为 `index.html`（已满足）。后续修改推送 `main` 分支后，Pages 会自动重新构建。

## 许可

个人站点，内容版权归作者所有。

> AI生成
