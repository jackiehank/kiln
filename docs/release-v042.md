# issue: release-v042 — 发布 v0.4.2：`--target` / `--only` 的文案纠正

## 背景

- v0.4.1 于 2026-11-13 发布；此后唯一的代码变更来自 `target-vs-only`（ask `e24b9a7` / apply `fe93274`）：
  帮助与文档把 `--target` 标注成「声明，不限制提交范围」，把 `--only` / `--force` 从 footer 搬进 flag 表，
  target 校验失败的报错补上 `commit --only` 的指路。
- 代码只落在 `internal/cli/help.go`、`internal/cli/load.go`、`internal/i18n/catalog.go` 与 golden 文本；
  命令面、flag 集合、输出格式、缓存格式都没变（只有 `-h` 与一条错误信息的措辞变了）。按 semver 是 **patch**：v0.4.2。
- 升级不需要 `kiln cache clear`。

## 要做的

1. 两份 README 的版本示例 4 处 → `v0.4.2`（`README.md:72/86`、`README.en.md:70/84`）。
2. 打 tag `v0.4.2`，push 提交与 tag；release workflow 会构建五个平台并挂 release。

## 非目标

- 不改代码、不写 CHANGELOG（release notes 由 workflow 从提交生成）。
- 不更新实测段数字（本次没有性能相关改动）。

## 验收

- 两份 README 的版本示例都是 `v0.4.2`。
- `go test ./...` 全过；`kiln check` 退出 0。
- tag `v0.4.2` 指向 release 提交，GitHub Actions 的 release 任务产出五个二进制与 `checksums.txt`。

## apply（2026-12-13）：版本示例与发布

- 两份 README 的版本示例 4 处 → `v0.4.2`（`README.md:72/86`、`README.en.md:70/84`）。
- 验证：`go test ./...` 全过、`go vet` 干净、`kiln check` 退出 0（只改文档）。
- tag `v0.4.2` 打在本次 apply 提交上，push 后由 release workflow 构建五平台产物。
