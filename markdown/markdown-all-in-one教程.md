VS Code Markdown All in One 完整使用教程
项目地址：https://github.com/yzhang-gh/vscode-markdown
该插件是 VS Code 生态中功能最全的 Markdown 增强插件，集成快捷键、目录生成、表格格式化、任务列表、数学公式、HTML 导出、自动补全等全套能力，兼容 GitHub Flavored Markdown（GFM）、CommonMark 标准，本文基于插件源码文档整理全流程安装、配置、功能、快捷键、排错教程。
一、插件安装与基础环境
1. 在线安装（推荐）
打开 VS Code，点击左侧扩展图标（或快捷键 Ctrl+Shift+X）；
搜索 Markdown All in One（作者：Yu Zhang）；
点击安装，安装完成后重启 VS Code 即可生效。
2. 离线 VSIX 安装（内网 / 特殊环境）
前往项目 GitHub 仓库，下载编译包 markdown-all-in-one-*.vsix；
打开 VS Code，按下 Ctrl+Shift+P 调出命令面板；
输入并执行 Extensions: Install from VSIX...；
选择下载好的 .vsix 文件，等待安装完成并重启编辑器。
3. 前置说明
VS Code 自带基础 Markdown 预览能力，本插件是增强扩展，不会冲突，可直接叠加使用。
二、核心功能总览
插件覆盖 8 大核心场景：快捷键格式化、自动目录 (TOC)、列表编辑、表格格式化、GFM 语法、数学公式、HTML 批量导出、代码 / 文件自动补全，下文分模块详解。
三、基础快捷键（全平台通用）
分为 Windows/Linux、Mac 双平台，是日常编辑最高频操作，整理如下表：

