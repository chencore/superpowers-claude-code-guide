# 2026 AI效率神器：Superpowers + Claude Code 保姆级教程

> 原文作者：狂师（博客园）
> 整理：chencore
> 原文链接：https://www.cnblogs.com/jinjiangongzuoshi/p/19863212

---

## 一、AI 编程的"野蛮生长"带来的问题

Claude Code 作为 Anthropic 推出的终端 AI 编程工具，凭借强大的代码理解与生成能力，成为 2026 年最火 AI 编程工具之一，但原生模式存在明显短板：

| 问题 | 描述 |
|------|------|
| **需求理解偏差** | 让你"加个登录功能"，AI 立刻开始写代码，不问清是 OAuth、JWT 还是 Session |
| **缺乏标准化工程流程** | 全靠用户手动引导 |
| **跳过关键环节** | 容易跳过需求分析、架构设计、测试验证等 |
| **长会话漂移** | 复杂项目容易失控，连续工作 1 小时后 AI 忘记最初的架构约定，代码风格混乱 |
| **团队协作困难** | 每个人"调教 AI"的方式不一样，难以统一 |

**这些问题，其实并不是 AI 大模型能力的问题，而是缺乏工程纪律的表现。**

---

## 二、Superpowers 到底是什么？

Superpowers 是由 **Jesse Vincent（obra）** 打造的开源 AI 编程工作流框架，核心理念是：

> **Process over Prompt（流程大于提示词）**

它给 AI 套上软件工程的"纪律与护栏"，让它像资深工程师一样**先思考、再规划、后编码、必验证**。

- **2025 年 10 月** 开源
- **2026 年初** 进入 Anthropic 官方插件市场后迅速爆发
- **123,000+** star，一度成为 GitHub Trending 榜首

### 核心定位

Superpowers **不是**：
- 代码生成工具
- 让 AI 变得更聪明的工具

Superpowers **是**：
- 基于 Anthropic Agent Skills 的技能工作流框架
- 一套完整的 AI 开发方法论 + 可组合技能库
- 将单次对话转变为结构化软件工程流程

### 开发流程强制遵循

```
头脑风暴 → 方案设计 → 编写计划 → 执行开发 → TDD 测试 → 代码审查 → 系统化调试
```

它把软件工程最佳实践（TDD、Code Review、Spec-Driven、Git Worktree、子 Agent 协作）全部封装成 AI 可自动执行的 Skills，让大模型从"代码生成器"变成"真正懂工程的 Junior Engineer"。

**核心理念：TDD（红-绿-重构）**

- **RED**：先写一个会失败的测试
- **GREEN**：用最少的代码让它通过
- **REFACTOR**：优化代码

---

## 三、安装方式

### 支持平台

Superpowers 支持 **Claude Code、Cursor、Codex、OpenCode、Gemini CLI** 等主流 AI 编码工具。

### 3.1 官方市场安装（推荐）

在 Claude Code 终端中执行两条命令：

```bash
# 步骤 1：注册 Superpowers 市场源
/plugin marketplace add obra/superpowers-marketplace

# 步骤 2：安装插件
/plugin install superpowers@superpowers-marketplace
```

**2026 年 1 月起更简便的方式** —— 直接通过 Anthropic 官方市场：

```bash
/plugin install superpowers@claude-plugins-official
```

### 3.2 验证安装

安装后重启 Claude Code，输入 `/` 就能看到以 `superpowers:` 开头的命令：

```
/superpowers
```

三个核心命令：

| 命令 | 作用 |
|------|------|
| `/superpowers:brainstorm` | 交互式设计细化 |
| `/superpowers:write-plan` | 创建实现计划 |
| `/superpowers:execute-plan` | 使用子代理执行计划 |

---

## 四、核心功能与用法

### 4.1 核心技能速览

| Skill | 触发方式 | 作用 |
|-------|----------|------|
| **brainstorming** | `/superpowers:brainstorm` | 开写代码前的苏格拉底式问答，理清需求 |
| **writing-plans** | `/superpowers:write-plan` | 生成详细的实现计划文档 |
| **executing-plans** | `/superpowers:execute-plan` | 按计划用子 Agent 执行 |
| **test-driven-development** | 自动触发 | 强制 TDD：先写失败的测试，再写实现 |
| **systematic-debugging** | 自动触发 | 4 阶段调试法：复现→定位→修复→验证 |
| **dispatching-parallel-agents** | 自动触发 | 多个独立任务并行分发给子 Agent |
| **verification-before-completion** | 自动触发 | 完成前必须跑验证，不能"我觉得没问题" |
| **requesting-code-review** | `/superpowers:requesting-code-review` | 完成后发起代码审查 |
| **using-git-worktrees** | 自动触发 | 用 Git Worktree 隔离每个任务 |

---

### 4.2 标准开发工作流

#### 阶段一：Brainstorm（先思考再动手）

