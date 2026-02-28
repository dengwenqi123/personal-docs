# 嵌入式 Crash AI 自动调试闭环 — 设计方案

## 背景

NuttX/Vela 嵌入式系统在运行过程中发生 crash 时会生成 coredump 文件。当前已有自动化脚本能提取 backtrace 和寄存器信息，但根因分析和修复仍依赖人工。

本方案目标：构建从 crash 到修复的全自动闭环，借鉴 Cursor Debug Mode 的假设驱动法、systematic-debugging 的四阶段法、mcp-windbg 的 MCP 桥接思路。

## 系统架构

```
Crash → 阶段1:结构化采集 → 阶段2:AI假设+验证 → 阶段3:生成Patch
                                    ↑                      ↓
                                    |              阶段4:CI构建+测试验证
                                    |                      ↓
                                    +---- 失败时回溯 ←── 阶段5:知识沉淀
```

## 阶段 1：Crash 数据采集与结构化

### 目标

将 GDB 文本输出转为机器可读的结构化 JSON，作为 AI 分析的输入。

### 输出格式

```json
{
  "crash_type": "hard_fault",
  "fault_address": "0x08012345",
  "registers": {
    "r0": "0x00000000",
    "pc": "0x08012344",
    "lr": "0x08011abc",
    "sp": "0x20003f00"
  },
  "backtrace": [
    {
      "frame": 0,
      "addr": "0x08012344",
      "func": "audio_process_frame",
      "file": "audio/process.c",
      "line": 142
    },
    {
      "frame": 1,
      "addr": "0x08011abc",
      "func": "stream_callback",
      "file": "audio/stream.c",
      "line": 87
    }
  ],
  "task_info": {
    "name": "audio_task",
    "pid": 3,
    "stack_used": 3840,
    "stack_size": 4096
  },
  "memory_regions": [],
  "build_info": {
    "commit": "abc1234",
    "branch": "main",
    "elf_path": "/build/nuttx.elf"
  }
}
```

### 实现要点

- 扩展现有 GDB 自动化脚本，输出 JSON 而非纯文本
- 自动识别 crash 类型：Hard Fault、Bus Fault、Usage Fault、Stack Overflow、Watchdog Reset 等
- 提取 NuttX 任务信息（`info threads`、任务栈使用率）
- 记录构建信息（git commit、分支、ELF 路径），确保源码与 coredump 版本对应

---

## 阶段 2：AI 假设生成与根因分析

### 目标

借鉴 Cursor Debug Mode 的核心方法——不直接修复，先生成多个假设，再用证据验证。

### 流程

1. 将阶段 1 的结构化 crash 数据 + backtrace 涉及的源码文件一起输入 LLM
2. LLM 生成 3-5 个假设（hypotheses），每个包含：
   - 假设描述
   - 置信度（high / medium / low）
   - 需要验证的证据（GDB 命令或内存检查）
3. 自动验证：通过 GDB 命令自动提取验证所需的内存/变量值
4. 根据验证结果，收敛到最可能的根因

### 示例

```
Crash Data + Source Code
        ↓
   LLM 生成假设
   ├── H1: NULL 指针解引用 (high) → 验证: 检查 r0=0x0 ✓ 确认
   ├── H2: 栈溢出 (medium) → 验证: stack_used/stack_size=94% → 接近但未溢出 ✗
   └── H3: 竞态条件 (low) → 验证: 需要多次复现数据 → 暂无法验证
        ↓
   根因确认: H1 - NULL 指针解引用
```

### 关键设计

- **MCP 桥接 GDB**：参考 mcp-windbg 的思路，构建 MCP Server 封装 arm-none-eabi-gdb，让 AI 能直接执行 GDB 命令获取证据
- **源码上下文窗口**：自动提取 backtrace 中每个函数的源码（前后 50 行），作为 LLM 上下文
- **历史知识匹配**：优先匹配阶段 5 沉淀的历史 crash pattern，加速分析

---

## 阶段 3：自动生成 Patch

### 目标

根据确认的根因，自动生成修复代码。

### 修复策略（双层）

| 层级 | 目的 | 示例 |
|------|------|------|
| 防御性修复（快速） | 防止 crash，不一定修根因 | 加 NULL 检查 + 错误日志 |
| 根因修复（彻底） | 修复导致异常状态的源头逻辑 | 注销 callback 再释放资源 |

