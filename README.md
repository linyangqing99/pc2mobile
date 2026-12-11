# 快传 QuickPaste

电脑和手机扫码互传文字。无需登录或安装，电脑无需摄像头。

**👉 [在线体验](https://linyangqing99.github.io/pc2mobile/)**

## 使用方法

- **[电脑 → 手机](https://linyangqing99.github.io/pc2mobile/)** — 在电脑上输入文字，点击「生成二维码」，用手机扫码打开并复制。
- **[手机 → 电脑](https://linyangqing99.github.io/pc2mobile/#mobile2pc)** — 在电脑上选「手机 → 电脑」，用手机相机扫描配对码，在打开的页面输入文字，点击「发送到电脑」。电脑收到后即可复制，手机会显示送达确认。

配对码 5 分钟内有效。配对后可以连续发送，电脑显示最新一条。空闲 5 分钟后需要重新配对。

## 工作原理

```
电脑输入文字 → pako 压缩 → base64url 编码 → 写入 URL hash → 生成二维码
手机扫码 → 打开网页 → 读取 URL hash → 解码解压 → 显示文字 → 一键复制
```

电脑发往手机时，文字编码在 URL 的 `#` 之后（hash 部分），这部分不会随网页请求发送到服务器。持有二维码或完整链接的人可以读取文字。

手机发往电脑时，电脑浏览器生成随机密钥，通过配对链接的 `#` 片段交给手机。两端用 Web Crypto 的 AES-256-GCM 加密消息和回执，通过 [Piping Server](https://github.com/nwtgck/piping-server) 的公共实例 `ppng.io` 中转密文。每条消息使用新的随机路径，双方均需联网并保持页面打开。请只将配对码或配对链接交给自己的设备。

## 限制

- 每次最多 1000 个字符，电脑生成二维码时还受压缩后容量限制
- 超长文本建议分多次传输

## 本地运行

```bash
# 任选一种方式启动本地服务器
python3 -m http.server 8080
# 或
npx serve .

# 然后打开 http://localhost:8080
```

在同一台电脑上测试反向传输时，可将「复制配对链接」得到的地址粘贴到另一个标签页。用手机实测时，请使用两台设备都可访问的 HTTPS 地址。

## 技术栈

- 纯 HTML / CSS / JavaScript，无框架
- [pako](https://github.com/nodeca/pako) — zlib 压缩
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) — QR 码生成

## License

MIT
