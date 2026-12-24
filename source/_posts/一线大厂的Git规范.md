---
title: 一线大厂的 Git 规范：分支、提交、审查与工具
Author: Mango
top_img: transparent
tags:
  - git
  - Code
  - Research
categories:
  - 梦啥说啥
abbrlink: 253d1045
date: 2026-12-23 16:14:39
cover:
---

假设线上支付接口在凌晨两点开始报错。值班同学打开仓库，想查最近谁改了支付相关的代码，`git log` 里却是这样的记录：

```text
fix
update
改了一下
fix bug
temp
```

分支列表里有 `test`、`aaa`、`feature-new2`，没人能确定哪个对应当前线上的版本。最后只能逐个打开 commit 看 diff，花了两个小时才找到出问题的改动。

人少的团队，口头沟通基本够用。项目里同时有几十上百人改代码时，没有约定就会频繁出现分支冲突、代码被覆盖、版本对不上的问题。另外，大厂的 CI/CD 流水线也依赖这些约定：根据 commit 信息生成更新日志，根据分支名部署到对应环境，根据 Tag 确定版本号。分支名和提交信息不统一，这些自动化就没法做。

大厂做 Git 规范，目的是省事。统一约定之后，同事之间看分支名和提交记录就能知道对方改了什么，出问题时能查到来源，重复的工作可以交给脚本和流水线。

一套 Git 规范通常包括四部分：**分支怎么建、提交怎么写、合并前怎么审查、用什么工具保证执行**。下面按这个顺序介绍。

---

## 一、分支模型与命名

分支模型规定了代码从开发到上线经过哪些分支。主流的有三种，主要区别在于发布频率。

**Git Flow** 由 Vincent Driessen 在 2010 年提出，是三种模型里分支最多、流程最完整的一种，很多大厂至今仍在使用。它有两条长期分支：`master`（或 `main`）只存放已发布的稳定版本，不允许直接提交；`develop` 用于汇总日常开发的代码。另外有三类临时分支：开发新功能时从 `develop` 拉出 `feature` 分支，完成后合回 `develop`；准备发版时从 `develop` 拉出 `release` 分支做测试和修复，通过后同时合入 `master` 和 `develop`；线上出现紧急问题时从 `master` 拉出 `hotfix` 分支，修复后同样合回这两条分支。它适合有固定版本计划、需要同时维护多个版本的项目。

**GitHub Flow** 是 GitHub 官方推荐的流程，只有一条长期分支 `main`。开发者从 `main` 拉出 `feature` 分支，开发完成后发起 Pull Request，审查通过后合并，合并后立即部署。它没有 `develop` 和 `release` 分支，规则少，适合持续交付、频繁上线的中小团队。

**主干开发（Trunk-Based Development）** 是 Google 采用的方式。所有人都基于主干开发，临时分支存在时间不超过一到三天，主干要保证随时可以部署。没开发完的功能用功能开关（Feature Toggle）控制：代码先合入，开关关闭，用户看不到。这种方式要求团队有完善的自动化测试和部署能力。

三种模型的对比如下：

|            | Git Flow   | GitHub Flow | 主干开发 |
| ---------- | ---------- | ----------- | -------- |
| 复杂度     | 高         | 低          | 中       |
| 适合团队   | 大团队     | 中小团队    | 任何规模 |
| 发布方式   | 按版本发布 | 持续交付    | 持续交付 |
| 多版本维护 | 支持       | 不支持      | 有限支持 |

大厂一般不会原样照搬其中一种。Google 用主干开发，阿里用的是简化后的 Git Flow，腾讯建议各团队根据自身情况定制。

五六个人的小团队如果觉得 Git Flow 分支太多、流程繁琐，可以用简化版：只保留 `master` 和 `develop` 两条长期分支，功能分支从 `develop` 拉，紧急修复从 `master` 拉，不建 `release` 分支，用 Tag 标记版本。很多中小团队用的就是这种方式。

