# Full-duplex SpeechLM Tutorial

Full-duplex (全双工) 语音交互与 SpeechLM 系列模型的技术教程幻灯片。

页面入口：`index.html`（基于根目录发布时为站点首页）。

## 目录结构

```
FDTutorial/
├── index.html       # 教程幻灯片（单页 HTML）
├── assets/          # 幻灯片引用的图片素材
│   ├── 02-demo.png
│   ├── 02-full-duplex.png
│   ├── ...
└── README.md
```

## GitHub Pages 发布步骤（手动）

1. 将本仓库推送到 GitHub（远端已配置为 `https://github.com/Wizard-one/FDTutorial.git`）：
   ```bash
   git add -A
   git commit -m "Init Full-duplex SpeechLM tutorial"
   git push -u origin main
   ```
2. 打开仓库页面 → **Settings** → 左侧 **Pages**。
3. 在 **Build and deployment** 的 **Source** 下拉框选择 **Deploy from a branch**。
4. **Branch** 选择 `main`，文件夹选择 **/(root)**。
5. 点击 **Save**。稍等片刻（首次约 1 分钟），站点即可访问：
   `https://Wizard-one.github.io/FDTutorial/`

> 提示：因为发布的是静态 HTML，无需 Jekyll 构建，也可不勾选 "Use your GitHub Pages website"。

> 站点 URL 取决于仓库名：若仓库名为 `<yourname>/<repo>`，则地址为 `https://<yourname>.github.io/<repo>/`。本仓库对应用户 `Wizard-one`、仓库 `FDTutorial`。
