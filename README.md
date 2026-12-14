# win-uia-browser

Agent skill：不用 CDP / agent-browser，仅用 windows-mcp 桌面自动化
（截图 + 坐标点击 + 键盘）驱动 Windows 上**已登录**的浏览器，完成长流程
网页表单与多步向导（Play Console 等）。

2026-12-14 在 GoldenPen 上架流程中实测跑通：Play Console Data safety
五步问卷、商店列表编辑、Publishing overview 送审，全程零 CDP。

## 何时用

- 用户指定"用 computer use / windows-mcp，不要用 CDP"。
- CDP 不可用：浏览器没开调试端口、agent-browser 没装、或登录态就在
  用户日常浏览器里（不想为新 profile 重新登录）。
- 目标站对自动化协议有检测，真实输入事件更稳。

不适用：需要 DOM 精确断言、批量填几百个字段、headless 跑 CI——
那些还是 CDP/Playwright 的活儿。

## 内容

- windows-mcp 工具映射（Screenshot/Click/Type/Shortcut/Scroll/Wait/App）
- 区域截图省 token 与坐标换算（region 偏移、多显示器 display=[0]）
- 操作节奏：动作→等待→截图核验，不连打
- 表单要点：checkbox/radio 坐标点稳定生效、手风琴一次一个、模态框
  失灵按 Escape 改手动导航、原生文件对话框直接输路径
- 长表单持久化纪律：分段 Save draft、完成判据=强制刷新后逐项核验、
  注意"草稿层≠提交层"
- Play Console 新版 UI 导航地图速查
- 失败排查顺序

## 结构

```
skills/win-uia-browser/SKILL.md   # skill 本体（含 frontmatter）
```

## 相关

- [play-console-data-safety-skill](https://github.com/mosjin/play-console-data-safety-skill)（datapub）——Data safety 问卷，含同款桌面驱动章节
- [play-console-assets-skill](https://github.com/mosjin/play-console-assets-skill)（assetpub）——商店图形资源，陷阱7 草稿层语义
- [play-console-app-publish-skill](https://github.com/mosjin/play-console-app-publish-skill)（playpub）——建应用/发版/封闭测试
