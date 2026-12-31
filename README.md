# 编程成长轨迹 · 2025 → 2026

<p>
  <img alt="period" src="https://img.shields.io/badge/2025.09%20%E2%86%92%202026.12-18%20months-1f6feb?style=flat-square">
  <img alt="stages" src="https://img.shields.io/badge/%E9%98%B6%E6%AE%B5-6-2ea043?style=flat-square">
  <img alt="repos" src="https://img.shields.io/badge/%E4%BB%93%E5%BA%93-11-8957e5?style=flat-square">
  <img alt="school" src="https://img.shields.io/badge/%E8%B1%AB%E7%AB%A0%E5%B8%88%E8%8C%83%E5%AD%A6%E9%99%A2-%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%202025%E7%BA%A7-f0883e?style=flat-square">
</p>

这里放的不是"作品集"，是**轨迹**：一年半里我换过五次技术栈，每一次都是被上一个项目里具体的痛点逼出来的，不是跟着教程走的。

## 一次换挡，接着一次

```mermaid
flowchart LR
    A["控制台 C<br/>2025 秋<br/><i>数组写死 [100]</i>"] --> B["数据结构<br/>2026 春<br/><i>手写链表/排序</i>"]
    B --> C["C++ / Qt<br/>2026.05<br/><i>第一次做界面</i>"]
    C --> D["Tkinter 课设<br/>+ Canvas 游戏<br/>2026.06<br/><i>CSV 当数据库</i>"]
    D --> E["Java / Swing<br/>2026.09<br/><i>面向对象</i>"]
    E --> F["Spring Boot<br/>+ MySQL<br/>2026.11<br/><i>真上线、真有人用</i>"]
    F --> G["本地 RAG<br/>2026.12<br/><i>语料不出本机</i>"]

    style A fill:#161b22,stroke:#30363d,color:#c9d1d9
    style B fill:#161b22,stroke:#30363d,color:#c9d1d9
    style C fill:#161b22,stroke:#30363d,color:#c9d1d9
    style D fill:#161b22,stroke:#30363d,color:#c9d1d9
    style E fill:#161b22,stroke:#30363d,color:#c9d1d9
    style F fill:#161b22,stroke:#30363d,color:#58a6ff
    style G fill:#161b22,stroke:#30363d,color:#58a6ff
```

关键不是"我学了几门语言"，而是每次换挡的**原因**都能指到一个具体 bug 上。

## 全景

| # | 时间 | 阶段 | 关键词 | 当时的边界（后来自己补的） |
| --- | --- | --- | --- | --- |
| 0 | 2025.07–09 | 高考后自学 | C 基础语法、循环、数组 | 只会写单文件，没版本管理概念 |
| 1 | 2025.10–2026.01 | 大一上 · C 语言 | 结构体、文件读写、Visual Studio 工程 | 数组长度 `[100]` 写死，`scanf` 不校验返回值 |
| 2 | 2026.02–05 | 大一下 · 数据结构 | 链表、栈队列、排序、复杂度 | 只关心"跑对"，不关心内存与边界 |
| 3 | 2026.05–06 | 第一次做界面 | Qt Widgets + CMake + 信号槽 | `QTableWidget` 直塞数据，几千行就卡 |
| 4 | 2026.06 | 课设与游戏 | Python/Tkinter/CSV、HTML5 Canvas | CSV 当数据库；单文件 2922 行，零模块化 |
| 5 | 2026.09–10 | 大二上 · Java | 面向对象、Swing、事件监听 | 异常靠 `printStackTrace`，除零没处理 |
| 6 | 2026.11–12 | 真项目 | Spring Boot、MySQL、权限模型、RAG | 权限散在 Controller，索引没按查询模式设计 |

