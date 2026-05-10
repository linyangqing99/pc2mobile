# 快传 QuickPaste

电脑输入文字，手机扫码带走。

**👉 [在线体验](https://linyangqing99.github.io/pc2mobile/)**

## 为什么做这个？

想把一段文字从电脑发到手机，你可能要：打开微信 → 找到文件传输助手 → 粘贴 → 发送 → 手机打开微信 → 找到消息 → 复制。

快传只做一件事：**输入文字 → 生成二维码 → 手机扫码复制**。

## 特点

- **零登录** — 打开即用，不需要任何账号
- **零安装** — 纯网页，不需要装 App
- **零服务器** — 文字压缩后直接编码在二维码里，不经过任何服务器，隐私无忧
- **单文件** — 整个产品就一个 `index.html`，无构建、无依赖

## 工作原理

```
电脑输入文字 → pako 压缩 → base64url 编码 → 写入 URL hash → 生成二维码
手机扫码 → 打开网页 → 读取 URL hash → 解码解压 → 显示文字 → 一键复制
```

文字编码在 URL 的 `#` 之后（hash 部分），这部分**不会发送到服务器**，所有处理都在浏览器本地完成。

## 限制

- 文字上限约 1000 个中文字符（受 QR 码容量限制）
- 超长文本建议分多次传输

## 本地运行

```bash
# 任选一种方式启动本地服务器
python3 -m http.server 8080
# 或
npx serve .

# 然后打开 http://localhost:8080
```

## 技术栈

- 纯 HTML / CSS / JavaScript，无框架
- [pako](https://github.com/nodeca/pako) — zlib 压缩
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) — QR 码生成

## License

MIT
