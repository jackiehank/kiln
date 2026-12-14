# issue: release-v043 — 发布 v0.4.3：无起点动作时拒绝其他动作

## 背景

- v0.4.2 于 2026-12-13 发布；此后唯一的变更来自 `missing-start-hint`（ask `21a62cf` / apply `28c8708`）：
  对**还没有起点动作**的 issue（新 issue，或已有动作但缺 `ask` 的孤儿 issue）提交非起点动作时，
  `kiln do` / `kiln commit` 不再静默放行，而是拒绝（exit 1）并提示缺失的起点动作名与
  `kiln commit <issue> <start> --title <文本>` 配方；补 `ask` 的修复路径不变。
- 代码落在 `internal/cli/write.go`（`refuseMissingStart`，`findIssue` 区分“未找到”与“读不到历史”）、
  `internal/i18n/catalog.go`（中英提示）与测试；命令面、flag 集合、输出格式、缓存格式都没变。
  按 semver 是 **patch**：v0.4.3。
- 升级不需要 `kiln cache clear`。

## 要做的

1. 两份 README 的版本示例 4 处 → `v0.4.3`（`README.md:72/86`、`README.en.md:70/84`）。
2. 打 tag `v0.4.3`，push 提交与 tag；release workflow 会构建五个平台并挂 release。
3. 更新本机 `/home/jackie/.local/bin/kiln` 到 v0.4.3。

## 非目标

- 不改代码、不写 CHANGELOG（release notes 由 workflow 从提交生成）。
- 不更新实测段数字（本次没有性能相关改动）。
- 不批量改历史文档里的版本号。

## 验收

- 两份 README 的版本示例都是 `v0.4.3`。
- `go test ./...` 全过；`kiln check` 退出 0。
- tag `v0.4.3` 指向 release 提交，push 后 GitHub Actions 的 release 任务产出五个二进制与 `checksums.txt`。
- 本机 `kiln --version` 显示 `v0.4.3`，且该二进制会拒绝无起点动作。

## apply（2026-12-14）：版本示例与发布

- 两份 README 的版本示例 4 处 → `v0.4.3`（`README.md:72/86`、`README.en.md:70/84`）。
- 验证：`go test ./...` 全过、`go vet` 干净、`kiln check` 退出 0（只改文档与文案对齐）。
- tag `v0.4.3` 打在本次 apply 提交上，push 提交与 tag；release workflow 构建五平台产物。
- 本机用 `go install github.com/jackiehank/kiln/cmd/kiln@v0.4.3` 更新 `~/.local/bin/kiln`。