### 流程

```
确认根因: stream_callback 在 stream 关闭后仍被调用
        ↓
   生成两层 patch:
   ├── 防御性: audio_process_frame() 加 NULL 检查 + 错误日志
   └── 根因: stream_close() 中注销 callback 再释放资源
        ↓
   静态验证:
   ├── 编译: ✓ pass
   ├── nxstyle: ✓ pass
   └── AI 代码审查: ✓ 无明显副作用
```

### 输出格式

- 标准 git diff 格式的 patch 文件
- 每个 patch 附带修改说明和影响范围分析

---

## 阶段 4：自动验证

### 目标

利用 CI/CD 系统形成验证闭环。

### 流程

```
Patch 生成
    ↓
CI 构建固件 → 构建失败 → 回到阶段 3 修正 patch
    ↓ 构建成功
刷入测试设备 / 柯基出包
    ↓
运行复现用例
    ├── crash 消失 + 回归通过 → ✅ 修复成功，进入阶段 5
    ├── crash 消失 + 回归失败 → ⚠️ 有副作用，调整 patch
    └── crash 仍存在 → ❌ 回到阶段 2，带新数据重新分析
```

### 迭代控制

- 最大迭代次数：3 次（超过 3 次未修复则升级为人工介入）
- 每次迭代携带前次分析结果，避免重复假设
- 记录每次迭代的 patch 和验证结果，供人工审查

---

## 阶段 5：知识沉淀

### 目标

每次成功修复后，自动生成结构化的 crash 知识条目，反哺后续分析。

### 知识条目格式

```json
{
  "crash_pattern": "NULL pointer in callback after resource release",
  "symptoms": ["hard_fault", "r0=0x0", "backtrace contains *_callback"],
  "root_cause": "callback not unregistered before resource free",
  "fix_pattern": "unregister callback before free, add NULL guard",
  "related_files": ["audio/stream.c", "audio/process.c"],
  "frequency": 3,
  "similar_cases": ["case-001", "case-007"]
}
```

### 应用方式

- 阶段 2 假设生成时，优先匹配历史 crash pattern
- 相似度高的历史案例直接作为候选假设，提高分析速度
- 定期统计高频 crash pattern，推动系统性代码改进

---

## 技术实现架构

### 核心组件

| 组件 | 职责 | 技术选型 |
|------|------|----------|
| Crash Collector | 从 coredump 提取结构化数据 | Python + arm-none-eabi-gdb 脚本 |
| GDB MCP Server | 封装 GDB 为 MCP 接口，供 AI 调用 | MCP Server（参考 mcp-windbg） |
| AI Analyzer | 假设生成、根因分析、patch 生成 | LLM Agent（Claude/GPT） |
| CI Bridge | 对接构建系统，自动出包验证 | 柯基 API + 自动化测试框架 |
| Knowledge Base | 存储历史 crash 知识 | JSON/SQLite + 向量检索 |

### 数据流

```
设备 crash
    ↓
coredump 文件上传
    ↓
Crash Collector (GDB 脚本)
    ↓ 结构化 JSON
AI Analyzer (LLM Agent)
    ↓↑ GDB MCP Server (按需查询更多信息)
    ↓ 假设 + 根因 + patch
CI Bridge
    ↓ 构建 + 刷机 + 测试
验证结果
    ↓
Knowledge Base (沉淀)
```

---

## 参考资料

- [Cursor Debug Mode](https://cursor.com/blog/debug-mode) — 假设驱动 + 运行时日志验证
- [systematic-debugging (madappgang)](https://playbooks.com/skills/madappgang/claude-code/systematic-debugging) — 四阶段调试法
- [systematic-debugging (ntaksh42)](https://playbooks.com/skills/ntaksh42/agents/systematic-debugging) — 根因优先原则
- [CrashDebug](https://github.com/adamgreen/CrashDebug) — Cortex-M 事后调试工具
- [mcp-windbg](https://github.com/NadavLor/windbg-ext-mcp) — MCP 桥接调试器的参考实现
- [GitHub Copilot Debug Agent](https://nikiforovall.blog/github-copilot-rules/customizations/agents/debug) — 四阶段 debug agent 设计
