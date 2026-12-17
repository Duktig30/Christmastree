# 圣诞树项目 · Merry Christmas

单文件 Three.js + MediaPipe 交互装置：黑底场景里用 1500 个装饰粒子拼出螺旋圆锥圣诞树，2500 个浮尘粒子做氛围，摄像头手势（握拳 / 张开 / 捏合）切换三种形态。仓库内 `photos/` 的照片会在页面启动时自动挂上树（相框上限 50，现有 50 张，已满）。

## 目录结构

```
圣诞树项目/                 ← 对应 GitHub 仓库根目录
├── index.html              # 唯一代码文件：HTML + CSS + ES Module JS 全在里面
├── README.md               # 本说明
├── wrangler.toml           # Cloudflare Workers 部署配置（[assets] directory = "."）
└── photos/                 # 常驻照片（部署后所有访客可见）
    ├── 01.jpg … 50.jpg     # 已压缩到长边 1280、去掉 EXIF 的 JPEG
    └── manifest.json       # 照片文件名清单，index.html 启动时读取
```

| 项 | 说明 |
| --- | --- |
| 单文件 HTML | `index.html`，无构建步骤、无本地依赖 |
| 3D 引擎 | Three.js v0.160.0（`three` + `three/addons/`） |
| 计算机视觉 | MediaPipe Tasks Vision v0.10.3（`HandLandmarker`，`delegate: "GPU"`） |
| 字体 | Google Fonts：`Cinzel` + `Noto Serif SC`，正文西文用 Times New Roman |
| CDN 依赖 | jsDelivr（three.js、addons、tasks-vision）、Google Storage（手部模型 `.task`）、Google Fonts |

## 在线访问（GitHub Pages）

部署完成后地址：`https://duktig30.github.io/Christmastree/`

> 注意：GitHub Pages 只识别 `index.html` 作为目录首页，文件名不能是 `圣诞树.html`。
> 免费账户只能从 **public** 仓库发布 Pages；private 仓库需 GitHub Pro，或改用 Vercel / Netlify / Cloudflare Pages（均可绑定 private 仓库）。

发布步骤：

1. 仓库根目录放 `index.html`、`README.md`、`photos/`（网页端 Add file → Upload files 拖入即可，或按 `.` 打开 github.dev 改名）。
2. 仓库 **Settings → Pages → Build and deployment**：Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，Save。
3. 等 1–2 分钟，Actions 里 `pages build and deployment` 变绿后访问上面的地址。
4. 摄像头：https 页面才允许 `getUserMedia`；首次打开若未弹授权，点一下页面会再次申请，浏览器询问时点「允许」。

## 照片（仓库 `photos/`，相框上限 50）

页面上的 `ADD MEMORIES` 上传按钮已移除，照片只从仓库 `photos/` 加载；树上相框总数上限 **50**（`MAX_PHOTOS = 50`），**一张照片一个框**，默认的 8 张 "JOYEUX NOEL" 相框已从树上移除：

- 页面启动时 `loadGallery()` 读取 `photos/manifest.json`，把清单里的每张图建相框、按清单顺序均匀挂到树上，并参与「聚焦模式」随机抽取；清单超过 50 张只取前 50 张。
- 现有 50 张已填满 50 个框。再要加照片需同时删掉 1 张旧图，保持清单 ≤ 50 个文件；新增时把图片放进 `photos/` 并按 `01.jpg…` 连续编号，在 `manifest.json` 里按顺序列出文件名，重新提交这两个改动即可，无需改 `index.html`。
- 相框贴图比例约 **0.73（竖版 3:4 ≈ 0.75）**，直接拉伸不裁切；方形或 9:16 照片会被拉宽/压窄，补充照片建议按竖版 3:4 提供。
- 相框沿一条 10 圈的粗螺旋分布（`PHOTO_TURNS = 10`，`t ∈ [0.07, 0.84]`），50 张时任意两框中心距 ≥ 2.26，相框（1.64 × 2.15）互不遮挡。
- 若仓库是 public，`photos/` 里的照片**任何人（包括搜索引擎）都能直接访问**。照片属于个人生活照时，优先用 private 仓库 + Vercel / Netlify / Cloudflare Pages 部署，或接受公开后再发布。

