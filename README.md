# 道昭通｜相因动态交互界面（加入画面底纹版）

本版本已根据新图层文件更新：

- 新增 `assets/blob_texture.png` 画面底纹层；
- 画面底纹按照海报排版置于主体插画后方；
- 初始状态：骑鹿佣和浮云从左侧动态入场，台词隐藏；
- 点击“讨价还价”：显示台词 PNG 动效，并播放音频1；
- 点击“方言发音”：播放“相因”读音音频2；
- 点击“重新入场”：台词隐藏，骑鹿佣和浮云重新从左侧入场；
- 保留 iPhone 竖屏适配和原有按钮视觉逻辑。

## 音频文件预留位置

将真实音频放入以下路径：

- 音频1：`assets/audio/bargain_dialogue.mp3`
- 音频2：`assets/audio/xiangyin_pronunciation.mp3`

## GitHub Pages 部署方式

1. 下载 `xiangyin_blob_deploy_root_upload.zip`；
2. 解压后，将里面的 `index.html`、`assets/`、`README.md`、`generate_qr.py` 上传到 GitHub 仓库根目录；
3. 进入仓库 Settings → Pages；
4. Source 选择 `Deploy from a branch`；
5. Branch 选择 `main`，Folder 选择 `/root`；
6. 等待 GitHub Pages 生成网址；
7. 将 `generate_qr.py` 中的 `WEB_URL` 改成你的 GitHub Pages 真实网址，再运行生成二维码。
