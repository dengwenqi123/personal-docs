# 嵌入式 Crash AI Debug — MVP 工程落地方案

## 概述

基于 [设计方案](./2026-02-25-embedded-crash-ai-debug-design.md) 的 5 阶段闭环，MVP 聚焦最核心价值链：

```
coredump + ELF + 执行日志
    → GDB 提取结构化数据
    → AI Agent 分析根因
    → 生成修复 patch
    → 编译验证
```

### MVP 范围

| 包含 | 不包含（后续迭代） |
|------|---------------------|
| GDB Python 扩展提取 crash 数据 | MCP GDB Server（交互式查询） |
| AI Skill 驱动的根因分析 | CI 自动出包验证 |
| 双层 patch 生成 | 自动刷机测试 |
| 本地编译验证 | 知识库沉淀 |

### 目录结构

```
项目根目录/
├── .agents/skills/crash-debug/
│   └── SKILL.md                ← 模块 B: AI 分析 Skill
├── scripts/
│   └── crash_extractor.py      ← 模块 A: GDB 提取脚本
├── .crash-analysis/             ← 运行时生成
│   ├── crash_report.json       ← 结构化 crash 数据
│   ├── source_context/         ← backtrace 涉及的源码片段
│   ├── crash_log.txt           ← crash 前执行日志
│   ├── root_cause_report.md    ← 输出：根因报告
│   └── fix.patch               ← 输出：修复补丁
```

---

## 模块 A：crash-extractor（GDB Python 扩展）

### 职责

加载 ELF + coredump，自动提取所有关键信息，输出结构化 JSON。

### 使用方式

```bash
arm-none-eabi-gdb -x scripts/crash_extractor.py \
    --args nuttx.elf core.dump crash_log.txt
```

### 提取内容

| 数据项 | GDB 命令 | 说明 |
|--------|----------|------|
| backtrace | `bt full` | 完整调用栈 + 局部变量 |
| 寄存器 | `info registers` | 所有通用寄存器 + 特殊寄存器 |
| Fault 状态 | 读取 CFSR/HFSR/MMFAR/BFAR | 判断 crash 类型 |
| 任务信息 | `info threads` | NuttX 任务列表、当前任务、栈使用率 |
| 源码上下文 | `list` | backtrace 中每个函数前后 30 行 |
| 内存区域 | `info mem` | 可用内存区域映射 |

### 输出格式

```json
{
  "crash_type": "hard_fault | bus_fault | usage_fault | stack_overflow | watchdog | assert_fail",
  "fault_address": "0x08012345",
  "fault_detail": {
    "cfsr": "0x00000001",
    "hfsr": "0x40000000",
    "mmfar": "0x00000000",
    "bfar": "0x00000000",
    "description": "IACCVIOL: Instruction access violation"
  },
  "registers": {
    "r0": "0x00000000", "r1": "0x20001234", "r2": "0x00000005",
    "r3": "0x08011000", "r4": "0x20002000", "r5": "0x00000001",
    "r6": "0x00000000", "r7": "0x20003ef0", "r8": "0x00000000",
    "r9": "0x00000000", "r10": "0x00000000", "r11": "0x00000000",
    "r12": "0x00000000", "sp": "0x20003f00", "lr": "0x08011abc",
    "pc": "0x08012344", "xpsr": "0x61000000"
  },
  "backtrace": [
    {
      "frame": 0,
      "addr": "0x08012344",
      "func": "audio_process_frame",
      "file": "audio/process.c",
      "line": 142,
      "locals": {
        "buffer": "0x0",
        "frame_size": "256",
        "channel": "0x20001234"
      }
    }
  ],
  "task_info": {
    "current_task": {
      "name": "audio_task",
      "pid": 3,
      "priority": 100,
      "stack_base": "0x20003000",
      "stack_size": 4096,
      "stack_used": 3840
    },
    "all_tasks": []
  },
  "build_info": {
    "commit": "abc1234",
    "branch": "main",
    "elf_path": "/build/nuttx.elf",
    "build_time": "2026-02-25T10:00:00Z"
  },
  "log_tail": "crash 前最后 100 行日志（从 crash_log.txt 提取）"
}
```

### 实现要点

