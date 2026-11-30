# Christmas Tree · v17.6 🎄

一个单文件 3D 粒子圣诞树网页：Canvas 手写透视投影 + 加色混合光点，无任何框架、无外部依赖，双击即开。

## 效果

- 6 条螺旋枝干 + 内部体积粒子，约 2,500 个光点
- 210 颗彩灯呼吸闪烁，顶部五角星带光晕与四道光柱
- 飘雪（分层视差）、夜空闪烁星点、地面暖光
- 交互：拖动旋转、滚轮缩放、点击撒雪
- 右下角音乐开关：WebAudio 实时合成《Jingle Bells》，无需音频文件
- 响应式：桌面与手机竖屏分别适配构图

## 本地预览

直接双击 `index.html`，或：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 部署到 GitHub Pages

方式一（网页上传，最快）：

1. 新建一个 public 仓库
2. 上传本目录所有文件（`index.html` 必须在根目录）
3. Settings → Pages → Source 选 `Deploy from a branch` → `main` / `/ (root)` → Save
4. 约 1 分钟后访问 `https://<用户名>.github.io/<仓库名>/`

方式二（命令行，已登录 gh）：

```bash
gh repo create christmas-tree --public --source=. --push
gh api -X POST repos/:owner/christmas-tree/pages -f source[branch]=main -f source[path]=/
```

## 说明

- 字体走 `miaoda.feishu.cn` 自托管镜像（Cinzel / Noto Serif SC），加载失败时回落到系统衬线字体，页面不受影响。
- 全部逻辑内联在 `index.html`，没有任何构建步骤。
