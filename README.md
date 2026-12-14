# 火星舞台 · 场地还原

华晨宇「火星 2.0」南京汤山音乐谷演唱会场地的浏览器三维还原（Three.js 单文件）。

在线打开：https://zyghys.github.io/mars-stage/

> **非官方粉丝作品。** 本项目由个人粉丝根据公开的现场照片和视频自行制作，与华晨宇本人、其工作室和经纪公司、火星演唱会主办方均无关联，也未获得他们的授权或认可。本作品免费，不用于任何商业用途。

## 操作方式

- 无人机总览：WASD 前后左右 · 空格 / C 升降 · Q / E 转向 · 拖动控制云台
- 第一 / 第三人称：WASD 走 · Shift 跑 · 空格 跳 · 右下小地图点击传送
- 顶部“舞台 / 舞美 / 环境 / 显示 / 视频”可切换屏塔站位、圆环形态、节目包舞美、时间天气、夜景灯光与大屏视频

## 目录结构

- `index.html`：打包好的单文件离线网页（GitHub Pages 线上入口）
- `stage/`：打包直接依赖的源码与配置
  - `stage/index.html`：页面入口模板
  - `stage/src/`：三维场景、舞台结构、外围场地、天气夜景与舞美控制系统源码
  - `stage/shows/`：可插拔舞美节目包（`show.json`）
  - `stage/tools/build.mjs`：单文件打包脚本

## 本地打包

需要 Node.js 18+：

```bash
cd stage
npm ci
npm run build
```

执行后会将 `stage/` 中的源码与舞美节目包重新打包为根目录的 `index.html`。

## 声明与许可

**代码许可**：本仓库中由作者编写的代码，按 [PolyForm Noncommercial 1.0.0](LICENSE) 许可。允许学习、修改和非商业使用，禁止商业使用。

**不在许可范围内的内容**（权利归原权利人所有，本仓库不授予任何使用许可）：

- 华晨宇的姓名、肖像和形象；
- 「火星演唱会」「MARS CONCERT」等名称和标志；
- 火星演唱会的舞台与舞美设计；
- 歌曲，以及现场照片、视频和音频；
- 根据上述内容提取或衍生的舞美参数、贴图和模型。

**第三方库**：打包进网页的 [three.js](https://github.com/mrdoob/three.js)（MIT 许可）和 [GSAP](https://gsap.com/standard-license)（GSAP 标准免费许可）按各自的许可使用。

**联系**：权利人如认为内容不妥，请在 [Issues](https://github.com/ZygHys/mars-stage/issues) 留言，会尽快处理。
