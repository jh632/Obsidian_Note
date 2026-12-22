---
date: 2026-12-05
tags:
  - 软件工程
  - GIT
  - 团队协作
  - 代码审查
  - 版本发布
aliases:
  - 一线大厂的Git规范
---

# 一线大厂的 Git 规范

> 整理自苏三说技术于 2026-12-04 发布的图文。[小红书原帖](https://xhslink.cn/o/9oiz5WlJFyZ)

## 一次改动怎么走到发布

```mermaid
flowchart TD
    I[工单或 Issue] --> B[从约定的基线创建工作分支]
    B --> C[小批提交并运行本地检查]
    C --> P[推送分支，创建或更新 PR]
    P --> Q{CI 和代码审查都通过？}
    Q -->|需要修改| C
    Q -->|通过| M[合入目标分支]
    M -->|发版时| T[选定发布提交并打版本 Tag]
    T --> D[构建并按流水线发布]
```

- 明确分支的起点和合入目标，减少多人并行时的冲突和误合入。
- 用 PR 关联工单，用 Commit Message 记录改动原因，用 Tag 找到线上版本对应的提交。
- 流水线可以解析提交生成 Changelog，按分支识别部署环境，按发布 Tag 触发构建。

## 分支模型怎么选

<table>
  <thead>
    <tr><th>模型</th><th>日常合入和发布</th><th>适用场景</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Git Flow</strong></td>
      <td><code>main</code> 保存稳定版本，<code>develop</code> 汇总日常开发。<code>feature/*</code> 从 <code>develop</code> 拉出并合回。<code>release/*</code> 从 <code>develop</code> 拉出，发布时合入 <code>main</code>，并将发布分支上的修复同步回 <code>develop</code>。<code>hotfix/*</code> 从 <code>main</code> 拉出，修复后同步两条长期分支。</td>
      <td>按版本安排发布，或需要维护多个已发布版本。</td>
    </tr>
    <tr>
      <td><strong>GitHub Flow</strong></td>
      <td>从 <code>main</code> 拉短期分支，提交 PR，审查和检查通过后合回 <code>main</code>。合并后可按流水线部署。</td>
      <td>默认分支持续交付，希望减少长期分支。</td>
    </tr>
    <tr>
      <td><strong>Trunk-Based Development</strong></td>
      <td>把变更拆小并频繁集成到可发布的主干。工作分支尽快合回，通过功能开关控制功能何时对用户开放。</td>
      <td>集成频率高，CI 反馈和代码审查周转快。</td>
    </tr>
  </tbody>
</table>

如果团队想保留 `develop` 做集成，同时从 `main` 发版，原帖给出的简化方案是保留两条长期分支，在无需独立发布准备阶段时直接用版本 Tag 标记发布点。

## 分支与提交命名

### 分支名

基础形式是 `<类型>/<简短描述>`。接入工单系统后，可以用 `<类型>/<工单号>-<简短描述>`。描述用能辨认的短语，英文单词用连字符连接。

| 示例 | 用途 |
| --- | --- |
| `feature/SHOP-314-refund-status` | 开发退款状态功能 |
| `bugfix/SHOP-318-payment-timeout` | 修复常规缺陷 |
| `hotfix/v2.4.1-payment-timeout` | 紧急修复指定线上版本 |
| `release/v2.4.0` | 准备发布指定版本 |
| `chore/update-dependencies` | 更新依赖或工具配置 |

### Commit Message

Conventional Commits 的首行格式是 `<type>(<scope>): <description>`，其中作用范围 `scope` 可省略。`feat` 表示新功能，`fix` 表示修复，`docs`、`refactor`、`test` 等类型可由团队约定。破坏性接口变更可用类型或范围后的 `!` 标记，也可在尾注中写 `BREAKING CHANGE:`。

```text
feat(order): 在订单详情显示退款状态

客服需要在订单页确认退款进度，页面展示支付服务返回的最新状态。

Refs: SHOP-314
```

一个提交解决一个可独立说明的改动。标题写清做了什么，正文按需补充原因、影响和验证结果。团队可以通过 Commitlint 统一标题长度和允许的类型。

## PR 审查与自动检查

为 `main` 等共享分支开启**分支保护**，要求通过 PR 合入。达到配置的审批人数且通过必需的 CI 检查后才允许合并。原帖以 2 人批准、测试覆盖率 80% 为例，这些阈值由仓库按项目设置。

**PR 模板**应让审查者快速找到需求和验证证据。

```markdown
## 变更目的

## 关联工单

## 主要改动与影响范围

## 验证方式与结果

## 合并前自查

- [ ] 已补齐受影响的测试和文档
- [ ] 已核对兼容性、依赖和敏感信息
```

审查时先看业务逻辑、边界条件和性能风险，再用自查清单核对测试与说明是否齐全。

<table>
  <thead>
    <tr><th>检查位置</th><th>检查内容</th></tr>
  </thead>
  <tbody>
    <tr><td>本地 <code>pre-commit</code></td><td>格式化、Lint、类型检查等快速反馈。</td></tr>
    <tr><td>本地 <code>commit-msg</code></td><td>用 Commitlint 校验提交说明，可用 Husky 管理 Hook。</td></tr>
    <tr><td>远端 PR / CI</td><td>复核分支命名和提交规范，执行构建、自动化测试、覆盖率检查和安全扫描。分支保护负责阻止未满足条件的合并。</td></tr>
  </tbody>
</table>

## Tag 和版本号

SemVer 使用 `MAJOR.MINOR.PATCH`。公共 API 不兼容时升 `MAJOR`，向下兼容地增加功能时升 `MINOR`，向下兼容地修复问题时升 `PATCH`。Git 的发布标签可以加 `v` 前缀，例如用 `v2.4.0` 标记版本 `2.4.0`。

确认当前 `HEAD` 是通过验证的发布提交后，创建注释 Tag，再推送该标签。

```bash
git tag -a v2.4.0 -m "Release v2.4.0" HEAD
git show v2.4.0
git push origin refs/tags/v2.4.0
```

`git push origin --tags` 会批量推送本地标签，适合明确需要批量推送的场景。

## 落地顺序

原帖建议先统一并校验提交说明，再确定分支模型，最后让代码合并经过审查。团队需要维护检查规则和流水线，也要给成员留出适应新流程的时间。

## 相关笔记

- [[软件工程/GIT/分支规范命名法|分支规范命名法]]
- [[软件工程/GIT/提交规范命名法|提交规范命名法]]

## 参考资料

- [Git Flow 原文](https://nvie.com/posts/a-successful-git-branching-model/)、[GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)、[Trunk-Based Development](https://trunkbaseddevelopment.com/short-lived-feature-branches/)
- [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)、[Commitlint](https://commitlint.js.org/guides/local-setup.html)、[GitHub 分支保护](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [SemVer](https://semver.org/lang/zh-CN/)、[Pro Git 的 Tag 章节](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
