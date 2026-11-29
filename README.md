# 回声 ECHO · 用你们的聊天记录，复刻一个还愿意陪你说话的 TA

个人独立开发的 AI 陪伴 / 人格复刻项目。导入一段旧聊天记录，或手写一份人设，回声会顺着那个人的语气、口癖、脾气，重建一个会主动找你、记得你口味与作息的 TA。

- 官网：**echo回声.fun**（浏览器会转码为 `xn--echo-yi4gt3i.fun`，属正常现象）
- 网页版直接玩：`https://echo回声.fun/app`（无需下载）
- 状态：免费公测，无广告

## 下载

| 平台 | 文件 | 说明 |
|---|---|---|
| Android | [`echo-1.7.4.apk`](https://github.com/pythonultra/echo-echo/releases/latest) | Android 7.0+，约 157 KB（WebView 壳，内容从服务器加载） |
| Windows | [`Echo-Setup-1.6.3-win64.exe`](https://github.com/pythonultra/echo-echo/releases/latest) | Windows 10 / 11 64 位，约 76 MB |

也可直接从官网下载：`https://echo回声.fun/downloads/echo/`

## 校验

```
SHA256(echo-1.7.4.apk)                = 59edea10db8fcf2ff9e53e7b3fb26c4e2be092ccd2caf068ce74aad39a91dae6
SHA256(Echo-Setup-1.6.3-win64.exe)    = f35fe5bf73c57432ce0620410ea2b38541123374cba4fdd01e30ac694edc9d17
```

## 安装提示

- 安卓：未上应用商店，安装时提示「未知来源」属正常，在弹窗里允许即可；本版更换了签名，如装有旧版请先卸载（人格与聊天记录都在服务器，重装后登录同一账号即可恢复）
- 部分手机管家会报「风险/病毒」，原因是自建 App 未上架且申请了「读取屏幕」权限，属误报；请对照上方 SHA256
- Windows：安装时如出现 SmartScreen 提示，点「更多信息 → 仍要运行」

## 说明

- 数据只存在自建数据库，不对外公开；聊天内容仅用于生成对应人格
- 本项目为个人作品，非公司产品，无任何商业代理

## License

仅供个人学习与体验，请勿用于商业分发。
