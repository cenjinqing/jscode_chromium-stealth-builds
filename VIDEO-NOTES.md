# 视频介绍记录 · chromium-stealth-builds

> 来源视频：https://weixin.qq.com/sph/A4CZklc6Pu（账号「绿龙学AI」·「每天挖掘一个宝藏工具」· 2026-12-10）

## 视频里提到了吗

**没有直接提到**。视频只讲 CloakBrowser 本体。

但本仓是视频里那个「全绿通过」效果的**真正载体**：CloakBrowser 首次启动时从这里下载带指纹补丁的 Chromium（Release `v142.0.7444.175` 的 `cloakbrowser-linux-x64.tar.gz`，194.3 MB）。

## 与本仓关系

CloakBrowser（8 MB 代码）→ 运行时要这个仓的 194 MB 二进制 → 才跑得起来。本仓是供应链上权限最大的一环。

## 证据边界

视频未提及；关系来自 CloakBrowser 的 README 自述（"Used by cloakbrowser — auto-downloaded on first launch"）与本仓 Release 资产清单实测。
