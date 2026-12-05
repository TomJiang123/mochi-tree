# MochiTree

一棵挂着 **64 只麻薯青蛙** 的 3D 装置艺术页 —— 极光穹顶、黑曜镜面湖、满树玻璃彩球，全部 realtime 渲染。

## 在线浏览

<https://tomjiang123.github.io/mochi-tree/>

## 完全离线运行

本仓库**不依赖任何外部 CDN**。three.js、canvas-confetti、MediaPipe Hands 全部随仓库自带：

```
index.html                      页面本体
vendor/three.min.js             three.js r128
vendor/confetti.browser.min.js  canvas-confetti 1.9.3
vendor/mediapipe/               MediaPipe Hands（wasm + 模型，约 23 MB）
```

也就是说，把整个仓库下下来、启动任意静态服务器，**断网也能完整运行，包括摄像头手势**。

> 只有桌面那个 997 KB 的「单文件版」因为放不下 23 MB 资源，手势功能会去拉 CDN；主场景（3D 树、麻薯青蛙、音效）依旧纯离线。

## 玩法

- 戳肚子 / 拎起 / 拖拽麻薯青蛙（射线拾取）
- 挤料出麻薯、多米诺人浪、派对模式
- 左侧色板换装、微光滑杆调釉面反光、一键自动演奏
- 手势控制：点手势按钮后挥手切换视角（需摄像头；首次会懒加载 MediaPipe，之后走本地资源）

## 本地跑起来

```bash
python -m http.server 8080   # 打开 http://localhost:8080
```

注意：必须用 http(s) 访问，直接双击 `index.html`（file://）时浏览器会因同源策略拒绝加载 wasm。

## 来源与许可

- 原作者：[xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)
- 许可：[MIT](LICENSE)（原始版权声明保留在 LICENSE 中）
- 本仓库是部署副本，改动仅三处：依赖全部内联/本地化、MediaPipe 改按需加载、补了这批 vendor 文件。