1. **Fault 类型自动识别**：读取 Cortex-M 的 CFSR（Configurable Fault Status Register）各位来判断具体 fault 类型
2. **源码提取**：对 backtrace 中每个 frame，用 `gdb.execute(f'list {file}:{line-30},{line+30}')` 提取上下文，保存到 `source_context/{func_name}.c`
3. **日志截取**：从 crash_log.txt 中提取最后 100 行，嵌入 JSON
4. **错误容忍**：某些字段提取失败时（如无符号信息），标记为 `"unavailable"` 而非中断

---

## 模块 B：crash-debug-skill（Kiro Agent Skill）

### 文件位置

`.agents/skills/crash-debug/SKILL.md`

### Skill 完整内容

```markdown
# Crash Debug — 嵌入式系统 Crash 自动分析与修复

## 触发条件

当用户提到以下关键词时触发：
- "分析 crash"、"coredump 分析"、"crash debug"、"崩溃分析"
- 或项目中存在 .crash-analysis/crash_report.json

## 输入要求

- .crash-analysis/crash_report.json（必须）
- .crash-analysis/crash_log.txt（推荐）
- .crash-analysis/source_context/（推荐）
- 项目源码仓库（用于理解上下文和生成 patch）

## 铁律

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST**
— 不理解根因，不生成修复。

## Phase 1: 数据理解

读取 crash_report.json，建立以下认知：

1. **崩溃位置**：PC 指向哪个函数的哪一行
2. **崩溃类型**：从 fault_detail 判断是什么类型的异常
3. **数据状态**：寄存器和局部变量的值是否异常（NULL、越界、非法地址）
4. **调用路径**：backtrace 展示的完整调用链
5. **任务上下文**：哪个任务崩溃、栈使用率
6. **时序线索**：crash_log 中 crash 前的事件序列

## Phase 2: 假设生成

基于 Phase 1 的认知，生成 3-5 个假设。

### 证据优先级（从高到低）

1. fault_address + PC → 精确定位崩溃指令
2. 寄存器值 → 参数/指针状态（r0=0x0 强烈暗示 NULL 解引用）
3. 局部变量 → 函数内部数据状态
4. backtrace → 调用路径中的异常模式
5. 执行日志 → 时序和业务上下文
6. 栈使用率 → 是否接近溢出

### 嵌入式 Crash 常见 Pattern 检查清单

- [ ] **NULL 指针解引用**：r0-r3 中有 0x0，PC 处有 load/store 指令
- [ ] **栈溢出**：stack_used / stack_size > 90%，或 SP 超出栈边界
- [ ] **Use-after-free**：指针值指向已释放的堆区域
- [ ] **数组/缓冲区越界**：访问地址超出合法内存范围
- [ ] **未对齐访问**：fault_address 非 4 字节对齐（UNALIGNED fault）
- [ ] **竞态条件**：日志显示多任务交叉操作共享资源，无锁保护
- [ ] **断言失败**：日志中有 ASSERT 或 PANIC 关键字
- [ ] **Watchdog 超时**：日志中有 watchdog reset 信息
- [ ] **除零错误**：UFSR 的 DIVBYZERO 位置位
- [ ] **非法指令**：UFSR 的 UNDEFINSTR 位置位
- [ ] **硬件故障**：Bus Fault 指向外设地址空间

### 每个假设的输出格式

| 字段 | 内容 |
|------|------|
| 假设 | 一句话描述 |
| 置信度 | high / medium / low |
| 支持证据 | 从 crash 数据中引用的具体值 |
| 反对证据 | 如果有 |
| 验证方法 | 需要检查什么来确认/排除 |

## Phase 3: 证据验证与根因收敛

对每个假设逐一验证：

1. 检查寄存器值是否支持假设
2. 检查源码中对应位置的逻辑是否存在假设描述的缺陷
3. 检查日志中的时序是否吻合
4. 如果 crash_report.json 中有局部变量，检查数据状态

验证后：
- 标记每个假设为 ✓ 确认 / ✗ 排除 / ? 无法确定
- 收敛到 1-2 个最可能的根因
- 输出完整推理链（从证据到结论）

## Phase 4: 生成修复 Patch

### 防御性修复（必须生成）

在崩溃点添加安全防护：
- 参数校验 / NULL 检查
- 错误日志（使用 syslog 或 _err / _warn 宏）
- 安全返回路径（返回错误码而非继续执行）

### 根因修复（如果根因明确）

修复导致异常状态的源头代码：
- 遵循 NuttX 代码规范（nxstyle）
- 不引入新的全局变量
- 不增加大的栈分配（嵌入式栈空间有限）
- 注意中断安全（如果涉及 ISR 上下文）

### 输出

- 生成 .crash-analysis/fix.patch（git diff 格式）
- 每个修改块附带注释说明修改原因

## Phase 5: 编译验证

1. 执行项目构建命令
2. 如果编译失败，分析错误并修正 patch
3. 最多重试 3 次
4. 记录编译结果

## 最终输出

生成 .crash-analysis/root_cause_report.md，包含：

### 报告结构

1. **崩溃概要**（一段话总结）
2. **Crash 数据摘要**（关键寄存器、backtrace 顶部 3 帧）
3. **假设与验证**（每个假设的验证过程和结论）
4. **根因分析**（确认的根因 + 完整推理链）
5. **修复方案**
   - 防御性修复：做了什么、为什么
   - 根因修复：做了什么、为什么
6. **Patch 文件**：.crash-analysis/fix.patch
7. **编译验证结果**
8. **风险评估**（修改影响范围、是否需要额外测试）
9. **建议**（是否需要增加栈大小、是否需要代码审查等）
```