**颠覆性功能**：阻止 Claude 在没想清楚之前写代码。

当你说"帮我加一个用户登录功能"，没有 Superpowers 的 Claude 会直接开始写代码。有了 Superpowers，它会先进入 Brainstorming 模式，用**苏格拉底式提问**帮你理清需求：

**工作流程：**
1. AI 停止编码冲动，进入"苏格拉底式提问"模式
2. 询问业务目标、约束条件、技术偏好
3. 澄清模糊需求，识别隐藏假设
4. 输出经过验证的设计方案

**示例对话：**
```
用户：帮我做个登录功能

Claude：我将使用 brainstorming 技能来探索这个功能。

首先，让我问几个澄清问题：
1. 这个登录功能是要加到哪个项目里？还是一个全新的项目？ → 全新项目
2. 你希望用什么技术栈来做？ → 全栈 JS
3. 前端框架用哪个？ → React
4. 登录认证方式用哪种？ → 账密 + OAuth
5. 数据库用哪个？ → SQLite
...
```

**为什么这很重要**

> AI 最贵的 Bug 不是语法错误，而是方向错误。你让它写了 500 行代码才发现"我其实不需要造火箭，我只是想要一个能跑起来的 MVP"——这才是真正的浪费。

Brainstorming 阶段消耗的 token 不多（通常 3000-5000），但能避免方向性的返工。投入产出比极高。

**建议**：任何超过 50 行代码的功能，都先跑一次 `/superpowers:brainstorm`。

---

#### 阶段二：Write Plan（编写计划）

**触发方式**：`/superpowers:write-plan`

**输出格式：**
- 将功能拆解为 2-5 分钟可完成的微任务
- 每个任务标注精确的文件路径
- 显示任务依赖关系图
- 预估时间和风险点

---

#### 阶段三：Execute Plan（执行计划）

**触发方式**：`/superpowers:execute-plan`

**执行机制：**
- **子代理调度**：为每个任务创建全新 Claude 实例，携带最小必要上下文
- **TDD 强制执行**：子代理必须先写测试文件，看到测试失败，再写实现
- **双阶段审查**：任务完成后先自审查，再提交给专门的 code-reviewer 代理
- **Git 工作流**：自动在隔离 worktree 中工作，保持 main 分支干净

---

### 4.3 最佳实践

#### 实践一：TDD 模式（先写测试再写代码）

Superpowers 的 TDD 实现非常激进：如果让 Claude 写代码但没有先写失败的测试，它会拒绝。

**工作流程：**
1. Claude 根据需求写一个测试 → 必须是 **FAILING**（Red）
2. 确认测试失败后，写最少的代码让测试通过（Green）
3. 重构代码（Refactor）
4. 重复，直到所有功能完成

**为什么比"先写代码再补测试"好？**

| 方式 | AI 行为 |
|------|---------|
| 先写代码再补测试 | AI 会按照实现来写测试——它知道代码怎么跑，所以测试永远通过，但不测边界情况 |
| 先写测试再写代码 | AI 会按照需求来写测试——它还不知道实现细节，所以测试会覆盖各种预期行为，包括异常情况 |

---

#### 实践二：并行 Agent（大任务分而治之）

当有多个互不依赖的任务时，Superpowers 会自动启动多个子 Agent 并行执行。

**示例：**
```
用户："帮我把这 6 个 API 接口都加上参数校验和错误处理"

Superpowers 分析后发现这 6 个接口互不依赖 →
自动分发给 3 个子 Agent 并行处理 →
每个子 Agent 遵循 TDD 流程 →
完成后合并，跑一遍集成测试
```

**效果对比：**

| 方式 | 6 个接口的处理时间 | Token 消耗 |
|------|------------------|-----------|
| 串行（无 Superpowers） | ~15 分钟 | ~80k tokens |
| 并行（Superpowers） | ~6 分钟 | ~90k tokens |

Token 消耗略多，但时间节省 **60%**。

---

#### 实践三：配合 Git Worktrees

Superpowers 会自动为每个子 Agent 创建独立的 Git Worktree，避免文件冲突。完成后自动合并。你不需要手动管理——这一切都是自动的。

---

### 4.4 系统性调试

**没有 Superpowers 的 Claude 改 Bug：**
```
报错了 → 单点改一下，比如加个 try-catch → 不报错了 → "修好了！"
```

**有 Superpowers 的 Claude 改 Bug：**

| 阶段 | 行为 |
|------|------|
| Phase 1 | 复现 → 写一个能稳定触发 Bug 的测试用例 |
| Phase 2 | 定位 → 追踪调用链，找到根因（不是症状） |
| Phase 3 | 修复 → 改根因，而不是包一层 catch |
| Phase 4 | 验证 → 跑测试确认修复，检查没有引入新问题 |

---

### 4.5 完整工作流串联

开发一个功能的完整工作流：

