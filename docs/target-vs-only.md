# issue: target-vs-only — `--target` 被读成 `--only`：一次静默的提交范围误解

- **domain**：cli
- **关联**：relates-to `target-honesty`, `commit-scope`, `help-relation-flags`, `agent-ux-review`

## 0. 一句话

`--target` 是**声明**（写 `target:` trailer），`--only` 是**范围**（决定哪些文件进提交）。二者在实现上早已分开，但帮助里一个说「涉及的文件（必须在本次改动里）」、一个只出现在底部脚注，读起来像同一件事的两种叫法。agent 按 `--only` 的直觉用 `--target`，提交不会缩小，也不会报错——**误解是静默的**。

## 1. 事实

`internal/cli/write.go`：

| flag | 读取 | 去向 |
| --- | --- | --- |
| `--target` | `f.get("target")` | `trailer.Fields.Target` → 提交信息里的 `target:` 行 |
| `--only` | `f.list("only")` | `recordAction(backend, msg, paths)` → 后端只提交这些路径 |

两者的唯一交叉是写侧护栏：`reportMissingTargets`（`load.go`）要求每个 target 落在**本次提交的文件集**里；给了 `--only` 时该文件集就是 `--only` 的路径。

## 2. 实测：误解不产生任何信号

临时 git 仓，改动 `a.go` 与 `b.go`：

```
$ kiln commit demo conclude --title t --target a.go
将提交 2 个文件: a.go, b.go
已提交 c87e890 · conclude · demo      exit 0
```

提交里有两个文件，trailer 只声明一个。因为 `target:` 是提交文件集的**子集**，`check` 与 target-honesty 都会认为声明属实——没有任何一层会提醒调用方「你以为只提交了 a.go」。反过来（target 指向没改的文件）才会报错，而那正是唯一会让人回看帮助的时机。

## 3. 为什么文案把人推向 `--only`

1. `--target` 的 gloss「涉及的文件（必须在本次改动里）」读起来就是「按这个文件集提交」。
2. `--only` 不在 do/commit 的 flag 表里，只在 footer 一行「commit 额外 flag」；`do -h` 里根本没有。
3. 两条错误信息近乎同构（「以下 target 没有改动可记录」/「以下路径没有改动可记录」），像同一机制的两个名字。
4. README 的「五分钟上手」里 `--target` 出现在示例中，而区别说明在很远的引用块里。

## 4. 处置（本轮）

- `--target` gloss 改为「声明涉及的文件（只写 trailer，不限制提交范围）」。
- 新增「提交内容（仅 commit）」分组，把 `--only`、`--force` 从 footer 搬进 flag 表，与元数据相邻；footer 的重复行删除。
- target 校验失败时补一句指路：`（--target 只是声明，不限制提交范围；要只提交部分文件用 commit --only）`。
- README 中英同步：引用块与 trailer 表都写明「只是声明，不限制提交范围」。
- 测试：`TestWriteRefusesTargetsOutsideTheChange` 断言新文案，并要求拒绝信息必须出现 `--only`，防止将来把这句指路删掉；golden help 重录。

## 5. 未做

- `do -h` 仍会显示这组「仅 commit」的 flag。它明确标注了归属，且与 `do` 拒收 `--only` 的报错互相印证，因此保留。
- 没有把 `--target` 改成列表型（仍是单个值、逗号分隔的声明）。值形状问题归 `help-relation-flags` 的记录，不在本轮扩大范围。
