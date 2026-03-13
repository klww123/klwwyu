# klwwyu
弄来玩的

## Codedex 报错排查（`NotFoundError: removeChild`）

如果你在 `https://www.codedex.io/python/01-setting-up` 遇到下面这种错误：

- `NotFoundError: 无法对“Node”执行“removeChild”操作：要删除的节点不是此节点的子节点。`

可以按这个顺序处理：

1. **强制刷新页面**：`Ctrl + Shift + R`（Mac: `Cmd + Shift + R`）。
2. **无痕模式打开同一课程页面**，排除浏览器扩展干扰。
3. **暂时关闭翻译插件、广告拦截、脚本增强类插件**（这类插件会改动 DOM，容易触发 `removeChild` 报错）。
4. **清理站点数据后重新登录**：
   - 打开开发者工具 `F12` → `Application` → `Storage`。
   - 清除 `codedex.io` 的 `Local Storage` / `Session Storage` / `Cookies`。
5. **换浏览器验证**（Chrome / Edge / Firefox 任意一个）。

如果还是报错，按 Codedex 页面提示把日志发给 `help@codedex.io`。

### 如何录制并导出 Console 日志

1. 打开出问题页面后按 `F12`。
2. 切换到 `Console` 面板。
3. 勾选 `Preserve log`（保留日志）。
4. 复现问题（比如点击 `Run`、切换题目、刷新后重进）。
5. 在 Console 中右键 → `Save as...` 导出日志文件（例如 `codedex-console.log`）。
6. 同时截图以下信息：
   - 当前完整 URL
   - 报错红字
   - 复现前后你点击的步骤

### 邮件模板（可直接复制）

Subject: Codedex Python page error - NotFoundError removeChild

Body:

- Account email: <你的注册邮箱>
- Course page: https://www.codedex.io/python/01-setting-up
- Time (with timezone): <例如 2026-03-13 21:10 GMT+8>
- Browser + version: <例如 Chrome 123>
- OS: <例如 Windows 11 / macOS 14>
- Repro steps:
  1) ...
  2) ...
  3) ...
- Expected result: 页面正常显示并可继续做题
- Actual result: 出现 NotFoundError removeChild，页面中断
- Attachments: console log file + screenshot

### 怎么发送（一步一步）

1. 打开你常用邮箱（QQ 邮箱 / 163 / Gmail / Outlook 都可以）。
2. 点 **写信 / Compose**。
3. 收件人（To）填：`help@codedex.io`。
4. 主题（Subject）粘贴：`Codedex Python page error - NotFoundError removeChild`。
5. 正文粘贴上面的邮件模板，并把 `...` 替换成你的真实信息。
6. 点 **添加附件**，选择：
   - 导出的 `codedex-console.log`
   - 错误截图（png/jpg）
7. 最后点 **发送**。

> 如果你不知道自己的浏览器版本：在浏览器地址栏输入 `chrome://version`（Chrome）或 `edge://settings/help`（Edge）即可查看。

> 这个报错大概率与页面渲染时 DOM 被重复/越级移除有关，通常是站点前端临时 bug 或浏览器扩展注入脚本导致。先用无痕模式和禁用扩展验证，能最快判断问题来源。