## 本地运行

- 只看场景：直接双击 `index.html`（仓库照片不会加载，因为 `file://` 下 `fetch` 被禁止）。
- 完整功能（含 `photos/` 与摄像头）：在项目目录起本地服务后访问 `http://localhost:8000/`：

```bash
cd 圣诞树项目
python -m http.server 8000
# 或
npx serve .
```

## 交互

| 操作 | 效果 |
| --- | --- |
| 键盘 `H` | 显示 / 隐藏标题（`#ui` 切换 `.ui-hidden`） |
| 键盘 `1` / `2` / `3` | 树模式 / 散落模式 / 聚焦模式（已在聚焦时按 `3` 换一张照片） |
| 键盘 `空格` | 在三种模式间循环 |
| 握拳（四指尖到手腕平均距离 < 0.25） | 树模式 |
| 张开手掌（平均距离 > 0.4） | 散落模式：粒子在半径 8~20 球壳内漂移、各自旋转，越过半径 25 反弹 |
| 捏合（拇指-食指距离 < 0.05） | 聚焦模式：随机一张照片飞到 `(0, 0, 35)`、放大 4.5 倍、正对镜头 |
| 手掌移动（landmark 9） | 映射为 `mainGroup.rotation.y / .x` |

## 代码地图（`index.html` 中的 `class ChristmasTree`）

| 方法 | 职责 |
| --- | --- |
| `initThree()` | 渲染器（antialias、Reinhard、曝光 2.2）、场景、相机 `(0,2,50)`、根容器 `mainGroup` |
| `initEnvironment()` | `RoomEnvironment` + `PMREMGenerator` 环境反射贴图 |
| `initPostProcessing()` | `EffectComposer` → `RenderPass` → `UnrealBloomPass(0.45, 0.4, 0.7)` → `OutputPass` |
| `initLights()` | 环境光 0.6、树内橙色点光 2、金色主光 1200、蓝色辅光 600 |
| `initAssets()` | 金 / 深绿 `MeshStandardMaterial`、金 / 红 `MeshPhysicalMaterial`（clearcoat）、相框金、手杖材质与共享几何体 |
| `createCandyCaneTexture()` | Canvas 2D 白底红斜纹（`#aa0000`、`lineWidth 40`）→ `CanvasTexture` |
| `createCandyCaneGeometry()` | `CatmullRomCurve3` 弯钩路径 → `TubeGeometry` |
| `createPhotoFrame()` | 金色 `BoxGeometry` 背板 + 四条金色边框 + 照片平面 |
| `buildTreeParticles()` | 1500 主体粒子（90 手杖 + 810 方块 + 600 圆球，不含相框），`angle = t*50*PI`、`radius = maxRadius*(1-t)`、`y = t*24 - 12` |
| `buildDust()` / `updateDust()` | 2500 浮尘 `Points`，缓慢上升 + 摆动循环 |
| `applyModeTarget()` | 三种模式下每个粒子的目标位置 / 缩放 / 朝向 |
| `onModeChange()` | 检测到 `STATE.mode` 改变后重算全部目标、随机选聚焦照片 |
| `updateRotation()` | 手部旋转平滑跟随 / 聚焦回正 / 无手缓慢自转 |
| `animate()` | 主循环：手势推理 → 模式切换检测 → 旋转 → 粒子更新 → 聚焦照片 `lookAt` → 渲染 |
| `addPhotoToScene(texture, index, total)` | 照片接入：建相框、按 `index / total` 沿 10 圈粗螺旋均匀定位（`t ∈ [0.07, 0.84]`）、分配散落位置 / 远景位置，并按当前模式接管 |
| `loadGallery()` | 读取 `photos/manifest.json`，最多取前 `MAX_PHOTOS = 50` 张，逐张 `addPhotoToScene(t, index, list.length)` |
| `bindUI()` | H 键、1/2/3/空格、窗口 resize |
| `initMediaPipe()` | `FilesetResolver` + `HandLandmarker.createFromOptions`（GPU / VIDEO / numHands 1） |
| `startWebcam()` / `updateHand()` | 摄像头 160×120，逐帧 `detectForVideo`，无手 250ms 判定释放 |
| `processGestures(result)` | 读 `result.landmarks[0]`，landmark 9 映射旋转，捏合 / 握拳 / 张开 → 写 `STATE.mode` |

