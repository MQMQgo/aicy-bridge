# LSPosed 模块仓库分发

**本项目是 AI 辅助氛围编程（Vibe Coding）的产物。** v0.5.4 适配 Aicy 13.2.0 和 13.2.1，实际对话仍待 Flyme 真机复测，详见[验证记录](../VALIDATION.md)。

## 官方收录状态

2026-12-13，[收录申请 #3125](https://github.com/Xposed-Modules-Repo/submission/issues/3125)获批。[LSPosed 官方模块页](https://modules.lsposed.org/module/io.github.mqmqgo.aicybridge/)已公开列出 v0.5.4，可从模块页或[官方分发 Release](https://github.com/Xposed-Modules-Repo/io.github.mqmqgo.aicybridge/releases/tag/14-0.5.4)下载。源码仓库为 [MQMQgo/aicy-bridge](https://github.com/MQMQgo/aicy-bridge)。

## 统一安装包名

后续公开版本只用 `io.github.mqmqgo.aicybridge`，通过 [LSPosed 官方分发仓库](https://github.com/Xposed-Modules-Repo/io.github.mqmqgo.aicybridge/releases) 发布。后续覆盖更新必须沿用官方版的发布签名，并增加版本号。原包名 `io.github.aicybridge` 及独立预览包留作历史版本，不再发布更新。

旧包无法覆盖安装新版，旧配置和日志不会随安装转移。切换时请在新版重新填写渠道，并在 LSPosed 中只启用新版。

## 官方收录流程

规则来源：[组织说明](https://github.com/Xposed-Modules-Repo/.github/blob/main/profile/README.md)、[提交说明](https://github.com/Xposed-Modules-Repo/submission/blob/master/README.md)。

1. 在 `Xposed-Modules-Repo/submission` 提交标题为 `[submission] io.github.mqmqgo.aicybridge` 的 Issue，由机器人建立专用分发仓库并邀请维护者。
2. 接受邀请，为分发仓库填写非空 Description（模块名称），设置支持链接，上传 README 和 SUMMARY。官方仓库只放分发说明与安装包，不上传源码。
3. 创建 Release，上传签名 APK 附件，使用 `versionCode-versionName` 格式（例如 `14-0.5.4`）；候选版标记为 prerelease。仅将 APK 放在源码仓库的 `dist/` 不满足官方收录要求。
4. 完成条件后等待官方索引更新；官方说明通常需要最多三个工作日。建立申请、获得分发仓库、Release 上传与网站可见是不同阶段，不以已提交代替已上架。

## 构建

```sh
./gradlew :app:assembleRelease
```

构建默认使用 `io.github.mqmqgo.aicybridge`；发布前使用官方版的既有发布密钥签名。源码 namespace 保持 `io.github.aicybridge`。请勿用调试签名制作更新包。

旧版本见[下载页归档](../dist/README.md#历史版本)。
