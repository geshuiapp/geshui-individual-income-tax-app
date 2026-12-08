# 个人所得税 App 界面复刻（V2.1.5）

> 按个人所得税 App 的界面与操作顺序做的 Android 本地练习工具：个人信息、任职受雇、收入流水、收入纳税明细、专项附加扣除、家庭成员、银行卡、首页背景图与点击热区都可以自己填，用来练习资料录入和核对。数据只存本机，不连接税务系统，不提供报税 / 申报流程。个人独立开发，非官方，不能替代官方办税渠道。

**V2.1.5 入口修复**：我的页「家庭成员」「银行卡」单击进列表页（原来只弹改数量小窗，等于没有入口），长按仍是改数量；两页底部补回「＋ 添加」；列表卡片单击直接改数字、长按才删。其余功能与 2.1.4 一致。

| 首页 | 收入纳税明细 | 我的 |
|---|---|---|
| ![](screens/03_home_loggedin.png) | ![](screens/16_income_results.png) | ![](screens/04_profile_loggedin.png) |

## 入口

- **本仓库 APK 下载**：<https://github.com/geshuiapp/geshui-individual-income-tax-app/releases/tag/v2.1.5>
- **在线预览与下载页**：<https://geshuiapp.github.io/geshui2027/>
- **主仓库（完整说明与 Release）**：<https://github.com/geshuiapp/geshui2027>
- **主仓库 V2.1.5 发布页**：<https://github.com/geshuiapp/geshui2027/releases/tag/v2.1.5>
- **Gitee 镜像（说明与截图）**：<https://gitee.com/geshuiapp/geshui2027>
- **Gitee V2.1.5 发布页**：<https://gitee.com/geshuiapp/geshui2027/releases/tag/v2.1.5>
- **2026 历史归档**：<https://github.com/geshuiapp/geshui2026>

## 这个复刻版能做什么

- **界面与路径照原版做**：启动页、首页、五个标签、我的、收入纳税明细、任职受雇、专项附加扣除、关于与设置，页面结构与操作顺序按原 App 走。
- **数据自己造**：个人信息、受雇信息、收入流水、纳税明细、扣除、家庭成员都可以自己填，用来练习资料录入与核对。
- **本地存储**：录入的数据只在本机，换机或卸载即清空；只有激活、试用、反馈会联网。
- **算给你看**：按公开口径计算应纳税额与扣除，结果仅作参考。

## 下载

本仓库 Release 与主仓库 Release 的 APK 是同一构建：

- `geshui_v2.1.5.apk`（约 111.4 MB，直接安装）
- `geshui_manual_v2.1.0.pdf`（使用手册，随 2.1.0 版编写；2.1.5 的界面差异见发布说明，位于主仓库 v2.1.0 Release）
- `Geshui-2.1.5-APK.7z`（同一 APK 的 7z 压缩包，约 39.9 MB，解压即得 APK）：<https://github.com/geshuiapp/geshui2027/releases/download/v2.1.5/Geshui-2.1.5-APK.7z>

APK 校验值 SHA256：`985333329E7E2911CFE4053791018F1A00776A50FE4C2AE7D7AFE6281011103E`

版本号 `2.1.5`、versionCode `42`，包名不变，可直接覆盖升级，登录状态与本机数据保留。

## 说明

- 安装包在本仓库 Release 和主仓库 Release 各放一份，版本相同，任选其一即可。
- 与国家税务总局、各级税务机关、电子税务局及任何政府平台没有隶属、合作、授权或认证关系。
- 请勿在非官方工具中填写真实身份证号、银行卡号、纳税人识别号等敏感信息。
- Android 7.0 及以上可用；仅提供 Android 版本，不考虑 iOS。
