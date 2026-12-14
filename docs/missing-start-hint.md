# issue: missing-start-hint — 没有起点动作时提交其他动作要报出提示

- **domain**：cli
- **关联**：relates-to `issue-uniqueness`

## 背景

`issue-uniqueness` 在写侧加了一层起点动作护栏 `refuseDuplicateStart`：对**已有起点动作**的 issue 再 `ask` 会被拒绝。但它只挡「第二次 `ask`」，没挡反方向——

一条 issue 如果**还没有任何起点动作**，先提交 `collect` / `test` / `hypothesize` 等其他动作时，`kiln commit` **静默放行**：

```
$ kiln commit some-issue collect --title "先记一笔"
...
已提交 abc1234 · collect · some-issue
```

结果是历史里先出现一条没有 `ask` 的 issue：`kiln check` 事后报 `start-action`（`✗ some-issue 缺少起点动作 ask`），`kiln status` 里它也是「进行中但没开题」的悬空状态。`issue-uniqueness` 的 hypothesize 还把「先 `collect` 再补 `ask`」当作修复路径保留——补 `ask` 仍然放行，但**先记一笔时没有任何信号**提醒用户「这条 issue 还没开题」。

用户要求：**没有第一个动作时，提交其他动作就报出提示**——在写侧当场告知，而不是等到 `check` 才看见。

## 要回答的问题

1. **提示还是拒绝**？用户原话是「报出提示」：倾向只提示、不拦（沿用 `worktree-hint` 的「提示只进 stderr、exit code 不变」），还是像 `refuseDuplicateStart` 一样直接拒绝？
2. **提示措辞与配方**：应指出缺失的起点动作名（`e.actions.Start()`，词表可配），并给出可复制的修复命令，如 `kiln commit <issue> ask --title …`；是否同时提示「若这是笔误/新 issue，先 `ask`」？
3. **作用范围**：所有非起点动作都提示？还是只提示「该 issue 第一次出现、尚无起点」的那一次（避免后续每个动作都刷屏）？
4. **修复路径保持不变**：对没有起点动作的 issue 补 `ask` 仍必须放行（那是修复，不是新建）。
5. **`kiln do` 是否也提示**：`do` 只打印、不落库，提示是进 stderr 还是只放 `commit`（`do` 不打开仓库，需 best-effort，无仓库时静默跳过）。
6. **读侧不重复**：`check` 的 `start-action` 保持现状（事后判定），提示是写侧的时机前移，不替代 `check`。

## 非目标

- 不改动作词表与 `start` / `terminal` 的配置语义；
- 不改变 `check` / `status` 的判定；
- 不放宽 `refuseDuplicateStart`（已有起点再 `ask` 仍拒绝）。

## apply：拒绝并给出建议做法（用户裁定）

用户裁定：**拒绝，并给出建议做法**。落地：

- **写侧拒绝**：`do` / `commit` 遇到**还没有起点动作**的 issue（尚未出现的新 issue，或已有动作但缺 `ask` 的孤儿 issue）提交非起点动作，直接 **exit 1**，stdout 不输出消息；拒绝语指明缺失的起点动作名（取 `e.actions.Start()`，词表可配）与当前动作/已有动作数。
- **给出配方**：stderr 第二行固定给出可复制的开题命令 `kiln commit <issue> <start> --title <文本>`。
- **所有非起点动作都拒绝**：不是只提示第一次；补 `ask` 仍放行（修复路径不变，`refuseDuplicateStart` 的原语义保留）。
- **`do` 同样拒绝**：与 `refuseDuplicateStart` 共用 `findIssue` 的 best-effort 读史——仓外读不到历史时静默跳过，不阻断只打印的 `do`；走缓存命中路径，不新增冷读。
- **读侧不变**：`check` 的 `start-action`、`status` 以及历史里起点不在第一位的旧提交照旧（存在性判定）。
- 测试：新 issue 拒非起点、孤儿 issue 拒非起点（补 `ask` 仍放行），并修正依赖"无史提交非起点"的写侧单测使其显式带起点或位于仓外。
