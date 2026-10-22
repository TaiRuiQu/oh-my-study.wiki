# 供应商、模型、思考与费用配置

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [功能详解](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Models)

![数据边界：资料库保留原件与记录，供应商接收图片与上下文，可选代码遵循独立执行策略。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

## 区分供应商与模型

供应商是连接配置：名称、API 类型、地址、凭据引用。模型是该连接下的配置：精确 ID、显示名称、上下文信息、图片/工具能力、思考、价格、货币。同一 ID 在不同供应商处可能端点和价格不同，开始前核对组合。

先保存供应商再添加模型。导入模型获取服务列出的 ID；服务未列出已知模型时可手动填。列表成功不代表支持试卷图片或可靠工具调用。

## 核对关键字段

| 字段 | 使用方法 |
| --- | --- |
| ID | 精确服务标识，不用显示名称替代。 |
| 显示名称 | 可选易读标签。 |
| 上下文窗口 | 已知时填正整数元数据，不保证任意试卷都能放下。 |
| 图片/工具能力 | 按实际端点确认，不确定就保留未知。 |
| 思考 | 只保存支持的档位/预算，启动时从中选择。 |
| 价格 | 所选货币的每百万 token 非负单价。 |

Messages 预算思考至少 1,024 token 整数。两种协议表达不同，熟悉的档位名不证明模型支持。

## 将目录信息当草稿

从 models.dev 填充按精确 ID 查找，保存前检查能力、价格单位、货币和窗口。目录可能描述上游而非转售商条款，填充与保存是不同动作。

测试连接发送小请求，能发现错误密钥、端点、ID、选项，但不能验证手写识别和批改质量；需用已知小样本检查。

## 正确读费用

估算需普通输入、缓存读、缓存写、输出数量，各用独立单价，缺失缓存统计不能当零。

例如未缓存输入 1,000 token、单价每百万 2，输出 500 token、单价 8，且缓存数量明确为零，合计 0.006 个货币单位。必要用量缺失时无估算是合理结果。人民币换算是带日期的参考，有时使用缓存；供应商账单为准。

## 维护配置

切换选项前保存表单。删除模型/供应商保留旧资料。换 Windows 账户需重新填写凭据，资料库只带配置引用而非可迁移密钥。求助截图不包含密钥。

实现与参考: [MainWindow.Models.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Models.cs) · [MainWindow.ModelImport.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.ModelImport.cs) · [ProviderProtocol.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderProtocol.cs)

---

[章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Import-zh-CN)
