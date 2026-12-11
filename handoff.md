# 交接说明：暗金账本 Ledger

这份文件写给接手这个项目的新对话或开发者。读完就能继续开发、测试和发布。
最后更新：2026-12-11

---

## 1. 项目是什么

一个给自己用的手机记账工具，形式是 PWA（网页 App，可以添加到 iPhone 主屏幕，离线也能用）。

- **线上网址**：https://mrken1029.github.io/ledger/
- **GitHub 仓库**：https://github.com/mrken1029/ledger （公开仓库，用 GitHub Pages 发布，分支 `main`，根目录）
- **本地项目文件夹**：`~/Documents/ledger/ledger-pwa`（这是 Git 仓库）
- **当前线上版本**：缓存版本 `ledger-v6`（分类明细、24 小时编辑历史、自定义分类）。写这份说明时 v6 还没推送，线上是 v5；以 `git log` 为准。

## 2. 用户的偏好（很重要）

- 用户在**马来西亚**，货币一律用 **马币 RM（MYR）**。**不是中国人**，不要默认人民币或 ¥。
- 界面**中英双语**：设置里可选"跟随系统 / 中文 / English"。默认跟随手机语言，以 zh 开头的语言显示中文，其他显示英文。
- 视觉风格是用户选定的 **"E 暗夜香槟金"**：黑底，主色只用香槟金 `#C9A96E`，文字朴素、不花哨，金额用细字号的大数字。另有浅色版"A 纯白香槟"：纯白底，填充用的金色和深色版一样是 `#C9A96E`；金色文字用 `--gold-text`（浅色下加深为 `#A0814A`，保证看得清）。
- 主要在 **iPhone + Safari** 上使用，从主屏幕打开。
- 用户正在**学习 Git**，自己在终端里运行 `git add / commit / push`。给命令时：
  - 每条命令单独放一个代码块，方便复制
  - 占位文字（比如 `你的用户名`）要明确说明需要替换
  - 说清楚命令要在哪个文件夹里运行
- 用户用中文交流。

## 3. 文件结构

```
ledger-pwa/
├── index.html            整个 App：HTML + CSS + JS 都在这一个文件里（约 990 行）
├── sw.js                 Service Worker，负责离线缓存和自动更新
├── manifest.webmanifest  App 名称、图标、全屏模式
├── icons/                icon-192.png、icon-512.png、apple-touch-icon.png（三根金色柱子）
├── README.md             简短说明和发布更新的步骤
├── handoff.md            本文件
└── .gitignore            忽略 .DS_Store 和 .claude/
```

上一层 `~/Documents/ledger/` 里还有 `ledger.html`、`thumb.png`、`thumb.svg`，是早期 claude.ai Artifact 版本留下的文件，已经不用了，可以忽略。

## 4. 功能清单（已完成）

- **首页**：本月支出（大数字）、本月收入和结余、月预算进度条（默认 RM5,000，超支时变红）
- **近 7 天柱状图**：点任意一天，在图表上方显示那天的支出（有收入时也显示）；再点一次回到今天
- **最近 30 天流水**：按天分组。点一笔可以编辑；向左滑露出"删除"，删除后 4 秒内可以撤销
- **记账面板**：点底部金色 + 后从下方弹出
  - 选择支出或收入
  - 自定义数字键盘，带计算器：支持 `+` 和 `−`，比如 `7+7`。算式里有运算符时金色键显示 `=`，按一下算出结果，再按一下保存。结果 ≤ 0 时提示"结果要大于 0"。在备注框按回车会直接算好并保存
  - 分类：支出 8 类（餐饮、交通、购物、日用、娱乐、住房、医疗、其他），收入 4 类（工资、奖金、理财、其他）
  - 根据备注里的关键词自动选分类，已加入马来西亚常用词（nasi、mamak、Grab、TNG、Shopee、TNB 等）
  - 备注（可选）、日期（默认今天）
- **统计页**：可以切换月份；显示支出、收入、结余，以及按分类的占比条和当月流水。点一个分类进入明细页：按备注汇总花在哪里，下面是该分类当月每一笔
- **编辑历史**（设置页进入）：修改和删除保留 24 小时，显示改前 → 改后，可以还原
- **自定义分类**：设置页"管理分类"，或记账面板里的齿轮打开。可以添加、删除、恢复；"其他"固定不能删。删除不影响旧记录
- **设置页**：语言、外观（跟随系统 / 深色 / 浅色）、月预算、导出 CSV、导入 CSV（会跳过重复记录）、显示上次导出日期和记录总数
- **离线**：第一次联网打开后完全离线可用
- **自动更新**：App 切回前台时检查新版本，发现后自动刷新（如果记账面板正开着，等关闭后再刷新）

## 5. 数据和存储

- 所有记录存在手机浏览器的 `localStorage` 里，key 是 `ledger.v1`，**不会上传到任何地方**
- 存储格式：`{ entries: [...], settings: {...}, log: [...] }`
- 每笔记录：
  ```js
  { id, kind:'entry', type:'out'|'in', cents /* 整数，单位：分 */, cat, note, date:'YYYY-MM-DD', ts }
  ```
  金额以"分"为整数存储，避免浮点误差
