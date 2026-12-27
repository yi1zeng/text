# TEXTUS · 文本织机

> **A Corpus-Assisted Close Reading Workbench**
> 面向英语文学与语言学研究生的语料辅助细读工作台

*TEXTUS* 源自拉丁语，意为「编织、文本」。本项目将传统的文学细读（Close Reading）与语料库语言学方法（Corpus Linguistics）结合，把印象式的文学判断转化为**可量化、可复核、可导出**的数字人文研究流程，同时提供学术写作辅助，贯通「读 — 析 — 写」三段式研究生学术工作链。

## 核心特性

| 模块 | 功能 | 对应的专业需求 |
| --- | --- | --- |
| 细读仪表盘 | 词频、型例比 TTR / MTTR、词汇密度、句长、Flesch 易读度、词类分布、文体计量解读 | 论文实证部分的文体描述与语域对照 |
| KWIC 语境共现 | 关键词 / 短语 / 正则检索、左右语境可调、按左右语境排序、CSV 导出 | 语料库语言学核心方法，观察搭配与语义韵 |
| 修辞线索探测 | 头韵、元韵、词汇复现、平行结构、长句、被动语态、情态、感官意象 | 为文本细读提供可核查的起点，减少人工漏检 |
| 双语术语库 | 60+ 条文学批评、文体学、叙事学、语料库、系统功能语言学中英对照术语 | 术语检索、概念辨析与论文写作 |
| 学术写作辅助 | 转述动词分类、摘要语步模板、APA / MLA / Chicago / GB-T 7714 引文生成 | 英文摘要撰写与参考文献规范 |
| 研究工作流 | 4 个示范课题 + 研究笔记 Markdown / 计量表 CSV 导出 | 将工具嵌入真实研究，生成可提交附录 |

## 设计亮点

1. **研究伦理优先**：纯浏览器本地运算，用户粘贴的未发表手稿、学位论文语料**不上传任何服务器**，无 Cookie、无追踪、无后端依赖。
2. **方法自觉**：明确标注轻量规则法的适用边界（教学与探索性分析），提示正式论文以 AntConc / spaCy 等工具复核，体现学术严谨性。
3. **模块联动**：点击高频词直接进入 KWIC 检索；选中文本即可检索语境；计量结果自动汇入研究笔记。
4. **开箱即用**：内置 8 段公版英语文学与学术语料，覆盖戏剧独白、现实主义小说、意识流、诗歌与学术摘要，支持文体横向对比。

## 技术栈

- 纯静态前端：HTML5 + CSS3 + 原生 JavaScript（ES6+），**零第三方依赖**
- 可直接部署于 GitHub Pages、Gitee Pages 或任意静态托管服务
- 分析引擎：分词与词形粗略归并、启发式词性分类、可读性公式、KWIC 索引行构建、修辞规则探测

## 本地运行

```bash
# 方式一：直接用浏览器打开
open index.html        # macOS
start index.html       # Windows

# 方式二：启动本地静态服务器（推荐）
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: TEXTUS close reading workbench"
git branch -M main
git remote add origin https://github.com/<你的用户名>/TEXTUS.git
git push -u origin main
```

随后在仓库 **Settings → Pages → Build and deployment** 中选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后即可通过 `https://<你的用户名>.github.io/TEXTUS/` 访问。

## 项目结构

```
TEXTUS/
├── index.html          # 页面结构与六大功能面板
├── styles.css          # 学术纸张风格样式（响应式）
├── app.js              # 分析引擎与交互逻辑
├── data/
│   └── corpus.js       # 内置语料、双语术语库、学术写作资源
├── README.md           # 项目说明
└── LICENSE             # MIT 开源许可
```

## 适用对象

外国语言文学、英语、翻译（MTI）、比较文学、数字人文及相关方向的研究生与高年级本科生；亦适用于文学批评、文体学、语料库语言学的课程教学与课堂演示。

## 许可

MIT License · 内置文学文本均为公版（Public Domain）作品片段，教学示例摘要为原创。
