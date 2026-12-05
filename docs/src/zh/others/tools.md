# 周边工具

本页收录围绕 RedisShake 的配套工具与社区周边项目。社区工具由各自作者独立维护，使用前请结合对应仓库的说明与版本兼容性进行确认。

## 官方配套工具

- **[resp-compatibility](https://github.com/tair-opensource/resp-compatibility/)**：用于在不同 Redis/Valkey 主版本之间进行跨版本迁移前的兼容性检查，并提供[兼容性报告](https://github.com/tair-opensource/resp-compatibility/blob/main/compatibility_report_zh_CN.md)以规避已知的不兼容变更。

## 社区工具

- **[clickpaas/RedisShake（`redis-shake-cmd`）](https://github.com/clickpaas/RedisShake)**：社区维护的命令行包装工具，支持通过命令行参数直接生成 RedisShake 的 TOML 配置文件并执行导入/导出与过滤，并提供 `dry_run` 仅输出配置用于预览，适合一次性或临时运维操作。

如果你维护了与 RedisShake 配套的实用周边工具，欢迎提交 PR 补充到本页。
