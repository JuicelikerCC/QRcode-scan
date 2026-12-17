# QRcode-scan

二维码隔屏传输的**接收端解码页**——纯静态、零后端、无数据上传、完全自包含。

## 工作原理

手机浏览器 HTTPS 打开本页 → 授权摄像头 → 扫描电脑屏幕上轮播的二维码 → 在本地把文件还原。

- **数据不上传**：文本/文件只走「屏幕 → 摄像头」光路，不经过任何服务器。
- **本页只是解码器**：不含任何用户数据；jsQR 解码库已随仓库一起提供，不依赖外部 CDN。
- **配套发送端**：`qr_transfer_poc/web/index.html`（你本机双击打开，完全离线）。

## 开启 GitHub Pages

仓库页面 → Settings → Pages → Build and deployment：
- Source: **Deploy from a branch**
- Branch: **master**（或 main，看实际分支名）/ **(root)**
- Save，等待约 1 分钟

访问地址：`https://juicelikercc.github.io/QRcode-scan/`

## 用法

1. 电脑打开发送端，选文本或文件，点「开始轮播」。
2. 手机打开上面的地址，点「开启摄像头」并授权。
3. 把屏幕二维码放进取景框稳住，收齐后点「保存文件」。

短文本可改用发送端的「生成静态二维码」，手机相机/微信扫一扫直接读字，零安装、零网络。
