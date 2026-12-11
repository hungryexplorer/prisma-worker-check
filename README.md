# Prisma Worker Check
[MIT 许可证](LICENSE)

**v0.1 实验版 · Codex Agent Skill**

当 PostgreSQL 16 已经删除一列、使用 Prisma 7 的旧后台任务（worker）仍在运行时，这个 Skill 帮你回答一个具体问题：给旧 worker 同一条任务，它还能完成指定的业务读写吗？

Codex 按 [Skill 工作流](skills/prisma-worker-check/SKILL.md) 把同一个旧 worker 和它原先生成的 Prisma Client 分别连到迁移前后的隔离测试库，从真实任务入口投递合成输入，并独立查库。每条预先写好的业务断言都有一个结论：**通过**、**失败**或**未验证**。具备执行条件时，交付物包括项目原生的回归测试、复跑命令和逐次观察结果。

## 安装到 Codex

仓库中的 `skills/prisma-worker-check/` 就是完整的 Skill 目录。安装只需其中的 `SKILL.md`。按项目手动复制和通过 Codex 安装器安装，任选一种即可。

**项目内安装。** 在 GitHub 打开本仓库想使用的提交，下载并解压该版本的源码。把其中的 `skills/prisma-worker-check/` 整个复制到目标项目根目录的 `.agents/skills/` 下，必要时创建父目录。完成后的文件位置应为 `.agents/skills/prisma-worker-check/SKILL.md`。若项目已有同名目录，先核对版本。

**从 GitHub 安装。** 在 Codex 中发送下面的请求，把 `<完整提交 SHA>` 换为本仓库中已审阅的 40 位提交 SHA。

```text
$skill-installer 请从 GitHub 仓库 hungryexplorer/prisma-worker-check 安装 skills/prisma-worker-check 目录，使用提交 <完整提交 SHA>。
```

打开要检查的项目，在 Codex 中输入 `$` 并选择 `prisma-worker-check`。若没有出现，重启 Codex 后再查。安装 Skill 本身无需 Node.js、Prisma 或数据库；执行业务测试时需要待测项目的锁定依赖、隔离数据库及任务所需的服务。[Codex 官方 Skill 文档](https://developers.openai.com/codex/skills/)

## 调用示例

下面是一个虚构的库存任务。将版本、路径和部署证据换成待测项目的实际值，再写入该任务应满足的业务断言。

```text
$prisma-worker-check
实际部署的旧 worker SHA：<完整提交 SHA>。部署证据：<把镜像摘要、在线实例与迁移时间关联起来的发布记录>。
候选迁移 SHA：<完整提交 SHA>。迁移文件：<仓库内 SQL 路径>。迁移前结构：<迁移集版本>。
入口：库存 worker 的 reserve-stock 任务。候选迁移删除 Stock.legacyLabel。
种子与输入：SKU demo-17 可用 5、已预留 0；用业务号 reserve-01 请求预留 2。
业务断言：任务结束后，独立连接读到 demo-17 可用 3、已预留 2。
在隔离的 PostgreSQL 16 上比较迁移前后的结果，每侧从干净状态至少跑两次。给出原生测试、复跑命令和每轮查库结果。
```

如只想判断证据是否齐全，可在 Codex 中发送：

```text
$prisma-worker-check 我只有 PR base，没有旧 worker 的部署记录。请指出缺少哪些证据，不执行测试。
```

## 验证记录与限制

- **已验证的行为。** 在一次隔离项目检查中，Codex CLI `0.173.0-alpha.4.1` 从该项目的 `.agents/skills/` 发现并启用了这个 Skill。显式调用完成后，它针对缺少旧部署记录和可执行输入的情况返回了「未验证」。本版 `SKILL.md` 与当时调用的文件字节一致。
- **安装与业务实测。** 本版发布前只做了静态核对。上述历史调用没有运行业务数据库测试，从 GitHub 安装本版的流程也尚未实测。
- **适用范围。** v0.1 聚焦 Prisma 7、PostgreSQL 16 和删列迁移。一次「通过」只覆盖给定旧版本、任务入口、输入与断言。缺少部署证据、基线失败或没有命中目标读写时，应记为「未验证」。
- **与普通 Codex 的比较。** 现有验证尚未证明这个 Skill 比普通 Codex 更能发现回归。
