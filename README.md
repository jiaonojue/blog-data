# 回声记录 · 数据仓库

主站 [jiaonojue/blog](https://github.com/jiaonojue/blog)（GitHub Pages）从这里远程加载大文件，主仓库只放网页本身。

## 目录

| 目录 | 内容 | 说明 |
| --- | --- | --- |
| `data/anime/` | 番剧数据 JSON（9000+ 条详情、列表、索引） | 年表、评分表、详情页共用 |
| `images/anime/` | 番剧封面（WebP，约 273MB） | 全站封面图 |
| `novels/` | 小说（读本页签） | 每本书一个目录，`index.json` + 分节 |

## 约定

- **今后新增图片、小说、漫画一律先进这里**，不进主仓库（站主 2026-12-04 定的规矩）。
- 主站通过 GitHub Pages 地址 `https://jiaonojue.github.io/blog-data/` 读取本仓库文件。
- 一个仓库装不下时按类别拆新仓库（如 `blog-manga`），主站配置里加对应地址即可。
