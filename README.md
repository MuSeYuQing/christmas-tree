# 圣诞树 · 互动网页

一棵会亮的粒子圣诞树。纯静态、单文件、零外部依赖，对方点开链接就能用，照片只存在他自己的浏览器里。

- 入口文件：`index.html`（CSS / JS 全部内联，没有任何 CDN、字体、贴图请求）
- 体积：约 42 KB，一个文件就是整个站点
- 断网可用（摄像头手势模块除外）

---

## 一、为什么用「Canvas 2D + 自己算 3D 投影」而不是 Three.js

| | 方案 A：Canvas 2D 粒子（本页采用） | 方案 B：Three.js WebGL |
|---|---|---|
| 体积 | 42 KB，单文件 | 需随包附带 three.min.js，约 600 KB+ |
| 离线 | 天然离线 | 库要本地化，否则依赖 CDN |
| 视觉 | 透视投影 + 加法混合 + 辉光贴图，出星河感 | 真 3D、可加后期，更接近影视效果 |
| 分享 | 一个文件发过去就能开 | 要连目录一起发 / 打包 |

本页没有用第三方库，但**自己在 Canvas 上做了 3D**：每颗粒子有 `(x, y, z)` 世界坐标，每帧按 yaw / pitch 旋转后做透视投影（`k = focal / (camDist - z)`）再画，粒子用 `globalCompositeOperation = 'lighter'` 叠加成辉光。所以它既有 WebGL 那种纵深感（拖拽能真的转起来、前后有大小虚实），又保持了单文件、断网可用的优点。粒子贴图是用离屏 canvas 现画的径向渐变，不加载任何图片。

如果以后想换真 3D：把相机参数和渲染循环换掉即可，其余交互、照片、存储逻辑都不用动。

---

## 二、目录结构

```
christmas-tree/
├── index.html      # 全部内容：HTML + CSS + JS + 文案配置
├── README.md       # 本文件
└── .github/workflows/pages.yml   # 自动部署到 GitHub Pages
```

`index.html` 内部分段组织（搜索 `====` 可快速定位）：

```
1. 可调参数 CONFIG       ← 名字、祝福语、配色、粒子数都在这里
2. 小工具
3. DOM
4. 画布尺寸 / 相机
5. 粒子贴图（离屏生成）
6. 圣诞树粒子
7. 雪 / 星光爆发
8. 渲染
9. 相机交互（拖拽 / 惯性 / 缩放 / 键盘）
10. 照片：IndexedDB 存取
11. 照片：压缩 / 卡片 / 大图
12. 音效（WebAudio 现场合成，不加载音频文件）
13. 手势模块接口（占位，见第七节）
14. 主循环
15. 启动
```

---

## 三、想改的东西在哪

打开 `index.html`，最上面的 `CONFIG` 就是全部开关：

```js
const CONFIG = {
  eyebrow: 'Merry Christmas',
  title: '圣诞快乐',
  to: '',                       // 收件人，例如 '给 小鹿'；留空则不显示
  blessing: '愿这棵树上的每一束光，都替我照亮你这一年的路。',
  signature: '—— 写给你',
  emptyHint: '树还在等照片。点下面的「放照片」，把我们的合影挂上去 ✨',

  colors: { green, mint, gold, warm, lights[...] },  // 配色
  particleCount: 0,   // 0 = 按屏幕面积自适应（约 760~1900）；写死数字可固定
  treeHeight: 2.35, treeRadius: 0.92,
  spiralArms: 4,      // 螺旋条数
  spiralTurns: 7.5,   // 从底到顶转几圈
  autoSpin: 0.16,     // 自动旋转速度（弧度/秒），改 0 就不自动转
  maxPhotos: 8,
  cardWidth: 118,     // 桌面卡片宽度，手机自动缩到 84
  photoMaxEdge: 1280, photoQuality: 0.85   // 压图参数
};
```

改完直接刷新即可，不需要构建。

---

## 四、本地调试

摄像头只在 `https://` 或 `localhost` 下可用，`file://` 双击打开会被浏览器禁用摄像头（树本身的动画、拖拽、缩放、照片功能不受影响）。

```bash
# 方式一
python3 -m http.server 8080
# 打开 http://localhost:8080

# 方式二
npx serve .
```

---

## 五、部署（四选一，都是 HTTPS）

### 1. GitHub Pages（本仓库已配好自动部署）

仓库 Settings → Pages → Source 选 `GitHub Actions`，之后每次 push 到 `main` 都会自动发布。
也可以手动：Settings → Pages → Source 选 `Deploy from a branch` → 分支 `main` / 目录 `/ (root)`。
地址：`https://<账号>.github.io/christmas-tree/`

### 2. Vercel

```bash
npx vercel --prod        # 目录里没有 package.json 也能直接部署静态文件
```

