# Codex Skills

个人维护的 Codex 技能集合。每个技能在仓库根目录下独占一个文件夹，可以单独安装和更新。

| 技能 | 用途 |
| --- | --- |
| [project-analysis](project-analysis/SKILL.md) | 只读分析代码仓库，给出开发方案与示例代码，用 Mermaid 解释调用流程，按实际差异整理手动 Git 提交清单。 |

## 使用

将所需的整个技能文件夹复制到个人技能目录。例如安装 `project-analysis` 后，入口路径应为 `~/.codex/skills/project-analysis/SKILL.md`。使用自定义 `CODEX_HOME` 时，个人技能目录在其 `skills/` 下。

在 Codex 中可以直接输入：

```text
$project-analysis 解释这个项目的调用流程，并附 Mermaid 图。
```

## 添加与更新

1. 添加技能时，在仓库根目录创建以技能名命名的文件夹，放入 `SKILL.md`，并在上方列表添加链接。
2. 更新已有技能时，在对应文件夹中修改。入口保存在 `SKILL.md`，详细指南可按需放入 `references/`。
3. 提交并推送到本仓库。使用本地复制安装时，把更新后的对应文件夹同步到个人技能目录。
