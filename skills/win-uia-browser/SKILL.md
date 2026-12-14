---
name: win-uia-browser
description: 用 windows-mcp 桌面自动化（截图+坐标点击+键盘）驱动 Windows 上已登录的浏览器，完成长流程网页表单与多步向导（Play Console 等）。触发词——computer use 操作浏览器、windows-mcp 网页自动化、无 CDP 浏览器驱动、桌面点击填表。
---

# win-uia-browser

不用 CDP、不用 agent-browser，仅用 windows-mcp 的桌面自动化能力驱动
**用户当前已登录的浏览器窗口**，跑完多步骤网页表单/向导。2026-12-14
在 GoldenPen 上架流程中实测跑通：Play Console 的 Data safety 五步问卷、
商店列表编辑、Publishing overview 送审，全程零 CDP。

## 何时用这个 skill

- 用户明确说"用 computer use / windows-mcp，不要用 CDP"。
- CDP 不可用：浏览器没开 `--remote-debugging-port`、agent-browser 没装、
  或要操作的登录态就在用户日常浏览器里（不想为新 profile 重新登录）。
- 目标站对自动化协议有检测，真实输入事件更稳。

**不适用**：需要读 DOM 精确断言、批量填几百个字段、或headless 跑 CI
——这些还是 CDP/Playwright 的活儿。

## 工具映射（windows-mcp）

| 动作 | 工具 |
|---|---|
| 看屏幕 | `Screenshot`（快，纯图）/ `Snapshot`（带 UI 树，大，少用） |
| 点击/双击/右键/悬停 | `Click`（loc=[x,y]，clicks=0 是悬停） |
| 输入 | `Type`（loc 定位，clear=True 清空再输，press_enter 提交） |
| 键盘 | `Shortcut`（ctrl+l / enter / escape / f5 / tab） |
| 滚动 | `Scroll`（loc 悬停处，direction，wheel_times） |
| 等待 | `Wait`（页面加载 3-5s） |
| 窗口管理 | `App`（switch/resize/launch_executable） |

## 坐标与截图：省 token 的核心手法

- **每次只截相关矩形**：`Screenshot(region=[left,top,right,bottom])`。
  侧栏导航截侧栏、填表截表单区、看对话框截对话框。全屏截图+全量 UI
  树（Snapshot）一次几百个元素，Token 黑洞，只在迷路时用一次。
- **坐标换算**：`region=[L,T,R,B]` 截回来的图，图内坐标 (px,py) 对应
  屏幕坐标 (L+px, T+py)。多显示器时用 `display=[0]` 锁定主屏，坐标系
  就是主屏原生像素。
- 截屏有缩放时工具会说明 scale，按说明换算。

## 操作节奏

1. **一个动作 → Wait → 截图核验 → 下一个动作**。不连打三个以上动作
   不看屏，错了会连环错。
2. SPA 页面导航（侧栏切换、向导翻页）后等 2-4 秒再截。
3. **位置参照每次以最新截图为准**——页面滚动/折叠展开后，旧坐标全部
   作废，重截再点（对应 CDP 派"ref 过期"问题的桌面版）。

## 表单填写要点

- **checkbox / radio**：按坐标直接点，稳定生效（真实输入事件，不像
  CDP aria-ref 点击会静默失败）。点完截图核验勾选态再继续。
- **手风琴分类**（如 Data types）：一次只展开一个——展开→截图确认
  展开态→操作→截图确认结果→换下一个。
- **模态框按钮偶发坐标点击无响应**（实测 "Go to overview" 连点两次
  不动）：不要死磕，按 `Escape` 关弹窗，改用其他路径手动导航到目标
  （如直接点侧栏目标项）。
- **原生文件选择对话框**（上传文件）：弹出 Windows 文件框后，用
  `Type` 在文件名框输完整路径（`E:\...\icon_512.png`）+ Enter。
- **地址栏直跳 URL 可能被 SPA 重定向到首页**：优先走 UI 导航；直跳
  失败就老老实实点侧栏。

## 长表单/向导的持久化纪律

- 有 "Save draft" 的分段表单：**每完成一段就存一次**，刷新会静默丢
  未保存的输入，无任何警告。
- **完成判据不是页面提示**：填完后强制刷新（F5）→ 重新走回关键步骤
  → 逐项核验真实状态（勾选、计数、列表行）。不信 "Change saved"
  toast 和摘要文案。
- 注意"草稿层"和"提交层"是两层状态（Play Console：编辑器 Save as
  draft ≠ Publishing overview 待送审 ≠ Submit for review 已送审），
  宣布完成前确认到了哪一层。

## Play Console 速查（2025 后新版 UI 导航地图）

- Data safety：Monitor and improve → Policy and programs →
  App content → Actioned 标签 → Data safety 行 Manage
- 商店列表：Grow users → Store presence → Store listings →
  Edit default listing（Assets→Review 两步，Review 页有 AI asset
  declaration 要选）
- 送审：侧栏 Publishing overview → Submit N changes for review
- 详细坑见姊妹 skill：`datapub`（Data safety）、`assetpub`（商店
  图形资源）、`playpub`（建应用/发版/封闭测试）、`signinpub`（登录声明）

## 失败排查顺序

1. 点了没反应 → 先截图，确认当前页面是不是你以为的那个（弹窗遮挡？
   页面已跳转？窗口失焦？）。
2. 坐标对了但元素不在 → 窗口被移动/缩放/最小化过，重截全屏重新定位。
3. 连续两次同一动作无效 → 换路径（键盘快捷键、Escape、手动导航），
   不原样重试第三次。
