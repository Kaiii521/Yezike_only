# 仓库目录设计

以“知识来源”和“可展示作品”两条入口组织，同一源码只保留一份。根目录保持轻量，让访客先看学习主线，再进入可复现证据。

```text
Yezike_only/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── courses/
│   ├── README.md
│   ├── cs61a/README.md
│   ├── cs61c/README.md
│   ├── data-structures/README.md
│   ├── databases/README.md
│   └── algorithms/README.md
├── projects/
│   ├── README.md
│   ├── programming/README.md
│   ├── systems/README.md
│   ├── data-structures/README.md
│   ├── databases/README.md
│   └── algorithms/README.md
├── algorithms/README.md
├── docs/
│   ├── structure.md
│   ├── first-batch.md
│   ├── roadmap.md
│   └── publication.md
└── templates/
    ├── project-readme.md
    ├── course-retrospective.md
    └── algorithm-note.md
```

上述文件均随本次搭建提供。课程目录目前是整理说明，不代表已有笔记或源码。项目目录只先提供分类入口，首批具体项目待找到原始代码或开始独立实现后再创建，避免空壳工程。

## 为什么这样分

| 位置 | 回答的问题 | 放置示例 |
| --- | --- | --- |
| courses | 从课程里学到了什么？ | 对递归抽象的原创复盘 |
| projects/programming | 能否把抽象变成可用程序？ | 独立表达式求值器 |
| projects/systems | 能否解释底层行为与测量？ | 独立局部性实验 |
| projects/data-structures | 能否设计和验证数据结构？ | 堆、哈希表与图实现集 |
| projects/databases | 能否建模并保证数据一致性？ | 学习记录数据库 |
| projects/algorithms | 能否把算法用于完整问题？ | 路径规划案例 |
| algorithms | 能否归纳算法思路与边界？ | 按主题精选题解 |

后续真正启动 ML 或 Agent 项目时，再新增 `projects/machine-learning/` 或 `projects/agents/`。不要先创建“研究成果”栏目；有实际实验或研究产出后再按证据命名。