完整方案（含每阶段的代码证据与时间戳依据）见 [项目时间线整理方案](https://github.com/wangjunyu-dev/learning-journey/blob/main/timeline.md)。

## 阶段详解

### 0 · 2025 暑假：高考之后

志愿填完的那个暑假才开始碰代码。没留下系统的东西——都是在本子上抄的例子和几个 `printf` 小练习，现在回头看连编译环境都装得乱七八糟。

真正落盘的代码从 2025 年 10 月开始，也就是下面阶段 1。

---

### 1 · 2025 秋 大一上：C 语言

第一次用 Visual Studio 建**解决方案**，知道代码要分文件、要写头文件。写过一个控制台通讯录：结构体数组 + 文件读写，`fopen` 失败也不判断。

- 代表产出：[`coursework-c`](https://github.com/wangjunyu-dev/coursework-c) —— 上机实验、各次作业、实验报告
- 当时的局限：数组一律 `[100]`，超了就崩；不会 `malloc`，也不知道为什么要有它

---

### 2 · 2026 春 大一下：数据结构

第一次被"这题 O(n²) 过不了"教育。手写链表、栈、队列、各种排序，作业里有手写推导稿——现在看那些涂改比代码更能说明当时在纠结什么。

- 代表产出：[`coursework-dsa`](https://github.com/wangjunyu-dev/coursework-dsa) —— 六次作业、实验报告、期末复习
- 当时的局限：能跑就行，边界条件经常靠试

---

### 3 · 2026.05：第一次做界面（技术第一次跳档）

从黑框跳到窗口。Qt 的 `QObject`、信号槽、`CMakeLists.txt` 全是现学的，`connect` 写错没有报错、只有没反应，查了一晚上。

- 代表产出：[`qt-csv-viewer`](https://github.com/wangjunyu-dev/qt-csv-viewer) —— Qt6 + CMake，CSV 读进 `QTableWidget`
- 当时的局限：不知道 Model/View，数据一多就卡

---

### 4 · 2026.06：课设与游戏（产出最密集的一个月）

三件事挤在一起：把"控制台通讯录"升级成带界面的三套管理系统；课程设计要交；以及深夜突发奇想写的弹幕游戏。

- [`coursework-dsa`](https://github.com/wangjunyu-dev/coursework-dsa) 里的三套课设：Python + Tkinter，CSV 当数据库，截图是当时的真实运行画面
- [`thunder-fighter`](https://github.com/wangjunyu-dev/thunder-fighter)：单文件 HTML，2922 行，子弹每帧 `new`、碰撞是粗矩形
- 当时的局限：**没有数据库概念**（CSV 就是库）、**没有模块化**（一个文件到底）

这两条局限，正好是后面两个阶段的主题。

---

### 5 · 2026 秋 大二上：Java 与面向对象

从"写函数"切换到"设计类"。计算器 GUI 第一版用 4×5 的 `GridLayout` 硬铺按钮，点除零直接抛异常崩掉；第二版才补 `try-catch` 和提示框。

- 代表产出：[`coursework-java`](https://github.com/wangjunyu-dev/coursework-java)、[`employee-management-system`](https://github.com/wangjunyu-dev/employee-management-system)
- 当时的局限：分层是为了交作业好看，不是真解耦

---

### 6 · 2026.11–12：真项目（本节是全部阶段的结果）

当上校创新创业中心信息化部部长之后，代码第一次有了"用户"——需求来自部门，改一个字段会有人真的用错。

- [`cxcy-center-system`](https://github.com/wangjunyu-dev/cxcy-center-system)：Spring Boot + MyBatis + MySQL，正式系统（脱敏展示版）
- [`cxcy-ui-prototypes`](https://github.com/wangjunyu-dev/cxcy-ui-prototypes)：一期到四期的原型演进，四份 HTML 能看到界面怎么一步步长出来的
- [`campus-iam-db`](https://github.com/wangjunyu-dev/campus-iam-db)：权限库设计，触发器、存储过程、典型查询
- [`digital-twin-local-rag`](https://github.com/wangjunyu-dev/digital-twin-local-rag)：把个人历史语料做成本地 RAG，语料不出本机
- [`exam-review`](https://github.com/wangjunyu-dev/exam-review)：期末给自己和同学做的刷题页

**闭环**：阶段 4 拿 CSV 当库 → 这里换成关系库 + 触发器；阶段 4 单文件 2922 行 → 这里分层 + ORM；阶段 3 的 `QTableWidget` 直塞数据 → 这里知道先看查询模式再建索引。

## 仓库索引

| 仓库 | 时间 | 技术栈 | 状态 |
| --- | --- | --- | --- |
| [cxcy-center-system](https://github.com/wangjunyu-dev/cxcy-center-system) | 2026.11–12 | Spring Boot · MyBatis · MySQL | 公开 |
| [employee-management-system](https://github.com/wangjunyu-dev/employee-management-system) | 2026.10–12 | Java · Swing · JDBC | 公开 |
| [digital-twin-local-rag](https://github.com/wangjunyu-dev/digital-twin-local-rag) | 2026.12 | Python · 向量检索 · Ollama | 公开 |
| [campus-iam-db](https://github.com/wangjunyu-dev/campus-iam-db) | 2026.11–12 | MySQL · 触发器 · 存储过程 | 公开 |
| [thunder-fighter](https://github.com/wangjunyu-dev/thunder-fighter) | 2026.06 | HTML5 Canvas · 原生 JS | 公开 |
| [exam-review](https://github.com/wangjunyu-dev/exam-review) | 2026.12 | HTML · 原生 JS | 公开 |
| [cxcy-ui-prototypes](https://github.com/wangjunyu-dev/cxcy-ui-prototypes) | 2026.11–12 | HTML · 原生 CSS | 公开 |
| coursework-dsa | 2026.02–06 | Python · Tkinter · CSV | 私有 |
| coursework-c | 2025.10–2026.05 | C · Visual Studio | 私有 |
| coursework-java | 2026.09–12 | Java · Swing | 私有 |
| [qt-csv-viewer](https://github.com/wangjunyu-dev/qt-csv-viewer) | 2026.05 | C++ · Qt6 · CMake | 公开 |
| archive-digital-twin | 2026.06–12 | Python · 数据采集 | 私有 |
| cxcy-beta-checklist | 2026.12 | 静态 HTML · 内测分工 | 私有 |

原来设私有的 qt-csv-viewer、四期原型脱敏后公开；数字分身的原始档案仓、内测清单和 `coursework-*` 三仓仍是私有（含学号、个人信息、他人数据）。**这些私有项目的技术与思路说明在 [private-projects.md](private-projects.md)**——代码不公开，事情说清楚。

## 关于这份轨迹的真实性

- 每个阶段的时间来自**文件的实际创建/修改时间**，不是事后编排的顺序。
- README 里写的"当时的局限"是真的局限——代码没重写，粗糙的地方就留在仓库里。
- 各仓库的 commit 时间是 2026 年底集中整理的，所以 commit 时间**不代表**开发时间，以 README 顶部的时间标注为准。

---

<p align="center"><sub>从 printf 到 RAG，18 个月。</sub></p>


