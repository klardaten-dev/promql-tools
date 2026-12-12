# PromQL and Prometheus Rules — JetBrains IDE plugin

Language support for **PromQL**, the Prometheus query language, in IntelliJ IDEA, GoLand, PyCharm, WebStorm and every
other JetBrains IDE (2024.3 and newer) — in `.promql` files and **inside the `expr:` of Prometheus rule files**
(alerting/recording rules, Prometheus Operator `PrometheusRule` resources, Thanos/Mimir rule files, promtool unit tests).

Install: *Settings → Plugins → Marketplace → search "PromQL"*.

![Errors with quick fix inside a rule file](docs/01-rules-file.png)

## Features
- **Errors as Prometheus reports them, while you type**: parse errors, type errors (`rate(x)` without a range, range
  selectors on expressions, `sum(x[5m])`), comparisons between scalars without `bool`, wrong argument counts, invalid
  RE2 regexes (lookarounds, backreferences), repeated `offset`/`@`, `offset` on non-selectors — with quick fixes
  (add `[5m]`, convert to subquery, add `bool`, function-name typo suggestions)
- **Inspections for mistakes Prometheus accepts but that give wrong results**:
  - `histogram_quantile()` after an aggregation that drops `le` (quick fix adds it)
  - `count(...) == 0` alerts that never fire (use `absent()`)
  - `rate(sum(x)[5m:])` — counter resets are lost when aggregating first
  - `rate()`/`increase()` on gauge-like metric names
  - quantiles outside 0–1 (`99` instead of `0.99`)
  - redundant `^…$` anchors in label regexes (quick fix)
  - experimental functions and syntax that need a `--enable-feature` flag
- **Rule file checks** like `promtool check rules`: unknown fields (with "did you mean"), `record` vs `alert`, missing
  `expr`, invalid durations in `for`, `keep_firing_for`, `interval`, `query_offset`, fields not allowed in recording rules,
  invalid recording rule names, duplicate group names, undefined variables in alert templates (`{{ $label.instance }}`)
- **Completion**: functions with signatures, aggregations, keywords, durations, metric names, label names and label
  values used in the file
- **Format like `promtool promql format`** (Alt+Enter → *Format expression*): the same output as Prometheus' own
  formatter, also directly in the `expr:` of rule files (long results become a YAML `|` block). Checked against the
  Prometheus 3.17 formatter on 4,000+ real and test expressions: identical output for every one.
  *Format all expressions in this file* does every `expr:` of a rule file at once; in `.promql` files Reformat Code
  (Ctrl+Alt+L) formats them all.
- **Quick documentation** (Ctrl+Q / F1) for all functions and aggregation operators (Prometheus 3.17)
- Highlighting with configurable colors (*Settings → Editor → Color Scheme → PromQL*), brace matching, commenting

Tested against the real Prometheus parser: with 1.0.4, all 4,796 expressions from the Prometheus 3.17 test suite and rule
files of kube-prometheus, Thanos, Grafana Mimir and awesome-prometheus-alerts get the same valid/invalid verdict as from
Prometheus 3.17. Earlier (1.0.3, Prometheus 3.16): all 5,328 expressions from Prometheus' own test suite and 286 real rule
files (kube-prometheus, Thanos, awesome-prometheus-alerts, Grafana Mimir/Loki/Tempo, OpenShift, Ceph, Rook, node_exporter)
get the same valid/invalid verdict from the plugin as from Prometheus, and so do all of 2,986 randomly broken variants of
real alert expressions (tested with 1.0.0).

Known limitation: an `expr:` written as a double-quoted YAML string with escapes (`"up{job=\"x\"}"`) or a single-quoted
string with `''` is not analysed (use plain, single-quoted or block scalars — as almost all rule files do).

![Completion](docs/02-completion.png)

![histogram_quantile() without le](docs/03-histogram-quantile.png)

![Quick documentation](docs/04-documentation.png)

## More Klardaten plugins

- [HAProxy Config](https://github.com/klardaten-dev/haproxy-config) — HAProxy configuration: completion, navigation, 6 inspections, docs from the HAProxy manuals
- [VCL Language Tools](https://github.com/klardaten-dev/vcl-language-tools) — Varnish and Fastly VCL: completion, cross-file navigation, 8 inspections
- [Puppet Manifest Tools](https://github.com/klardaten-dev/puppet-manifest-tools) — Puppet manifests: Puppet 8 legacy-fact fixer, attribute checks, completion
- [DNS Zone File Tools](https://github.com/klardaten-dev/dns-zone-tools) — BIND-style zone files: 70+ record types, trailing-dot, CNAME, SPF/DMARC checks

## Source code
The plugin is closed source (free to use under the EULA); this repository hosts its documentation, license and issue
tracker. The source code is not public.

## Support
Please open an [issue](../../issues) for bugs and feature requests. Include your IDE version and a minimal query or
rule snippet (remove secrets and internal names first).

## Privacy
The plugin works fully offline and collects no data. See [PRIVACY.md](PRIVACY.md).

## License
Free to use under the [End User License Agreement](EULA.md). Third-party notice: function signatures and documentation
from Prometheus (Apache License 2.0), shipped in the plugin as `META-INF/NOTICE.txt`.

---
Independent project, not affiliated with or endorsed by the Prometheus project or The Linux Foundation. Prometheus is a
registered trademark of The Linux Foundation. JetBrains and IntelliJ are trademarks of JetBrains s.r.o.
