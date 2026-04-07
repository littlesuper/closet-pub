# 衣刻 (Yike) — 隐私政策 / Privacy Policy

**更新日期 / Last Updated**: 2026-04-07

## 概述

衣刻 (Yike) 尊重并保护用户隐私。本应用是一款本地优先的智能衣橱管理工具,所有衣物数据默认仅保存在你的设备本地,不会上传到我们的服务器。

## 我们会处理哪些信息

1. **衣物图片与属性**:用于生成搭配与统计报告,默认仅存储在设备本地的 IndexedDB 中。
2. **位置(可选)**:用于获取天气信息,提升穿搭建议准确度。仅在你授权后使用,不会上传到我们的服务器。
3. **行为指标(本地)**:用于展示推荐采纳率等统计,仅存储于本地,不会上传。

## 第三方服务说明

1. **天气服务**:调用 [wttr.in](https://wttr.in) 获取天气信息,可能包含你授权的大致位置坐标。
2. **AI 识别服务(可选)**:当你在「AI 设置」中配置 API Key 后,上传的衣物图片会发送到你选择的 AI 服务商(如 OpenRouter / Claude / OpenAI / Gemini / DeepSeek / MiniMax)进行识别。请参考对应服务商的隐私政策。
3. 若未配置 AI Key,App 使用手动录入模式,不会上传任何图片。

## 数据存储与安全

- 所有衣物数据存储在设备本地 IndexedDB,不会同步到任何云端。
- API Key 使用 AES-GCM 256 位加密后保存在本地 localStorage。
- 卸载 App 即清除所有本地数据。

## 你的数据控制权

- 你可以随时在「我」页面导出、导入或清空全部本地数据。
- 你可以在「AI 设置」中随时删除 API Key 或切换到手动模式。
- 你可以在 iOS 系统设置中随时撤销定位权限。

## 儿童隐私

本 App 不针对 13 岁以下儿童设计,也不会有意收集儿童的个人信息。

## 联系我们

如对隐私政策有任何疑问,请联系:

- **GitHub Issues**: https://github.com/littlesuper/closet-app/issues
- **Email**: littlesuper@gmail.com

---

## English Summary

**Yike** is a local-first smart wardrobe app. All wardrobe data is stored locally on your device (IndexedDB) by default and is **not uploaded to our servers**.

### Data We Handle
1. **Clothing photos & attributes** — stored locally for outfit generation and statistics.
2. **Location (optional)** — used only with your permission to fetch weather; not uploaded to us.
3. **Local behavior metrics** — stored locally for in-app statistics; never uploaded.

### Third-Party Services
1. **Weather**: [wttr.in](https://wttr.in) — may receive your approximate coordinates.
2. **AI recognition (optional)**: When you configure an API key, clothing images are sent to your chosen AI provider (OpenRouter / Claude / OpenAI / Gemini / DeepSeek / MiniMax). Refer to their privacy policies.
3. Without an API key, the app uses manual entry — no images are uploaded.

### Storage & Security
- All wardrobe data stays in local IndexedDB — never synced to any cloud.
- API keys are encrypted with AES-GCM 256-bit before being stored in localStorage.
- Uninstalling the app deletes all local data.

### Your Controls
- Export / Import / Clear all data via the "Me" page anytime.
- Delete API key or switch to manual mode anytime in AI Settings.
- Revoke location permission anytime via iOS Settings.

### Children's Privacy
Yike is not directed to children under 13 and does not knowingly collect personal information from children.

### Contact
- GitHub Issues: https://github.com/littlesuper/closet-app/issues
- Email: littlesuper@gmail.com