或网页端 New Project → 导入仓库 → Framework 选 `Other` → 直接 Deploy。

### 3. Netlify

网页端 Add new site → Deploy manually，把 `index.html` 拖进上传框即可；
或者 `npx netlify deploy --prod --dir=.`。

### 4. Cloudflare Pages

网页端 Create a project → Direct Upload，把 `index.html` 拖进去，得到 `https://xxx.pages.dev`。

四种方式拿到的都是 HTTPS 链接，手机浏览器直接打开，无需安装任何东西。

---

## 六、照片存哪里（IndexedDB 结构）

照片**不经过任何服务器**，压缩后以 Blob 存进访问者自己浏览器的 IndexedDB：

```
数据库：xmas-tree-photos   版本：1
对象仓库：photos
   keyPath     : 'id'（自增主键）
   index       : 'createdAt'
   value 结构  :
     {
       id        : 1,                       // 自增，决定环上的顺序
       blob      : Blob,                    // JPEG 二进制（最长边 ≤1280，质量 0.85）
       name      : 'IMG_0001.jpg',          // 原始文件名，仅作记录
       type      : 'image/jpeg',
       createdAt : 1765324800000            // 毫秒时间戳
     }
```

读取流程：页面启动 → `openDB()` → `getAll()` 按 `id` 升序 → 每张 `URL.createObjectURL(blob)` 生成卡片。
删除流程：`delete(id)` + `revokeObjectURL`，不留脏数据。
刷新、关掉浏览器再打开，照片都还在；换一台设备或换一个浏览器就是空的（这正是「只留在本机」的意思）。

为什么不用 localStorage：它只能存字符串、上限约 5 MB，几张手机照片就爆；IndexedDB 天生支持 Blob，容量按配额走（通常几百 MB 起）。

浏览器隐私模式 / 禁用存储时：`openDB()` 失败会静默降级，照片只在本次会话内有效，页面不报错，只弹一句提示。

---

## 七、手势模块（已留接口，未打包模型）

页面上「手势模式」按钮会先检查环境：非 HTTPS / 无摄像头会直接给出原因并继续用鼠标触摸操作，不会报错。

接口挂在 `window.ChristmasGesture`：

```js
ChristmasGesture.rotate(deltaYaw)   // 手掌横向移动 → 转视角
ChristmasGesture.zoom(deltaScale)   // 捏合开合   → 缩放
ChristmasGesture.click()            // 握拳 / 张掌 → 撒星光
ChristmasGesture.power(t)           // 0~1      → 惯性强度
ChristmasGesture.active = true      // 打开开关后上面几个才生效
```

接 MediaPipe Hands 的做法：

1. 下载 `@mediapipe/hands` 的 `hands_solution_packed_assets_loader.js`、`hands_solution_simd_wasm_bin.js/.wasm`、`hands.js` 和 `hand_landmark_full.tflite`，放到站点目录下（例如 `vendor/mediapipe/`），并把 `locateFile` 指到该目录——不要运行时从 CDN 拉。
2. 在 `ChristmasGesture.enable()` 里创建 `Hands` 实例、开摄像头（`getUserMedia({video:true})`）、每帧 `send()`。
3. 在 `onResults` 回调里把关键点换算成上面四个调用：手腕 x 位移 → `rotate()`；拇指尖与食指尖距离 → `zoom()`；握拳/张开的手势判定 → `click()`；手掌张开度 → `power()`。
4. 识别不到手 / 摄像头断开 → `disable()`，页面自动回到鼠标触摸模式。

注意：模型文件不进 `index.html`（体积大且要 wasm），所以它天然是一个「可选附加目录」，不加也不影响主页面。

---

## 八、验收自查

| 项 | 结果 |
|---|---|
| 断网打开，树动画 / 拖拽 / 滚轮缩放 / 点击撒星光 | 全部资源内联，无任何网络请求 |
| 上传 8 张，刷新后仍在，可看大图、可删除 | 已实测（刷新后 8/8 恢复） |
| 桌面 + 手机竖屏 | 断点 640px 切换布局，卡片宽度与轨道随屏宽调整 |
| 推到 Pages 等平台，HTTPS 直接打开 | 单文件，无构建步骤 |
| 文案 / 配色 / 粒子数集中可调 | 全部在 `CONFIG` |

---

## 九、参考与署名

界面与代码为原创实现（自写 3D 投影 + 自写粒子系统），**没有复制下列仓库的代码**；它们的思路曾作为参考，在此致谢：

- Canvas 单文件版：https://github.com/Jason-wukefeng/christmas-tree-v17.6
- 3D MediaPipe 版：https://github.com/kK-2004/Ai-Gesture-Christmas-Tree
- 星河粒子版：https://github.com/zwxll/galaxy-christmas-tree

若你要对外开源本页，建议保留本节署名。
