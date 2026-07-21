<div align="center">

# Applying SOLID

### 让 AI 用变化证据设计边界，而不是机械堆叠抽象

**Map the change. Name the client. Prove the contract. Build the smallest seam.**

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-111827?style=for-the-badge&logo=openai&logoColor=white)](SKILL.md)
[![Method](https://img.shields.io/badge/Method-Evidence_Driven-2563EB?style=for-the-badge)](#方法论)
[![SOLID](https://img.shields.io/badge/SOLID-Minimal_Seams-7C3AED?style=for-the-badge)](references/solid-reference.md)
[![Validation](https://img.shields.io/badge/Validation-Passing-059669?style=for-the-badge)](#验证结果)

[为什么需要它](#为什么需要它) · [快速开始](#快速开始) · [方法论](#方法论) · [实战示例](#实战示例) · [项目结构](#项目结构)

</div>

---

## 为什么需要它

SOLID 很容易被用成一套“代码外观检查”：

- 类大了就拆；
- 出现 `if` 就上策略模式；
- 每个类都配一个接口；
- 用了构造器注入就宣布满足 DIP；
- 现实世界里是 “is-a”，就直接继承。

结果往往不是更易维护，而是更多层、更多类型、更隐蔽的依赖，以及尚未发生就已经背上的兼容成本。

**Applying SOLID** 把五条原则重新组织成一套可执行、可审计的编程方法：先识别真实变化，再决定责任边界与依赖方向；只有抽象能够降低已经出现或已经确认的变化成本时，才引入扩展点。

| 教条式 SOLID | Evidence-Driven SOLID |
|---|---|
| 用类的大小判断 SRP | 用独立的变化原因与责任主体判断边界 |
| 用多态消灭所有条件分支 | 只保护已确认、会持续增长的变化轴 |
| 用签名一致判断 LSP | 用调用者可观察的行为契约验证替换 |
| 接口越小越好 | 接口由具名客户端及其最小能力塑造 |
| 构造器注入等于 DIP | 检查源码依赖方向与具体对象的装配位置 |
| 五条原则必须全部“应用” | 每条都允许 `PASS`、`FAIL` 或 `N/A` |

## 核心法则

> **NO ABSTRACTION WITHOUT A NAMED CLIENT, A STABLE CONTRACT, AND EVIDENCE OF VARIATION OR A REAL BOUNDARY**
>
> 没有具名客户端、稳定契约，以及变化证据或真实边界，就不引入抽象。

这里的“边界”可以是数据库、网络、文件系统、时钟、随机数、外部进程、框架或供应商 API。它不要求已经存在第二个实现，因为隔离不可控 I/O 本身就能带来可测试性和依赖方向上的收益。

## 方法论

```mermaid
flowchart TD
    contract["1 · 明确变更契约<br/>改变什么，保持什么"] --> map["2 · 建立变化地图<br/>演员、证据、爆炸半径"]
    map --> audit["3 · 五原则证据审计<br/>PASS / FAIL / N/A"]
    audit --> gate{"4 · 通过抽象门禁?"}
    gate -- "否" --> concrete["保留具体实现<br/>或局部条件分支"]
    gate -- "是" --> seam["5 · 设计最小接缝<br/>客户端拥有契约"]
    seam --> implement["6 · 测试保护下实施<br/>保持可观察行为"]
    implement --> simulate["7 · 模拟真实变化<br/>重新审计依赖与替换"]
    simulate --> verdict{"爆炸半径是否<br/>更小、更可预测?"}
    verdict -- "是" --> accept["接受设计<br/>记录证据与取舍"]
    verdict -- "否" --> map

    classDef evidence fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:1.5px
    classDef decision fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:1.5px
    classDef keep fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:1.5px
    classDef reject fill:#FFEDD5,stroke:#EA580C,color:#431407,stroke-width:1.5px
    class contract,map,audit evidence
    class gate,seam,implement,simulate,verdict decision
    class accept keep
    class concrete reject
```

### 1. 先写“变更契约”

在改结构之前，先回答：

- 本次请求要改变哪个可观察行为？
- 哪些结果、异常、顺序、副作用和兼容性必须保持？
- 哪些新变体已经确认，哪些只是“以后也许会有”？
- 公共 API、性能、部署和框架有哪些限制？

### 2. 再画“变化地图”

SOLID 处理的是变化成本，不是类的美观程度。对每条变化轴记录：

| 变化轴 | 谁提出变化 | 证据 | 当前爆炸半径 | 稳定性 |
|---|---|---|---|---|
| 折扣策略 | 产品 / 定价 | 已排期两种新策略 | 计算器 + 结算流程 | 高频变化 |
| 数据库 | 运维 | 只有迁移传闻 | 服务 + DAO | 未确认 |

同一原因变化的代码保持内聚；不同原因变化的代码才考虑分离。

### 3. 对五条原则逐项举证

| 原则 | 核心问题 | 强证据 | 最小响应 |
|---|---|---|---|
| **SRP** | 谁会因什么原因要求它变化？ | 无关需求反复修改同一模块 | 按变化原因分离责任 |
| **OCP** | 哪条变化轴反复编辑稳定流程？ | 已确认的新变体产生散弹式修改 | 为这一条轴增加接缝 |
| **LSP** | 替代实现能否保留调用者契约？ | 更强前置条件、新异常、破坏不变量 | 修复契约或移除继承关系 |
| **ISP** | 这个客户端真正需要哪些能力？ | 未使用方法、空实现、不支持异常 | 定义客户端拥有的窄能力 |
| **DIP** | 源码依赖究竟指向哪里？ | 核心策略导入数据库、框架或适配器 | 策略拥有端口，外层负责装配 |

### 4. 通过“抽象门禁”

至少满足一项，才值得引入接口、策略或端口：

1. 已存在两个或更多真实实现 / 算法；
2. 新变体已经确认，且会再次修改同一稳定策略；
3. 易变 I/O、供应商或框架跨越稳定业务策略；
4. 不同团队、角色或业务主体独立拥有这些变化；
5. 必须维护一个已发布的兼容 / 扩展契约。

引入抽象前还必须说清：**谁消费它、最小能力是什么、隔离什么变化、如何做契约测试、谁负责选择具体实现**。

### 5. 按这个顺序形成最小设计

```text
SRP 找边界 → ISP 塑造契约 → DIP 调整依赖方向
            → OCP 保护已证实的变化 → LSP 验证所有替代实现
```

这个顺序让五条原则互相约束，避免产生“很多小接口，但耦合一点也没下降”的伪 SOLID 设计。

## 快速开始

### 安装到 Codex Skills

克隆仓库：

```bash
git clone https://github.com/uzik3/applying-solid.git
```

Windows PowerShell：

```powershell
$skillTarget = "$env:USERPROFILE\.codex\skills\applying-solid"
New-Item -ItemType Directory -Force $skillTarget | Out-Null
Copy-Item -Recurse -Force .\applying-solid\* $skillTarget
```

macOS / Linux：

```bash
skill_target="${CODEX_HOME:-$HOME/.codex}/skills/applying-solid"
mkdir -p "$skill_target"
cp -R applying-solid/. "$skill_target/"
```

安装后重新打开 Codex 任务，让 Skill 被重新发现。

### 调用 Skill

直接指定：

```text
Use $applying-solid to review this checkout module and propose the smallest
evidence-based refactor. Preserve public behavior and cite file-level evidence.
```

中文示例：

```text
使用 $applying-solid 审查并重构这个订单模块。
先列出变化契约和变化地图，再对 SRP/OCP/LSP/ISP/DIP 分别给出
PASS、FAIL 或 N/A；只实施能通过抽象门禁的最小改动，并验证行为不变。
```

它也会在以下任务中自动匹配：

- 需求变更会同时波及多个模块；
- 中央 `if/else` 或 `switch` 随变体持续增长；
- 子类不能透明替换父类；
- 接口迫使实现类提供无用方法；
- 业务策略直接依赖数据库、HTTP、框架或具体适配器；
- 用户明确要求 SOLID、SRP、OCP、LSP、ISP 或 DIP 审查。

## 它会产出什么

Skill 要求按固定顺序交付结果，方便人类快速审查：

1. **Verdict**：实施、重构、部分重构，或保持不变；
2. **Behavior & constraints**：要改变和必须保持的行为；
3. **Evidence audit**：五行 `PASS` / `FAIL` / `N/A` 表；
4. **Minimal design**：责任、客户端契约、依赖方向、装配根；
5. **Change set**：准确到文件与符号的改动范围；
6. **Tests**：特征、契约、单元、集成和兼容性测试；
7. **Deferred work**：明确不做的推测性抽象与无关清理；
8. **Trade-offs**：新增间接层、迁移成本、性能和剩余风险。

一个典型审计表如下：

| Principle | Status | Concrete evidence | Risk | Smallest response |
|---|---|---|---|---|
| SRP | `FAIL` | `CheckoutService` 同时计算、持久化、开票 | 无关变化互相回归 | 分离 I/O 边界，保留编排 |
| OCP | `FAIL` | 两个已排期折扣继续修改同一分支 | 中央流程持续增长 | 提取折扣策略 |
| LSP | `N/A` | 当前没有行为子类型 | 无 | 不引入继承 |
| ISP | `PASS` | 每个端口只有客户端需要的能力 | 低 | 保持现状 |
| DIP | `FAIL` | 应用服务直接构造 MySQL DAO | 核心绑定基础设施 | 外移到 composition root |

## 实战示例

### 问题：注入了依赖，就满足 DIP 吗？

下面的代码看似支持注入，但默认构造器仍让高层策略依赖 MySQL：

```java
public CheckoutService() {
    this(new MySqlOrderRepository());
}
```

Applying SOLID 会检查的不是“有没有构造器参数”，而是：

```text
运行时调用：       application policy -> port -> adapter
源码依赖：         application policy -> port <- adapter
具体对象构造：     composition root -> policy + adapter
```

因此具体构造应移到应用入口、工厂、模块或 composition root：

```java
public final class CheckoutCompositionRoot {
    public static CheckoutService create(DataSource dataSource) {
        return new CheckoutService(new MySqlOrderRepository(dataSource));
    }
}
```

完整 Java 示例包含折扣策略、客户端拥有的端口、基础设施适配器、装配根，以及应验证的契约测试，见 [Java Checkout Example](references/java-checkout-example.md)。

## 什么时候不该抽象

以下情况通常应该保留具体代码：

- 接口只有一个实现，没有真实边界，也没有确认的第二个变体；
- 分支数量少、局部、稳定，而且放在一起更容易理解；
- 工厂只创建一个稳定类型，并不承担选择责任；
- 两个被拆开的模块总是因同一原因一起变化；
- 所谓扩展 API 每增加一个实现就要修改；
- 引入 DI 框架的复杂度高于手工构造带来的收益。

正确答案可以是**删除抽象**，也可以是**保持代码不变**。SOLID 的目标是缩小真实变化的爆炸半径，不是增加类型数量。

## 验证结果

该 Skill 已完成结构验证和前向场景测试：

| 验证项 | 结果 |
|---|---|
| Skill frontmatter、命名与目录结构 | `PASS` |
| 本地链接、Markdown 围栏与占位符检查 | `PASS` |
| 混合业务策略与 I/O 边界场景 | `PASS` |
| 单实现接口 / 推测性扩展的过度设计场景 | `PASS` |
| LSP 与 ISP 行为契约识别场景 | `PASS` |
| DIP 微测试：无指导对照组 | `5/5` 选择了把 MySQL 默认构造留在高层模块的错误方案 |
| DIP 微测试：加载 Skill | `5/5` 选择了外置 composition root 的正确方案 |

这组测试重点验证了一个常见但隐蔽的问题：**依赖注入是构造技术，不自动等于依赖倒置；真正决定 DIP 的是契约归属、源码依赖方向和具体装配位置。**

## 项目结构

```text
applying-solid/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── java-checkout-example.md
    └── solid-reference.md
```

| 文件 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | Agent 执行的核心工作流、门禁、输出契约与红旗检查 |
| [solid-reference.md](references/solid-reference.md) | 五条原则的精确定义、证据问题、验证方法和一手资料 |
| [java-checkout-example.md](references/java-checkout-example.md) | 可迁移的 Java 结算重构示例与测试策略 |
| [openai.yaml](agents/openai.yaml) | Codex UI 展示信息与默认调用提示 |

## 资料基础

本 Skill 以经典论文和作者原始材料为基础，并把结论转化为工程检查项：

- [Robert C. Martin — Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf)
- [Robert C. Martin — The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
- [Robert C. Martin — The Open Closed Principle](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html)
- [Liskov & Wing — A Behavioral Notion of Subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)
- [Robert C. Martin — The Interface Segregation Principle](https://objectmentor.com/resources/articles/isp.pdf)
- [Robert C. Martin — A Little Architecture](https://blog.cleancoder.com/uncle-bob/2016/01/04/ALittleArchitecture.html)

更完整的定义、边界条件与官方延伸阅读见 [SOLID Evidence Reference](references/solid-reference.md)。

## 参与改进

欢迎通过 Issue 或 Pull Request 分享：

- 能暴露原则冲突的真实代码案例；
- 机械套用 SOLID 导致的过度设计反例；
- 不同语言、范式和架构中的最小接缝实践；
- 更强的契约测试、架构测试或验证场景。

请尽量附上变化来源、现有爆炸半径、调用者契约和修改前后的验证证据。

<div align="center">

---

**Good design is not the most abstract design. It is the design that makes proven change local, explicit, and safe.**

</div>
