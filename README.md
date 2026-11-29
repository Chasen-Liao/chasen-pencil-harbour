# Chasen 的彩铅港口

一个手绘彩铅风格的 3D 港口清晨场景：可以拖动视角、走动、坐下、摸猫。

整个场景打包在**单个 HTML 文件**里（three.js 已内联），零依赖、零构建、无外部请求，双击就能跑。

- 在线体验：<https://chasen-pencil-harbour.vercel.app>
- 技术：原生 HTML/CSS/JS + three.js（内联），Vercel 静态托管

## 操作

| 输入 | 效果 |
| --- | --- |
| 拖动 / 移动鼠标 | 环视 |
| `W` `A` `S` `D` | 走动 |
| `Shift` | 跑 |
| `空格` | 跳 |
| `F` | 坐长椅 |
| `E` | 摸猫 |
| `M` | 静音 |
| 滚轮 | 拉近 / 拉远 |
| `H` | 隐藏界面提示 |

触屏设备支持拖动视角与屏幕上的操作提示。

## 本地运行

直接双击 `index.html`，或起一个静态服务器：

```bash
npx serve .
```

## 部署

仓库本身就是纯静态站点，Vercel 导入后无需任何构建配置：

- Framework Preset：`Other`
- Build Command：留空
- Output Directory：留空（根目录即产物）