| 功能 | Windows/Linux 快捷键 | Mac 快捷键 | 补充说明 |
| --- | --- | --- | --- |
| 加粗文本 | Ctrl+B | Cmd+B | 选中文本后一键加粗 |
| 斜体文本 | Ctrl+I | Cmd+I | 选中文本一键设为斜体 |
| 删除线 | Alt+S | Option+S | 光标在行内时，整行添加删除线 |
| 标题升级（级别变大） | Ctrl+Shift+] | Cmd+Shift+] | 例：## → # |
| 标题降级（级别变小） | Ctrl+Shift+[ | Cmd+Shift+[ | 例：# → ## |
| 切换数学公式环境 | Ctrl+M | Cmd+M | 快速插入 / 关闭 $$ 公式块 |
| 勾选 / 取消任务列表 | Alt+C | Option+C | 切换 [ ] / [x] 状态 |
| 切换预览窗口 | Ctrl+Shift+V | Cmd+Shift+V | 打开 / 关闭右侧预览 |
| 侧边固定预览 | Ctrl+K V | Cmd+K V | 固定预览面板，不随文件切换关闭 |

补充：Linux 下表格格式化专属快捷键：Ctrl+Shift+I。
四、目录（TOC）功能（最常用功能）
插件支持一键生成目录、自动更新、选择性隐藏标题、编号标题，适配 GitHub/GitLab 等平台。
1. 快速生成 / 更新目录
打开 Markdown 文件，按下 Ctrl+Shift+P 打开命令面板；
执行命令：
Markdown All in One: Create Table of Contents：新建目录；
Markdown All in One: Update Table of Contents：手动更新已有目录。
2. 自动更新目录（默认开启）
默认配置：文件保存时自动刷新目录，无需手动执行命令。
关闭自动更新：打开 VS Code 设置（Ctrl+,），搜索 markdown.extension.toc.updateOnSave，取消勾选即可。
3. 控制目录展示范围
方式 1：单行注释隐藏单个标题
在标题末尾添加注释，该标题不会出现在目录中：
```markdown
# 主标题 <!-- omit from toc -->
## 二级标题 <!-- omit in toc -->
```
也可将注释写在标题上方，效果一致。
方式 2：全局配置批量隐藏标题
修改 VS Code settings.json（Ctrl+Shift+P → 输入 Preferences: Open Settings (JSON)），按文件路径屏蔽指定标题：
```json
"markdown.extension.toc.omittedFromToc": {
  // 相对路径（当前工作区文件）
  "README.md": [
    "# 前言",
    "## 临时章节"
  ],
  // 绝对路径（本地独立文件）
  "/home/xxx/笔记.md": [
    "## 废弃内容"
  ]
}
```
方式 3：限制目录标题层级
设置目录只展示指定级别标题（默认 1~6 级全部展示）：
```json
// 仅展示 1~3 级标题
"markdown.extension.toc.levels": "1..3"
```
4. 目录格式自定义
有序 / 无序列表切换
```json
// true = 目录使用数字有序列表；false = 默认短横线无序列表
"markdown.extension.toc.orderedList": false
```
目录链接适配平台
不同平台标题锚点规则不同，按需切换：
```json
// 可选值：vscode / github / gitlab / gitea
"markdown.extension.toc.slugifyMode": "github"
```
目录列表符号修改
修改无序列目录的前缀符号（-/*/+）：
```json
"markdown.extension.toc.unorderedList.marker": "-"
```
5. 标题自动编号
命令面板执行：Markdown All in One: Add/Update section numbers → 为所有标题添加序号；
执行 Markdown All in One: Remove section numbers → 移除标题序号。
6. 屏蔽目录识别
在列表上方添加 <!-- no toc -->，插件会忽略该列表，不识别为目录。
五、列表编辑功能
支持无序列表、有序列表、任务列表智能格式化、自动续行、符号切换。
1. 任务列表（GFM 标准）
语法 + 操作：
```markdown
<!-- 未完成任务 -->
- [ ] 待办事项1
<!-- 已完成任务（Alt+C 一键切换状态） -->
- [x] 已完成事项2
```
快捷键 Alt+C：光标定位到任务行，一键勾选 / 取消勾选。
2. 列表符号自动切换
命令：Markdown All in One: Toggle list，循环切换列表标记，默认顺序：- → * → + → 1. → 1)。
自定义切换标记（settings.json）：
```json
"markdown.extension.list.toggle.candidate-markers": ["*", "-", "1."]
```
3. 有序列表自动重编号（默认开启）
删除 / 插入列表项后，插件自动修正后续数字编号。
关闭功能：
```json
"markdown.extension.orderedList.autoRenumber": false
```
4. 列表缩进规则
默认 adaptive（自适应 CommonMark 缩进），可固定缩进大小：
```json
"markdown.extension.list.indentationSize": "adaptive"
```
六、表格格式化（GFM 表格）
插件内置智能表格对齐、一键格式化，是写作表格的核心工具。
1. 基础表格语法
支持左对齐、居中、右对齐：
```markdown
左对齐 | 居中对齐 | 右对齐
:--- | :---: | ---:
内容1 | 内容2 | 内容3
```
2. 一键格式化表格
Linux：快捷键 Ctrl+Shift+I；
全平台通用：命令面板执行格式化命令；
格式化后自动统一列宽、对齐符号，排版整齐。
3. 开关表格格式化功能
```json
// true=启用（默认），false=关闭表格格式化
"markdown.extension.tableFormatter.enabled": true
```
4. 表情兼容
插件已支持表格内 Emoji 表情渲染与格式化，无需额外配置。
七、数学公式（KaTeX）
插件内置 KaTeX 支持行内公式、块级公式，不建议复杂公式依赖本插件，复杂场景推荐专用 Markdown+Math 插件。
1. 基础语法
块级公式（独立行，快捷键 Ctrl+M 快速插入包裹符）
```markdown
$$
f(x)=\int_{-\infty}^{\infty} \hat{f}(\xi) e^{2 \pi i \xi x} d \xi
$$
```
行内公式（文本内嵌入）
```markdown
函数 $\alpha(x)$ 是常用数学符号
```
2. 进阶配置（KaTeX 宏定义）
自定义数学公式简写宏：
```json
"markdown.extension.katex.macros": {
  "\\R": "\\mathbb{R}",
  "\\Z": "\\mathbb{Z}"
}
```
3. 关闭本插件数学功能（搭配专用插件）
若使用 Markdown+Math，建议关闭本插件公式能力，避免冲突：
```json
"markdown.extension.math.enabled": false
```
八、Markdown 转 HTML（导出 / 批量导出）
支持单文件、多文件批量导出 HTML，可自定义标题、图片格式、样式、主题。
1. 导出命令
打开命令面板（Ctrl+Shift+P），执行对应命令：
Markdown: Print current document to HTML：导出当前单个文件；
Markdown: Print documents to HTML：批量导出选中文件。
2. 自定义导出配置（settings.json）

| 配置项 | 作用 | 默认值 |
| --- | --- | --- |
| markdown.extension.print.absoluteImgPath | 图片转为绝对路径 | true |
| markdown.extension.print.imgToBase64 | 图片转 Base64（嵌入 HTML，无外部图片依赖） | false |
| markdown.extension.print.includeVscodeStylesheets | 继承 VS Code 预览样式 | true |
| markdown.extension.print.theme | 导出 HTML 主题（light/dark） | light |
| markdown.extension.print.onFileSave | 保存文件时自动导出 HTML | false |

3. 自定义 HTML 页面标题
在 Markdown 第一行添加注释，指定导出后 HTML 的网页标题：
```markdown
<!-- title: 我的文档标题 -->
# 正文标题
```
4. 链接自动转换
文件内 .md 相对链接，导出 HTML 后会自动转为 .html 链接，保证跳转正常。
5. 二次推荐
导出 HTML 后，可使用浏览器（Chrome/Edge）将 HTML 另存为 PDF，实现 Markdown 转 PDF。
九、自动补全功能
插件支持图片路径、文件链接、数学函数、引用链接自动补全，遵循 VS Code 全局 search.exclude 过滤规则。
1. 图片 / 文件路径补全
输入 ![ 或 [ 会自动扫描项目内图片、MD 文件，弹出路径候选；
忽略项目排除文件：默认开启，如需关闭：
```json
"markdown.extension.completion.respectVscodeSearchExclude": true
```
自定义路径根目录（以 / 开头的路径生效）：
```json
"markdown.extension.completion.root": "./assets"
```
2. 引用链接补全
支持 Markdown 标准引用式链接自动补全：
```markdown
<!-- 输入 [ 自动补全已定义的 link-id -->
这是[示例链接][link-id]
[link-id]: https://example.com
```
3. 数学函数补全
输入 \ 会弹出 KaTeX 内置函数（\alpha、\beta、\int 等），提升公式编写效率。
十、文本样式符号自定义
自定义加粗、斜体的包裹符
