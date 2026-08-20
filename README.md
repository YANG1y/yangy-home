# Personal Launchpad

## 配置

页面内容统一在 `src/config/site.json` 中配置，保存后 Vite 会自动更新页面。

- `pageTitle`：浏览器标题。
- `favicon`：浏览器标签页图标地址。
- `profile.name`：中文名称。
- `profile.alias`：黄色标记名称。
- `profile.intro`：个人介绍，留空时不显示。
- `profile.avatar`：头像地址，可使用 `/avatar.svg` 或完整图片 URL。
- `typewriterTexts`：打字机循环文案数组。
- `socialLinks`：四个社交入口数组。
- `destinations`：六个站点入口数组。
- `footerText`：底部版权文字。
- `filingText`：底部备案号，留空时不显示。
- `filingHref`：备案号点击后的跳转地址。

每个按钮可配置 `label`、`icon`、`href`，社交入口还支持 `external`。QQ 按钮使用 `"icon": "QQ"`。

可用图标名称：`Mail`、`Braces`、`Boxes`、`Send`、`QQ`、`Community`、`社区`、`Shop`、`店铺`、`HardDrive`、`BookOpenText`、`Image`、`Calculator`、`BarChart3`、`MessageCircle`、`Code2`。
