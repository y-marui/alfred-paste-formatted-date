---
description: "このワークフローでの Configuration Builder の使い方（変数名の規約、Go の os.Getenv での読み方とチェックボックスの値、現在は変数を宣言していないこと）を扱う。設定項目を追加するときに読む。型ごとの config キーや XML 例は docs/alfred-workflow-notes/ にある。"
---
# Configuration Builder — This Project

For the general Alfred Configuration Builder mechanism (the entry structure, every
widget type and its `config` keys, XML examples), see the cross-project reference:

- [`alfred-workflow-notes/configuration-builder.md`](alfred-workflow-notes/configuration-builder.md)
  — entry structure, how variables reach scripts, `textfield` / `textarea` / `checkbox`
- [`alfred-workflow-notes/configuration-builder-selection-widgets.md`](alfred-workflow-notes/configuration-builder-selection-widgets.md)
  — `popupbutton` / `filepicker` / `slider`

This file covers only what is specific to this project (a Go binary).

## Naming

Variable names should use **lowercase with underscores** (e.g. `cache_ttl`).

## Reading variables in Go

Alfred sets each `variable` as an environment variable before running the script.
Read it via `os.Getenv("variable_name")`, with an explicit fallback since the variable
may be unset before the user first opens Alfred Preferences:

```go
value := os.Getenv("my_variable")
if value == "" {
	value = "fallback"
}
```

Checkbox values are `"1"` (checked) or `""` empty string (unchecked) — not `"true"`/`"false"`.

```go
enabled := os.Getenv("my_flag") == "1"
```

In shell, test with `[ "${verbose:-0}" = "1" ]`. A slider's value is passed as an
integer string: `os.Getenv("result_count")` returns `"5"`.

## This project's configuration

This workflow currently declares **no** Configuration Builder variables — the Python
predecessor's `use_uv` (interpreter selection) and `log_level` (file logging verbosity)
settings had no equivalent need once the workflow shipped as a compiled Go binary (see
`docs/architecture.md`). The type reference above exists for when a real setting is
added in the future.

## References

- [Alfred docs — Workflow Configuration](https://www.alfredapp.com/help/workflows/advanced/variables/#user-configuration)