确定模型之后，还要统一分支命名，目的是看到分支名就知道它的用途。常用格式是 `类型/描述`，例如 `feature/user-login`、`bugfix/login-timeout`、`hotfix/payment-crash`、`release/v2.1.0`。大厂一般还有两条要求：一是分支名里要带需求单或故障单编号，例如 `feature/REQ-1024-order-refund`，方便从分支直接查到对应需求；二是描述要写清楚改动内容，不允许出现 `feature/aaa`、`feature/test` 这类名字。

---

## 二、提交信息（Commit Message）

Commit Message 有三个用途：Reviewer 通过它了解每次改动的目的；工具通过解析它生成版本更新日志；排查线上问题时，`git blame` 显示的也是这条信息。如果只写一个 `fix`，这三件事都做不了。

大厂普遍采用 **Conventional Commits** 规范，格式如下：

```text
<type>(<scope>): <subject>
```

`type` 表示改动类型，常用的有：`feat`（新功能）、`fix`（修复 Bug）、`docs`（文档）、`style`（代码格式，不影响逻辑）、`refactor`（重构）、`perf`（性能优化）、`test`（测试）、`chore`（构建或工具变动）。`scope` 可选，表示改动涉及的模块。`subject` 是一句话描述。例如：

```text
feat(order): add refund api
fix(payment): fix amount precision loss on refund
refactor(order): simplify order query logic
chore: upgrade spring boot to 3.2
```

subject 的写法有几条约定：用一般现在时和祈使句（写 `add`，不写 `added` 或 `I added`），首字母小写，结尾不加句号，长度不超过 50 个字符。统一写法便于阅读，也便于工具解析。

改动较复杂时，可以在标题下空一行写正文，说明问题原因、解决方案、影响范围和测试情况：

```text
fix(order): prevent duplicate orders on double click

问题原因：提交订单接口没有幂等校验，用户快速双击会生成两笔订单。
解决方案：基于请求 token + Redis 锁实现接口幂等。
影响范围：仅涉及 /api/order/submit 接口。
测试情况：已补充单元测试和并发测试，测试环境验证通过。

Closes: BUG-2048
```

关于提交粒度，有三条原则。第一，一次提交只解决一个或一类问题，不要把修 Bug、改格式、加功能放在同一个 commit 里。第二，单次提交建议不超过 300 行，大厂一般要求一个 PR 不超过 500 到 800 行。第三，提交前要自测通过。

---

## 三、代码审查（Code Review）

分支和提交规范管的是代码怎么写、怎么组织，Code Review 管的是代码质量。

测试能验证代码是否按预期运行，但设计缺陷、性能隐患、可读性差这类问题，测试很难发现，需要人来看。Code Review 还有两个作用：新人通过看老员工的代码熟悉项目规范；多人协作时，代码风格不一致的问题也在这一步解决。

为了保证每次合并都经过审查，大厂会在代码平台上为主分支配置**分支保护规则**：禁止直接 push 到 `main` 或 `master`，所有代码必须通过 Pull Request 合入；合并前必须通过 CI 检查，并且至少有两名审批人同意，核心项目要求三人。

团队一般还会提供统一的 PR 模板，要求写明变更描述、关联的需求或 Issue、改动内容和测试情况，并附一份自查清单：代码是否符合风格指南，测试覆盖率是否达标（大厂一般要求不低于 80%），是否引入了不必要的依赖，文档是否已更新，是否影响现有功能。信息填完整了，Reviewer 就不需要再反复询问改动背景。

---

## 四、用工具保证执行

规范写好之后，还需要工具来检查，否则很难保证每个人都遵守。大厂的做法是在本地提交和服务端合并两个环节都加检查。

本地这一层，前端项目常用 **husky + commitlint**：husky 用来配置 Git 钩子，commitlint 在每次 `git commit` 时检查提交信息，格式不符合的提交会被拒绝。配置如下：

```js
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always',
      ['feat', 'fix', 'docs', 'style', 'refactor', 'perf', 'test', 'chore']],
    'subject-max-length': [2, 'always', 50],
  },
};
```

