# SkillProjects

一组面向工程实践的 Skill，覆盖 Java 项目搭建、Agent 回归测评和中文技术写作。每个 Skill 都有独立仓库和 Codex 市场，可以按需要安装。

## Skill 索引

| Skill | 适合什么时候用 | 可以得到什么 | 项目文档 |
| --- | --- | --- | --- |
| **DDD Skills** | 新建 Java 服务，或讨论订单、审批等业务代码应该放在哪一层 | Java 17、Spring Boot 的七模块 Maven 骨架，以及领域建模、模块依赖和 Docker 部署参考 | [ddd-skills](https://github.com/QuinlanXie/ddd-skills) |
| **Agent Review** | 更换 Agent 模型、工具或运行配置后，复跑同一组任务 | 基于任务产物与校验条件的结果明细，以及 JSON、Markdown 和 HTML 报告 | [agent-review-skills](https://github.com/QuinlanXie/agent-review-skills) |
| **Quinlan Blog** | 把源码、排查记录或工具实践整理成中文技术笔记，或审查已有草稿 | 带场景、机制和验证步骤的 Markdown 博文，以及贴近个人写作风格的改写建议 | [quinlan-blog](https://github.com/QuinlanXie/quinlan-blog) |

## 在 Codex 中安装

选择需要的 Skill，将其 GitHub 仓库地址添加为市场，再安装对应的插件。下面每组命令可独立执行。

### DDD Skills

```bash
codex plugin marketplace add https://github.com/QuinlanXie/ddd-skills.git --ref master
codex plugin add ddd-skills@ddd-skills
```

### Agent Review

```bash
codex plugin marketplace add https://github.com/QuinlanXie/agent-review-skills.git --ref master
codex plugin add agent-review-skills@agent-review
```

### Quinlan Blog

```bash
codex plugin marketplace add https://github.com/QuinlanXie/quinlan-blog.git --ref master
codex plugin add quinlan-blog@quinlan-blog
```

## 本地获取源码

主仓库通过 Git 子模块记录各 Skill 的版本。首次克隆时可以一并获取三个子项目：

```bash
git clone --recurse-submodules https://github.com/QuinlanXie/skill-projects.git
```

如果已经克隆主仓库，在仓库根目录运行：

```bash
git submodule update --init --recursive
```

从本地安装时，在 Codex 插件界面选择对应子项目的根目录，例如 `skill-projects/ddd-skills`。每个子项目的 README 都有本地安装命令和调用示例。
