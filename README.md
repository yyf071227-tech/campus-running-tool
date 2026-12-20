# 校园跑助手 · 在线更新与发布仓库

本仓库只放**在线更新清单**与 **Windows 轻量热补丁**（`update_manifest.json`、`win_app_patch.zip`）。
Windows 完整安装包向卖家获取；macOS 完整安装包可从本仓库的 [Releases](../../releases/tag/v1.1.1) 下载，或向卖家获取。

## 当前版本 v1.1.1（验证守卫）

- 跑步中自动识别人脸识别 / 滑块 / 验证码等验证弹窗：**自动暂停并原地驻留**、响铃 + 气泡提醒；本人完成后**连续两次确认干净自动继续跑**。
- Windows 买断版、Windows 双机定制版共用同一份在线补丁，自动识别版本，不重装、不重新激活。
- macOS 买断版为完整 `.app` 包（Release 附件，ZIP 内已含新教程）。
- 客户无需安装 Python 或任何脚本：收到更新提示点「立即一键更新」，本人完成弹窗里的验证即可。

## 下载地址

- 在线更新清单：`https://raw.githubusercontent.com/yyf071227-tech/campus-running-tool/master/update_manifest.json`
- Windows 热补丁：`https://github.com/yyf071227-tech/campus-running-tool/releases/download/v1.1.1/win_app_patch.zip`
- macOS 完整包（v1.1.1，89.5MB）：`https://github.com/yyf071227-tech/campus-running-tool/releases/download/v1.1.1/campusrun-mac-v1.1.1.zip`

## 说明

- 请通过软件内的「检查更新 / 立即一键更新」升级；Windows 补丁只替换 `app/` 代码与教程，**不会动 `data/license.dat`、路线和历史记录**。
- 不 Root 状态下无法隐藏系统「模拟位置」标记、也无法伪造传感器；验证守卫只是帮您**及时暂停、不白跑**，不能破解人脸或验证码，请本人配合完成验证并遵守学校规定。
- 旧版更新源（Gitee）已不再使用，v1.1.1 起统一使用 GitHub 更新通道。


> v1.1.1 更新器下载支持断点续传（HTTP Range 重试）与完整包 SHA-256 校验；Windows 补丁与 macOS 完整包均由更新清单下发校验值。
