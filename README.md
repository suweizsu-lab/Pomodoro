# 起来 · 离座验证番茄钟

一款面向 Windows 的桌面番茄时钟。专注结束后会锁定全部显示器，只有摄像头连续确认座位无人 10 秒，才开始累计有效休息时间；提前返座会暂停计时。

界面支持简体中文、繁體中文、English、日本語和한국어。首次运行跟随 Windows 语言（其他系统语言默认使用 English），也可在授权页、主界面或锁屏上即时切换；选择会保存在本机。

卡密版启动软件需要先通过卡密验证。首次验证成功后，卡密使用 Windows 安全存储加密保存；以后每次启动仍会联网重新验证，不会将卡密写入程序源码。普通版不包含授权拦截。

## 核心行为

- 专注时间可设为 5–120 分钟，默认 30 分钟。
- 休息时间可设为 1–30 分钟，默认 5 分钟。
- 修改时长只影响下一次对应阶段，不改变正在进行的倒计时。
- 摄像头只在强制休息时工作；人脸与姿态模型均在本机运行，不录像、不上传。
- 摄像头异常、断流或被占用时，休息计时保持停止。
- 紧急退出需要长按 5 秒并记录原因。
- 登录 Windows 后静默驻留系统托盘，第一轮仍需手动开始。
- 验证接口包含三条自动切换线路；未通过授权时不会启动计时运行时。

## 开发

需要 Node.js 24 或兼容版本。

```powershell
npm install
npm run dev
```

常用命令：

```powershell
npm test          # 状态机单元测试
npm run typecheck # TypeScript 检查
npm run build     # 生产构建
npm run test:smoke # 启动 Electron 做界面冒烟测试
npm run pack      # 生成未安装的 Windows 应用目录
npm run dist      # 生成 NSIS 安装程序
npm run portable  # 生成单文件绿色版
npm run dist:licensed      # 在独立目录生成卡密安装版
npm run portable:licensed  # 在独立目录生成卡密绿色版
```

四种构建分别输出到 `release-multilingual-standard`、`release-multilingual-portable`、`release-multilingual-licensed` 和 `release-multilingual-portable-licensed`。本地状态保存在 Electron 的 `userData/state.json` 中。

## 绿色版

绿色版是单个可执行文件，不需要安装。直接运行后，会在程序所在目录创建 `起来数据` 文件夹，用来保存设置和每日统计；它不会注册开机启动，也不会读取或覆盖安装版的数据。

请把绿色版放在有写入权限的普通文件夹中使用，不要放到 `C:\Program Files` 等受保护目录。移动程序时，将旁边的 `起来数据` 文件夹一起移动即可保留记录。

## 隐私与限制

应用只保留“有人、无人或检测异常”的结果，不保存摄像头帧。普通 Windows 应用无法阻止任务管理器强制结束、关机、注销或 Windows 安全界面；应用内的正常关闭和退出流程会受到保护。

当前卡密服务提供的三条 WebAPI 线路只支持 HTTP，不支持 HTTPS，因此卡密在网络传输层无法获得 TLS 保护。客户端已使用 POST、线路白名单和 Windows DPAPI 本地加密，但这些措施不能替代服务端 HTTPS。