## 全局状态

- `STATE.mode`：`'TREE' | 'SCATTER' | 'FOCUS'`，手势与键盘都直接改写它，`animate()` 对比 `currentMode` 触发 `onModeChange`。
- `STATE.focus`：当前聚焦的照片 `Particle`。
- `STATE.hand` / `STATE.rotTarget`：手部是否在线、旋转锚点、目标欧拉角。

## 参考片段对照

| 参考片段 | 落点 |
| --- | --- |
| `:root { --gold; --cream; --bg }` | `<style>` 顶部 `:root` |
| `h1 { linear-gradient(to bottom, #ffffff, var(--gold)) … drop-shadow(0 0 15px …) }` | `<style>` 中 `h1` 规则（`.title` 只管定位与字体） |
| `.glass-btn { rgba(255,255,255,0.05); backdrop-filter: blur(10px); border: 1px solid var(--gold); transition: all 0.3s ease }` | 已随 `ADD MEMORIES` 按钮一起删除（`.upload-wrapper` / `.upload-btn` / `#photoInput` 同步移除） |
| `angle = t * 50 * Math.PI` / `radius = maxRadius * (1 - t)` / `y = (t * 24) - 12` | `buildTreeParticles()` |
| `p.scatterPos.add(p.velocity)` / `length() > 25 → velocity.negate()` / `rotation.x += rotSpeed.x` | `Particle.update()` 的 `SCATTER` 分支 |
| `targetPos.set(0, 0, 35)` / `targetScale = 4.5` / `p.mesh.lookAt(camera.position)` | `applyModeTarget()` 的 `FOCUS` 分支 + `animate()` 每帧 `lookAt` |

## 与参考片段的差异说明

1. **捏合优先**：参考片段里捏合判定后没有 `else`，随后的 `avgTipDist < 0.25` 可能把刚写入的 `FOCUS` 覆盖成 `TREE`；这里改为 `if / else if / else if`。
2. **3 帧确认**：连续 3 帧同一手势才写 `STATE.mode`，过滤 landmark 抖动（参考片段为单帧直接赋值）。
3. **额外 `OutputPass`**：`EffectComposer` 渲染到 render target 时 three.js 会跳过色调映射，必须由 `OutputPass` 补上，否则 `toneMappingExposure = 2.2` 不起作用。
4. **`rotSpeed` 三维**：参考片段只写了 `rotation.x += rotSpeed.x`，这里同时叠加 `y`、`z` 分量做翻飞。
5. **键盘 1 / 2 / 3 / 空格**：参考片段无，作为无摄像头时的备用切换，不改动任何 UI 文案。
6. **`photos/` 常驻加载**：参考片段无，`loadGallery()` 读 `manifest.json` 把仓库照片挂上树；无 manifest 时静默跳过。
7. **默认相框移除 / 上限 50**：`buildTreeParticles()` 不再生成 8 个默认 "JOYEUX NOEL" 相框（`createDefaultPhotoTexture()` 一并删除），相框全部来自 `photos/`，上限 `MAX_PHOTOS = 50`，一张照片一个框。

## 常见问题

- **手势没反应**：先看控制台是否报模型加载失败。手部模型来自 `storage.googleapis.com`，国内网络可能不稳定；可换网络或开代理后刷新。键盘 `1/2/3` 仍可切换模式。
- **页面一直 LOADING**：cdn.jsdelivr.net 未加载成功，换网络或改用其他 CDN 镜像。
- **摄像头不弹窗**：确认是 `https://` 或 `localhost` 打开；首次未授权时点一下页面。
