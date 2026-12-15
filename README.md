# 圣诞树项目 · Merry Christmas

单文件 Three.js + MediaPipe 交互装置：黑底场景里用 1500 个装饰粒子拼出螺旋圆锥圣诞树，2500 个浮尘粒子做氛围，摄像头手势（握拳 / 张开 / 捏合）切换三种形态。仓库内 `photos/` 的照片会自动挂上树，也可在页面里临时上传自己的照片。

## 目录结构

```
圣诞树项目/                 ← 对应 GitHub 仓库根目录
├── index.html              # 唯一代码文件：HTML + CSS + ES Module JS 全在里面
├── README.md               # 本说明
└── photos/                 # 常驻照片（部署后所有访客可见）
    ├── 01.jpg … 36.jpg     # 已压缩到长边 1280、去掉 EXIF 的 JPEG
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

## 照片的两种来源

| 来源 | 谁能看到 | 是否持久 |
| --- | --- | --- |
| 页面按钮 `ADD MEMORIES` 当场上传 | 只有当前这次打开的自己 | 否，刷新即消失（只存在浏览器内存里，不会写回仓库） |
| 仓库 `photos/` + `manifest.json` | 所有访问者 | 是，随仓库部署 |

- 新增仓库照片：把图片放进 `photos/`，在 `manifest.json` 里追加文件名（如 `"37.jpg"`），重新上传这两个改动即可，无需改 `index.html`。
- 若仓库是 public，`photos/` 里的照片**任何人（包括搜索引擎）都能直接访问**。照片属于个人生活照时，优先用 private 仓库 + Vercel / Netlify / Cloudflare Pages 部署，或接受公开后再发布。

## 本地运行

- 只看场景：直接双击 `index.html`（仓库照片不会加载，因为 `file://` 下 `fetch` 被禁止；上传按钮仍可用）。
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
| 键盘 `H` | 显示 / 隐藏标题与控件（`.ui-hidden`） |
| 键盘 `1` / `2` / `3` | 树模式 / 散落模式 / 聚焦模式（已在聚焦时按 `3` 换一张照片） |
| 键盘 `空格` | 在三种模式间循环 |
| `ADD MEMORIES` | 临时上传本地图片（可多选），包进金色相框挂到树上 |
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
| `createDefaultPhotoTexture()` | Canvas 2D 绘制 "JOYEUX NOEL" 默认照片 |
| `createPhotoFrame()` | 金色 `BoxGeometry` 背板 + 四条金色边框 + 照片平面 |
| `buildTreeParticles()` | 1500 主体粒子（8 默认照片 + 90 手杖 + 802 方块 + 600 圆球），`angle = t*50*PI`、`radius = maxRadius*(1-t)`、`y = t*24 - 12` |
| `buildDust()` / `updateDust()` | 2500 浮尘 `Points`，缓慢上升 + 摆动循环 |
| `applyModeTarget()` | 三种模式下每个粒子的目标位置 / 缩放 / 朝向 |
| `onModeChange()` | 检测到 `STATE.mode` 改变后重算全部目标、随机选聚焦照片 |
| `updateRotation()` | 手部旋转平滑跟随 / 聚焦回正 / 无手缓慢自转 |
| `animate()` | 主循环：手势推理 → 模式切换检测 → 旋转 → 粒子更新 → 聚焦照片 `lookAt` → 渲染 |
| `addPhotoToScene()` | 新照片接入：建相框、分配树槽位 / 散落位置 / 远景位置，并按当前模式接管 |
| `loadGallery()` | 读取 `photos/manifest.json`，把仓库照片逐张 `addPhotoToScene` |
| `bindUI()` | H 键、1/2/3/空格、上传 `change`（`FileReader` → `TextureLoader` → `sRGB` → `addPhotoToScene`）、resize |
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
| `.glass-btn { rgba(255,255,255,0.05); backdrop-filter: blur(10px); border: 1px solid var(--gold); transition: all 0.3s ease }` | `<label class="upload-btn glass-btn">` |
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

## 常见问题

- **手势没反应**：先看控制台是否报模型加载失败。手部模型来自 `storage.googleapis.com`，国内网络可能不稳定；可换网络或开代理后刷新。键盘 `1/2/3` 仍可切换模式。
- **页面一直 LOADING**：cdn.jsdelivr.net 未加载成功，换网络或改用其他 CDN 镜像。
- **摄像头不弹窗**：确认是 `https://` 或 `localhost` 打开；首次未授权时点一下页面。
