# Web Novel Narrative Tag Pattern Analyzer

## About
This project explores how story tags of Chinese web novels correlate and cluster together.
Instead of judging whether a story is "good" or "bad", it focuses on extracting visible narrative formulas hidden behind massive online works.

We collect public metadata from web novel platforms, clean tag data, build tag co-occurrence networks, and use clustering algorithms to find common story archetypes.
The final deliverables include an open dataset, reproducible analysis scripts, interactive visual graphs, and a lightweight browser-side pattern detector.

### Research Questions
1. Which tags frequently appear together in popular web fictions?
2. What are the main clusters / story archetypes formed by these tags?
3. Is there a measurable difference of tag combinations between high-heat works and low-traffic works?

### What this repo contains
- Raw & cleaned tag dataset (anonymized, only public metadata)
- Python scripts for data crawling, cleaning and network analysis
- Visualization code for tag co-occurrence graph
- Front-end pattern detector (static HTML, open in browser directly)
- Project report & summary

### Ethics Note
Only publicly visible metadata (tags, book labels, public heat data) is collected.
No private user information, full text of novels or copyrighted content will be stored or distributed.

---

# 中文介绍
## 项目简介
本项目研究中文网络小说叙事标签之间的关联与聚类规律。
项目不评判作品优劣，目标是从海量公开网文作品里，挖掘出藏在标签背后、可被观测的叙事套路结构。

我们采集网文平台公开元数据，清洗标签文本，构建标签共现网络，通过聚类识别主流故事原型。
产出包含开放数据集、可复现分析代码、交互式可视化图表，以及一个纯前端轻量套路探测器。

### 研究问题
1. 热门网文里哪些叙事标签会高频搭配出现？
2. 这些标签会聚集形成哪些稳定的故事原型集群？
3. 高热度作品和低热度作品，标签组合模式是否存在可量化差异？

### 仓库内容
- 原始&清洗后的标签数据集（脱敏，仅公开元数据）
- 数据采集、清洗、网络分析 Python 脚本
- 标签共现网络图可视化代码
- 套路探测器前端页面（静态HTML，浏览器直接打开）
- 项目研究报告与总结文档

### 伦理声明
仅采集平台对外公开的元数据（标签、作品分类标签、公开热度信息）。
不会采集、存储、分发用户隐私、小说全文以及受版权保护的正文内容。

## License
MIT License