- settings：`{ budget /* 分 */, lang:'auto'|'zh'|'en', theme:'auto'|'dark'|'light', lastExport:'YYYY-MM-DD'|null, cats:{out:[{id,name}],in:[...]} /* 自定义分类 */, hiddenCats:[分类 id] /* 已删除的分类 */ }`（旧数据没有 theme 时按 'auto' 处理）
- log（编辑历史，新的在前）：`{ at, act:'edit'|'del', before, after? }`，超过 24 小时自动清掉
- **备份**靠 CSV 导出和导入。导出的列：日期、类型、分类、金额 (RM)、备注；文件开头带 BOM，方便 Excel 正确显示中文
- 导入 CSV 时，不认识的分类名会自动建成自定义分类（v5 及以前是归到"其他"）
- **改数据格式时必须兼容旧数据**，用户手机上已经有真实记录

## 6. 代码结构（index.html 里的 `<script>`）

`<head>` 里有一段小脚本：页面显示前读取 `settings.theme`，给 `<html>` 设置 `data-theme="dark"` 或 `"light"`，同时更新 `theme-color` 和 iOS 状态栏样式。它对外提供全局函数 `applyTheme(pref)`。颜色都写成 `:root` 里的 CSS 变量，浅色版在 `:root[data-theme=light]` 里覆盖。**新加颜色时请用变量，不要写死色值。**

主 `<script>` 按顺序：
1. `I18N`（zh / en 文案）、`CATS`、`KEYWORDS`（自动分类关键词）
2. 工具函数：`dkey`、`money`、`t()`、`catName()`、`dayLabel()` 等
3. 全局状态 `S` = `{ entries, settings, view, prevView, statsMonth, barSel }`
4. 存储：`load()`、`persist()`、`putEntry()`、`removeEntry()`
5. 渲染：`renderHome()`、`renderStats()`、`renderCat()`、`renderHistory()`、`renderSettings()`，统一入口 `render()`
6. 列表交互：左滑删除用 pointer 事件实现，点击编辑
7. 记账面板：`F` 是面板状态，`F.amt` 存算式字符串；相关函数有 `evalExpr()`、`fmtExpr()`、`press()`、`submit()`
8. 分类管理面板：`M` 是面板状态，`openMgr()`、`renderMgr()`；取分类列表用 `activeCats(type)`，不要直接用 `CATS`
9. CSV 导出和导入：`buildCSV()`、`parseCSV()`、`catFromName()`
10. 启动：注册 Service Worker、自动更新逻辑、`navigator.storage.persist()`

## 7. 发布流程

每次改完代码：
1. **把 `sw.js` 里的 `VERSION` 加 1**（当前是 `ledger-v6`，下次改成 `ledger-v7`）。不改的话，手机不会更新
2. 在 `~/Documents/ledger/ledger-pwa` 文件夹里运行：
   ```bash
   git add .
   git commit -m "说明这次改了什么"
   git push
   ```
3. GitHub Pages 大约 1～2 分钟后更新。手机把 App 切到后台再切回来，就会自动刷新到新版本

Git 推送用的是 GitHub classic token（勾选了 repo 权限），已经存在 Mac 钥匙串里。如果以后推送报 403，多半是 token 过期了，重新生成一个即可。

## 8. 测试时的坑（新环境请注意）

- **Claude 的浏览器预览工具**（preview_start 加名字）会打开一个已失效的旧临时文件夹，读到的是旧文件。可行的做法是自己起一个服务器，再用 `preview_start` 传 `url` 打开：
  ```bash
  python3 -m http.server 8766 --bind 127.0.0.1 --directory ~/Documents/ledger/ledger-pwa
  ```
  然后打开 `http://localhost:8766/`。测完记得关掉这个服务器。
- 在上面这种本地预览里，**Service Worker 注册不上**（报 "unknown error when fetching the script"），这是预览环境的限制，不是代码问题。离线和更新功能要在线上网址测，那里是正常的。
- 用 `file://` 或 `data:` 方式打开时 `localStorage` 不可用，只能测显示，不能测保存。
- 没装 Node。检查 JS 语法可以用 macOS 自带的 JavaScriptCore，比如：
  ```bash
  osascript -l JavaScript -e "new Function(\$.NSString.stringWithContentsOfFileEncodingError('/path/app.js',4,null).js); 'OK'"
  ```
  先把 `<script>` 里的内容取出来存成 `app.js` 再检查。
- 用户的 Mac 上没有 `gh`（GitHub 命令行工具），GitHub 网页上的操作要让用户自己做。

## 9. 历史版本

- 最早做过一个 claude.ai Artifact 版本（https://claude.ai/artifact/Uke3X5SJ12LPjSUpfDR1Vf），数据存在 Claude 账号里。它打开慢、不能离线，已经被现在的 PWA 取代。旧数据可以从它的设置里导出 CSV，再导入新 App。

## 10. 后续可以考虑的方向（还没做）

- 调整分类顺序、给分类改名
- 多账户（现金 / TNG / 银行卡 / 信用卡）
- 周期账单（房租、订阅自动记）
- 多设备同步或云备份（现在只有手动 CSV）
- 计算器加 × 和 ÷
- 导入银行或 TNG 的账单