```bash
# .husky/commit-msg
npx --no -- commitlint --edit "$1"
```

代码本身也可以在 pre-commit 钩子里检查：运行格式化工具（如 Prettier、Black）、静态检查（如 ESLint、Checkstyle）和类型检查（如 TypeScript、mypy），不通过就无法提交。分支名可以写一个脚本在 push 前检查，前缀不是 `feature/`、`bugfix/`、`hotfix/`、`release/`、`chore/` 的分支会被拒绝。阿里云效等平台也在仓库设置里提供了分支命名和合并方向的限制。

本地钩子可以被跳过，所以服务端的 **CI/CD 流水线**还要再检查一遍。大厂通常设置几道"质量门禁"：代码能编译通过；单元测试全部通过，覆盖率不低于 80%；代码风格检查通过；安全扫描没有高危漏洞。有一项不通过，代码就不能合入主分支。

---

## 五、一个需求从开发到上线的过程

下面用一个"订单退款"需求为例，把前面几部分串起来：

{% mermaid %}
flowchart LR
    A["创建分支<br/>feature/REQ-1024-order-refund"] --> B["开发并分批提交<br/>pre-commit + commitlint 检查"]
    B --> C["Push 并发起 PR"]
    C --> D["CI 检查<br/>编译 / 测试 / 覆盖率 / 安全扫描"]
    D --> E["Code Review<br/>至少两人审批"]
    E --> F["合入 develop"]
    F --> G["随版本合入 master<br/>打 Tag v2.1.0"]
    G --> H["自动部署上线"]
    D -. 不通过 .-> B
    E -. 需要修改 .-> B
{% endmermaid %}

开发者小王拿到需求单 REQ-1024，从 `develop` 拉出分支 `feature/REQ-1024-order-refund`。开发时他把改动分成几次提交，每次 `git commit` 时，pre-commit 钩子会格式化代码并做静态检查，commitlint 检查提交信息，比如 `feat(order): add refund api`。

功能完成后，他把分支推到远程，发起 Pull Request，按模板填写改动说明和测试情况。CI 依次执行编译、单元测试、覆盖率统计和安全扫描，全部通过。两位同事审查后提了一处修改意见，小王改完重新提交，审批通过，代码合入 `develop`。

发版时，这个功能和其他改动一起合入 `master`，然后按**语义化版本**规范打 Tag。语义化版本号的格式是"主版本号.次版本号.修订号"：有不兼容的 API 变更时升主版本号，新增向下兼容的功能时升次版本号，只做向下兼容的 Bug 修复时升修订号。这次新增了退款功能，版本从 `v2.0.3` 升到 `v2.1.0`：

```bash
git tag -a v2.1.0 -m "release: v2.1.0 支持订单退款"
git push origin v2.1.0
```

Tag 推送后，流水线自动部署到生产环境，并根据这个版本里的 `feat` 和 `fix` 提交生成更新日志。

这个过程中任何一步不通过，都要修改后重新提交。如果以后这个功能出了问题，值班同学用 `git blame` 能看到 `feat(order): add refund api`，再通过它找到对应的 PR、需求单 REQ-1024 和当时的审查记录。

---

## 六、成本与起步建议

推行规范也有成本：需要配置和维护工具；团队刚开始用时要花几周适应；团队规模和业务变化后，规范也要跟着调整。另外，规范不宜定得太复杂，如果每次提交都要查文档，反而会降低效率。

团队规模越大，没有规范的代价越高。分支命名混乱可能导致部署错版本，提交信息不清楚会拖慢线上问题排查，未经审查的代码可能把 Bug 带到生产环境。

如果团队目前还没有任何规范，建议先做三件事：

1. **统一 Commit Message 格式**：采用 Conventional Commits，配合 commitlint 检查。成本低，见效快。
2. **确定分支模型**：最简单的版本是 `master` 对应线上、`develop` 用于开发、`feature` 分支开发具体功能。
3. **开启 Code Review**：先要求每次合入至少有一个人看过，再逐步完善。