---

## 模块 C：集成与工作流

### 端到端使用流程

#### 步骤 1：准备 crash 数据

```bash
# 将 coredump、ELF、日志放到工作目录
mkdir -p .crash-analysis
cp /path/to/core.dump .crash-analysis/
cp /path/to/nuttx.elf .crash-analysis/
cp /path/to/crash_log.txt .crash-analysis/
```

#### 步骤 2：运行 crash-extractor

```bash
arm-none-eabi-gdb -x scripts/crash_extractor.py \
    -ex "set confirm off" \
    -ex "quit" \
    .crash-analysis/nuttx.elf \
    -core .crash-analysis/core.dump
```

输出：
- `.crash-analysis/crash_report.json`
- `.crash-analysis/source_context/*.c`

#### 步骤 3：在 Kiro 中触发分析

打开项目，对 Agent 说：

> 分析 .crash-analysis 中的 crash，按照 crash-debug skill 执行

Agent 自动：
1. 读取 crash_report.json + crash_log.txt + source_context/
2. 生成假设 → 验证 → 收敛根因
3. 生成 fix.patch
4. 编译验证
5. 输出 root_cause_report.md

#### 步骤 4：人工审查

- 查看 root_cause_report.md 确认根因分析是否合理
- 查看 fix.patch 确认修复是否正确
- 应用 patch：`git apply .crash-analysis/fix.patch`

---

## 迭代路线图

| 阶段 | 内容 | 依赖 |
|------|------|------|
| MVP（当前） | GDB 提取 + AI 分析 + Patch 生成 + 编译验证 | 无 |
| V1.1 | MCP GDB Server，AI 可交互式查询 coredump | MVP 完成 |
| V1.2 | CI 自动出包 + 自动化测试验证 | V1.1 + CI 对接 |
| V1.3 | 知识库沉淀 + 历史 pattern 匹配 | V1.2 |
| V2.0 | 全自动闭环（crash → 修复 → 验证 → 合入） | V1.3 |

---

## 参考资料

- [设计方案](./2026-02-25-embedded-crash-ai-debug-design.md)
- [embedded-debugger-mcp](https://github.com/adancurusul/embedded-debugger-mcp) — 嵌入式 MCP 调试服务器
- [mcp_server_gdb](https://github.com/pansila/mcp_server_gdb) — GDB MCP Server
- [signal-slot/mcp-gdb](https://www.npmjs.com/package/mcp-gdb) — GDB MCP（支持 coredump）
- [CrashDebug](https://github.com/adamgreen/CrashDebug) — Cortex-M 事后调试
- [systematic-debugging](https://playbooks.com/skills/madappgang/claude-code/systematic-debugging) — 调试方法论
