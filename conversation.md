# 修复笔画数相似度计算中的除零问题

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-43

---

**User**

BihuashuSimilar.similar()  中计算  Math.max(numberOne, numberTwo)  作为分母，当两个汉字的笔画数均为 0 时（数据异常），分母为 0 导致返回  NaN ，进而污染  HanziSimilar.similar()  的总分计算。请修复除零问题并增加数据合法性校验。

**Assistant**

我来帮你修复这个除零问题。首先让我找到相关的代码文件。

让我再看看其他相似度类的实现，了解数据校验的模式：



现在我清楚问题了。让我创建任务计划并进行修复：



现在修复 `BihuashuSimilar.java` 中的除零问题：





让我检查其他 Similar 类是否有类似的除零风险：






检查发现 `ChaiziSimilar.java` 也有类似的除零风险（第52-53行），因为 `getNumber()` 只检查 `null`，如果笔画数为 0 也会导致除零。让我一并修复：







现在运行测试验证修复效果：








所有测试通过。让我完成任务记录：








修复已完成，所有测试通过。以下是修复详情：

## 修复内容

### 1. [BihuashuSimilar.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-43/src/main/java/com/github/houbb/nlp/hanzi/similar/support/similar/BihuashuSimilar.java#L14-L25)

**问题**：当两个汉字的笔画数均为 0 时，`Math.max(numberOne, numberTwo)` 返回 0，导致除零返回 `NaN`，进而污染 `HanziSimilar.similar()` 的总分计算。

**修复**：在 `if` 条件中增加 `numberOne > 0 && numberTwo > 0` 的合法性校验，确保分母不为 0。笔画数为 0 或负数时视为数据异常，直接返回 0（与数据不存在时的行为一致）。

### 2. [ChaiziSimilar.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-43/src/main/java/com/github/houbb/nlp/hanzi/similar/support/similar/ChaiziSimilar.java#L82-L91)

**问题**：`getNumber()` 方法只检查 `null`，如果笔画数为 0，第 52-53 行的除法也会产生除零风险。

**修复**：将条件从 `number == null` 改为 `number == null || number <= 0`，笔画数异常时返回默认值 1。

## 修复思路

- **防御性编程**：对输入数据进行合法性校验，确保计算前分母不为 0
- **保持语义一致**：数据异常时的返回值与数据不存在时保持一致（`BihuashuSimilar` 返回 0，`ChaiziSimilar` 返回默认 1）
- **最小改动原则**：仅增加校验条件，不改变原有正常流程的计算逻辑

---

