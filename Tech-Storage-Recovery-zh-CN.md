# SQLite 结构、资源归属、备份与迁移

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery)

![数据边界：资料库保留原件与记录，供应商接收图片与上下文，可选代码遵循独立执行策略。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

## 关系身份与结构负载

study.sqlite3 配合资源目录。表包含供应商、资源、文档、页、任务/事件、批改、题目、调用、设置、试卷信息。题目和输入为类型 JSON，身份/唯一键由关系约束。

| 区域 | 关系 |
| --- | --- |
| source_pages | 属文档，引用资源及可选原 PDF。 |
| questions | 文档/draft-key 唯一。 |
| grading_runs | 任务、试卷、输入、参考、覆盖。 |
| model_calls | 任务/轮次唯一，用量/价格。 |
| paper_info | 每卷学科/总分、手动保护。 |

当前 user_version 3。SQL 补充而不替代领域，如小问分数一致在领域。

## 数据库串行归属

仓储单线程、有序有界工作队列，连接启用外键、超时、WAL，写租约防协作写者竞争，事务原子修改。

后台操作与未存 UI 字不同，成功保存才是持久化。拒绝不支持 schema 并检查文件边界，不信任任意资源路径。

## 一致复制

BackupAsync 拒绝已存在目标或源内部目标，创建暂存，协调快照、复制资源、哈希、写 backup.json，验证后完成。

SQLite 在线备份含已提交 WAL；运行时只拷主数据库不等价。资源枚举和数据库需一致，复制切换因而用备份服务。

## 新目标恢复

恢复验证并新建目标，不替换打开库；迁移保原件并验证完整性。支持的 schema 升级执行嵌入 SQL，旧库升级先备数据库。

内部服务并非都有当前按钮。用户流程是退出整库备份、选兼容副本、复制切换，不能凭处理器存在就描述按钮。

## 凭据与暴露

密钥在 Windows 凭据，库外保存；副本引用可能在新账户无对应密钥。语言和库位置也是本机状态。

本地优先不是加密，按文件/设备保护副本。识别仍会按意图上传图片和上下文。

源码: [LibraryRepository.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryRepository.cs) · [LibraryBackup.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryBackup.cs) · [LibraryMigrationService.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryMigrationService.cs) · [003_paper_info.sql](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/Migrations/003_paper_info.sql)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Rendering-Export-zh-CN)
