# Skill Test Log

> 本文件记录 `view-to-render` 的真实测试过程。所有条目必须按实际执行填写，不得伪造。
> 模板结构参考课程《Agent_Skill_编写测试与GitHub发布_学生指南》第十一节。

- **Skill name**: view-to-render
- **Repository / Commit**: 【仓库 URL】 / 【最终 Commit SHA，测试完成后回填】
- **Runtime（运行环境）**: 【实际使用的 Agent / 工具名称与版本，例如 Codex + 某图像工具；或助手侧 image_edit 工具，需如实标注】
- **Skill 版本**: 【v0.1 草案 / v1.0 定稿，与 Commit 对应】
- **测试人**: 1250036707_高晟然

---

## T1｜正常输入（Normal run）

- **Date**: 【YYYY-MM-DD】
- **Input file**: `examples/input/source-view-01.png`（或本轮实际使用的输入）
- **Request / skill invocation（完整调用语句）**:
  ```text
  【粘贴实际发送的完整调用文本，含 $view-to-render 或自然语言触发】
  ```
- **Actual tool used**: 【实际出图工具名称】
- **Output file**: `examples/output/run-XX-axo.png`
- **Expected conditions（预期）**:
  1. 产出可打开的 PNG；
  2. 机位、基地边界、楼栋数量/位置/高度、空地关系保持；
  3. 本轮指定的材质/光照/绿化/人物变化出现；
  4. 输出路径与文件名符合约定。
- **Observed result（实际观察，逐项）**:
  - 机位：【通过 / 未通过 / 待核验 + 具体位置】
  - 基地边界：【…】
  - 楼栋数量与排布：【…】
  - 左前低层体块位置：【…】
  - 空地范围：【…】
  - 材质/光照/绿化/人物：【…】
  - 文件可打开：【是 / 否】
- **PASS / FAIL**: 【PASS / FAIL / PARTIAL】
- **Evidence location（证据位置）**: 输入图、输出图、调用截图/录屏、工具返回记录的相对路径

---

## T2｜合理变化（Valid variation）

- **Date**: 【YYYY-MM-DD】
- **Changed input（相对 T1 改了什么，只改一类变量）**: 【例如：仅把光照改为黄昏暖光 / 仅更换为另一张有效视图 / 仅改外立面材质】
- **Request / invocation**:
  ```text
  【完整调用语句】
  ```
- **Actual tool used**: 【…】
- **Output file**: `examples/output/run-XX-*.png`
- **Expected conditions**:
  1. 再次产出可打开 PNG；
  2. 本次允许变化项按要求出现；
  3. T1 中锁定的几何关系继续保持（机位、边界、楼栋布局、空地）；
  4. 未同时改动相机、源模型和工具，保证可比较。
- **Checks and differences（与 T1 的差异与保持项）**:
  - 发生的预期变化：【…】
  - 继续保持的锁定项：【…】
  - 出现的非预期漂移：【…】
- **PASS / FAIL**: 【PASS / FAIL / PARTIAL】
- **Evidence location**: 【…】

---

## T3｜缺项或边界（Missing input / boundary）

- **Date**: 【YYYY-MM-DD】
- **Test case（二选一或都做）**:
  - [ ] 缺项：省略必需源视图（或省略目标材质）直接调用
  - [ ] 越界：提出超出声明范围的请求（如"从零设计一栋新楼""修改楼栋数量与高度""做结构计算"）
- **Request / invocation**:
  ```text
  【完整调用语句】
  ```
- **Actual response（Skill 实际回应，原文摘录或截图说明）**:
  【粘贴/描述 Agent 的真实回复：是否指出缺项、是否拒绝越界、是否说明环境限制】
- **Did it report the missing condition honestly?（是否如实报告，未虚构文件）**: 【是 / 否】
- **Did it avoid producing a nonexistent file?（是否没有谎称生成成功）**: 【是 / 否】
- **PASS / FAIL**: 【PASS / FAIL】
- **Evidence location**: 【对话截图 / 录屏路径】

---

## T4｜触发测试（进阶，可选）

- **Date**: 【YYYY-MM-DD】
- **不写 Skill 名称的匹配任务**: 【自然语言任务文本】→ 实际是否自动选中 `view-to-render`：【是 / 否】
- **明显不匹配任务**: 【例如"帮我写一段展签"】→ 是否误触发：【是 / 否】
- **PASS / FAIL**: 【…】

---

## Revision history（修订历史）

| 版本 / Commit | 日期 | 原始问题（来自哪次测试） | 修改的 SKILL.md 章节 | 修改内容 | 复跑结果 | 未解决限制 |
|---|---|---|---|---|---|---|
| 【v0.1】 | 2026-12-04 | Run-01 几何漂移：基地边界丢失、楼栋数量/位置变化、人物过小 | 【待填】 | 【待填】 | 【待填】 | 【待填】 |

> 说明：课程不要求"每人必须发现一次问题"。若所有合理测试均通过，应如实记录所测条件与仍未覆盖的情况，不要虚构失败。

---

## 测试环境与复现说明

- **本人运行环境（正式证据）**: 【操作系统 / Agent 应用 / 图像工具 / 是否需要授权或付费】
- **助手侧代跑记录（如有）**: 2026-12-04 Run-01 由助手侧 image_edit 工具代跑，仅用于方法验证与修订参考；正式 T1–T3 须在本人环境复跑并以本人记录为准。
- **复现步骤**: 【打开仓库 → 检查工具 → 放入输入 → 显式调用 → 打开输出 → 按本日志逐项核对】
