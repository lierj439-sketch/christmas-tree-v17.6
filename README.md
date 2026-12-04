# christmas-tree-v17.6 · Gesture Interactive 🎄

一个单文件 HTML 圣诞树页面，基于 **Three.js 无关的纯 CSS/Canvas** 渲染，接入 **Google MediaPipe HandLandmarker** 实现摄像头手势交互。

## ✋ 手势指令

| 手势 | 指令效果 |
| --- | --- |
| 🖐 张开手掌 | 欢庆模式：树加速旋转、树身呼吸放大、雪花反重力向上飞升 |
| ✊ 握拳 | 安静模式：慢速自转、雪花正常飘落 |
| 👋 左右摆手 | 手掌水平位置带动树身左右摇摆 |
| 👌 拇指食指捏合 | 在树身上撒下一串彩灯 |
| 🖱 点击树身 | 不开启摄像头时的降级交互：同样可撒彩灯 |

## 🚀 本地运行

直接双击 `index.html` 即可查看静态效果；手势识别需要摄像头权限，建议通过本地 HTTP 服务打开：

```powershell
# 任选其一
npx serve .
# 或
python -m http.server 8080
```

然后访问 `http://localhost:8080`，点击右下角「📷 开启手势控制」并允许摄像头。

## 🌐 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `christmas-tree-v17.6`）；
2. 推送 `main` 分支：

```powershell
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

3. 仓库 **Settings → Pages**，Source 选择 `main` 分支 `/ (root)`，保存后即可通过
   `https://<你的用户名>.github.io/christmas-tree-v17.6/` 访问。

> 注意：摄像头（`getUserMedia`）要求页面运行在 **HTTPS** 或 `localhost` 环境下，GitHub Pages 默认 HTTPS 可直接使用。

## 📁 文件结构

```
christmas-tree-v17.6/
├── index.html   # 页面 + 雪花画布 + 彩灯 + MediaPipe 手势识别（单文件）
└── README.md
```

Made with ❤ · Merry Christmas
