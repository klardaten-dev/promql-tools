# Changelog

## 1.0.4
- Updated to **Prometheus 3.17**:
  - New bitwise operators `bitand`, `bitor`, `bitxor` (e.g. `(node_timex_status bitand 64) != 0`): parsed with the same
    precedence as `*`, checked like other arithmetic operators, documented (Ctrl+Q). A hint notes that they need 3.17+.
  - Unquoted names with dots or Unicode letters (`sum by (k8s.pod.name) (http.server.duration_count)`,
    `{service.name="x"}`) no longer show false errors. A hint notes that older versions need them quoted
    (`{"k8s.pod.name"}`) or, in 3.16, `--enable-feature=promql-unquoted-utf8-names`.
  - `info(v, {})` is an error, as in Prometheus 3.17 (write `info(v)` to add all data labels).
- Formatter follows the Prometheus 3.17 printer: dotted/Unicode metric names print as `{__name__="..."}`, a signed base
  of `^` is put in parentheses (`(+Inf) ^ 2`), durations are rounded to whole milliseconds (`(1s1ms)`).
- Function docs refreshed from the 3.17 documentation (`info`, `max_of`, `min_of`).
- Checked against the Prometheus 3.17 parser and formatter on 4,796 expressions (Prometheus' own tests and rule files of
  kube-prometheus, Thanos, Mimir, awesome-prometheus-alerts): same valid/invalid verdict for all of them, identical
  formatting for every expression the formatter supports.

## 1.0.3
- Updated to **Prometheus 3.16**: the new experimental `integral()` function is known (completion, docs, checks).
  Duration expressions (`x[5m + 1m]`, `offset (1h * 2)`) and the `anchored`/`smoothed` modifiers are stable since 3.16,
  so they are now reported as a hint that older versions need a feature flag, no longer as "experimental".
- Rule files: YAML anchors, aliases and merge keys (`expr: &expr ...`, `expr: *expr`, `- <<: *rule`) no longer give
  false errors ("Field 'expr' must not be empty", "Unknown rule field '<<'"); Prometheus supports them.
- Recording rule names that Prometheus 3 accepts (UTF-8 names, e.g. `my-metric`) are a weak warning instead of a warning.
- Duration arithmetic: division or modulo by zero (`x[5m / 0]`) and durations beyond Prometheus' range are errors, as
  in Prometheus.
- Tested on 286 real rule files (awesome-prometheus-alerts, Mimir, Loki, Tempo, OpenShift, kube-prometheus, Ceph, Rook,
  node_exporter, Thanos, Prometheus) plus Prometheus' own test suite: the plugin agrees with the Prometheus 3.16 parser
  on all 5,328 expressions.

## 1.0.2
- **Reformat Code** (Ctrl+Alt+L) in `.promql` files formats every expression like `promtool promql format`. Comments and
  blank lines between expressions stay; expressions with syntax errors or comments inside are left alone.
- New intention **Format all expressions in this file** (Alt+Enter inside any `expr:` of a rule file): formats every
  expression in one step. Checked on 180 rule files (kube-prometheus, Thanos, Prometheus, awesome-prometheus-alerts):
  identical to formatting each expression on its own, YAML still loads, and the Prometheus parser sees the same queries.
- Fix: *Format expression* is no longer offered when a YAML `expr:` block also holds `#` comment lines, which it would
  have dropped.

## 1.0.1
- New intention **Format expression (promtool promql format)** (Alt+Enter): rewrites the expression exactly as
  `promtool promql format` / Prometheus' prettifier does: lines over 100 characters are split with two-space
  indentation, and the expression is written in Prometheus' normalized form (`sum(x) by (job)` → `sum by (job) (x)`,
  `[90s]` → `[1m30s]`, sorted label matchers, double-quoted strings). In rule files the `expr:` value is rewritten in
  place: a multi-line result becomes a `|` block scalar, a single-line result keeps its quoting style. Not offered for
  expressions that contain comments, because promtool drops them.

## 1.0.0
First release: PromQL highlighting, Prometheus-compatible error checking with quick fixes, 7 PromQL inspections, rule
file structure checks, completion and quick documentation; PromQL inside rule files, PrometheusRule resources and promtool tests.
