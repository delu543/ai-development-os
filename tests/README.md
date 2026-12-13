# 回归检查与示例

在仓库根目录运行 `python3 tests/test_coverage.py`，使用 Git 与 Python 3.8 或更新版本。脚本在系统临时目录创建自用 Git 仓库，测试固定版本、逐行对账、错误与边界处理，并输出结果和临时目录位置。

运行 `python3 tests/test_audit_report.py` 验证报告能否按编号对账、识别缺失证据与自相矛盾的“通过”，能否展示产品追加专项，以及离线看板的证据索引和文件写入保护。

[合成课程样例的整批复验记录](evidence/batch-review.json)保存同一任务中两项验收、两条护栏在基线和两次回传时的期望、实测结果与固定版本。

[日历示例](fixtures/calendar/README.md) 是专供审查试用的小型虚构产品。它有产品约定、命令入口、已有单测和一个规划中的功能。可在独立审查区使用该示例练习验收，再查看[实际试用记录](../docs/验证记录.md)和[同一时刻的时区比较](evidence/calendar-comparison.json)。已有单测与产品契约各自能证明什么，可以在示例中亲自对照。

复演“选 B，交给原开发 AI”时，保留一份原日历作为基线。在另一个独立副本中应用[本轮修复与回归测试](calendar-round.patch)，再用相同输入运行两份产品的命令入口。[复验数据与实际结果](evidence/roundtrip-results.json)记录了固定版本、样例、预期、实际结果及退出码。

本轮候选纠正了时区跨日归属，但在 Python 3.9.6 退化了部分合法时间格式。复验记录的 `additional_compatibility_checks` 给出可以直接重现的旧输入，供下一轮开发者修正。该候选专用于展示逐项关闭与失败退回。