```
Step 1: /superpowers:brainstorm
  → 苏格拉底式问答，理清需求和边界

Step 2: /superpowers:write-plan
  → 生成实现计划：文件列表、依赖关系、任务拆分

Step 3: 审阅计划，修改后确认
  → Claude 不会在你没确认前动手

Step 4: /superpowers:execute-plan
  → 自动分发给子 Agent
  → 每个 Agent 遵循 TDD
  → 任务间自动 Code Review
  → 关键问题阻塞推进

Step 5: 验证 + Code Review
  → verification-before-completion 自动跑测试
  → requesting-code-review 发起最终审查
```

**这套流程跑下来，产出的代码质量跟有经验的工程师写的没有明显差距。** 关键不在于 AI 的能力变强了，而在于 Superpowers 用流程约束住了 AI 容易犯的错误。

---

## 五、常见误区

### 误区一：每个小任务都要走完整流程

**不需要。** 改一行 CSS、修一个 typo，直接告诉 Claude 就行。Superpowers 的完整工作流适合 **50 行以上**的功能开发和 Bug 修复。

### 误区二：Superpowers 会消耗更多 Token

短期看是的，长期看不是。Brainstorming + TDD 会多消耗 10-20% 的 Token，但减少了 60-70% 的返工。**算总账，Token 消耗反而降低。**

### 误区三：TDD 太慢了，我就想快速出个原型

Superpowers 不是铁板一块。你可以只用 Brainstorming 和 Plan，跳过 TDD。

> 建议：原型阶段跳过 TDD 没问题，但正式开发一定要开。原型的 Bug 你可以容忍，上线的 Bug 你容忍不了。

---

## 六、使用技巧

### 技巧一：自然语言驱动，不用记命令

直接描述任务，插件自动匹配技能：

| 描述 | 触发 |
|------|------|
| "帮我重构这个模块" | 触发计划 + 审查 |
| "这个报错帮我定位" | 触发系统化调试 |
| "帮我做代码评审" | 触发审查技能 |

### 技巧二：复杂项目必开 Git Worktrees

开发前主动要求：
```
用 git worktrees 隔离开发，避免影响主线
```
安全试错，改崩直接丢弃，零风险。

### 技巧三：强制高质量输出

在需求前加一句：
```
按 Superpowers 完整流程，先 brainstorm，再 write-plan，最后 execute-plan，必须做 TDD 和 code review
```

### 技巧四：团队统一 AI 开发规范

全团队统一安装 Superpowers，实现：
- 统一开发流程
- 统一代码规范
- 统一审查标准
- 降低沟通成本，提升交付质量

### 技巧五：长项目会话管理

超长期项目（数周）仍可能积累上下文债务。解决方案：

- 定期 `/compact`：压缩历史对话，保留关键决策
- 文档化架构决策：让 Superpowers 在 Plan 阶段输出 `ARCHITECTURE.md`
- 使用 Git Worktree 隔离：每个大功能独立分支，完成后合并清理

### 技巧六：与 VS Code 集成

虽然 Superpowers 主要运行在 Claude Code 终端，但你可以：
- 在 VS Code 中安装 Claude Code Extension
- 使用 VS Code 终端运行 `claude` 命令
- 在 VS Code 中查看 Superpowers 生成的代码和测试文件
- 利用 VS Code 的 Git 面板管理 Superpowers 创建的 worktree 分支

---

## 七、总结

### 优点

- **代码质量显著提升**：不是 AI 变聪明了，是流程把常见错误堵住了
- **减少焦虑**：以前让 AI 写代码总担心"它是不是又在瞎写"，现在每一步都有验证
- **适合团队推广**：新人用 Claude Code 最大的问题是"不知道怎么用好"，Superpowers 给了一个标准工作流

### 不足

- 简单任务有些重：改个文案也要走 Brainstorm 会让人烦（但可以跳过）
- 并行 Agent 偶尔冲突：Git Worktree 合并时极少数情况会有冲突，需要手动解决
- Token 消耗增加：完整工作流比直接写代码多消耗 10-20% Token

### 一句话总结

> **正式项目必装，写脚本做原型随意。**

Superpowers 代表了一种范式转变：**与其追求更聪明的模型，不如让现有模型遵循更严格的纪律。**

它把 Claude Code 从"一个反应灵敏的编程助手"转变为"一个自律的、可预测的、可审计的开发流程"。对于正在将 AI 编程投入生产的团队来说，Superpowers 正迅速成为**基础设施级的必需品**。

> AI 编程的竞争，早已不是"谁会用 AI 写代码"，而是谁能用 AI 写出稳定、健壮、可上线的工程级代码。

---

## 参考资源

- **GitHub 仓库**：[obra/superpowers](https://github.com/obra/superpowers)
- **官方文档**：[lzw.me/docs/opencodedocs/obra/superpowers](https://lzw.me/docs/opencodedocs/obra/superpowers)

---

*整理自博客园文章，原文作者：狂师*
