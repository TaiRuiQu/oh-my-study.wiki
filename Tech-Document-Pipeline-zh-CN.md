# 文档准备、页面身份与坐标变换

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline)

![证据模型：未旋转原页上的归一化区域关联结构化题干、答案、评分和小问。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## 分离原件与显示

资源记录 MIME、大小、尺寸、文件名；SourcePage 记录文档、顺序、角色、旋转、预览状态、可选原资源/PDF 索引。渲染 PNG 可用于识别，PDF 仍留作证据。

媒体在数据库线程外解码/缩略，PDFium 栅格化。输入与派生资源受限制，压缩 PDF 小不代表处理便宜。

## 稳定身份

页 ID 不等于显示页码。PageIndex 决定顺序，PDF 索引定位原 PDF，区域引用 ID，因此排序不使所有题目指错页。

材料/参考角色明确。题目与作答用材料页，参考答案用参考页，跨角色即使坐标合法也拒绝。

## 单一坐标约定

区域相对未旋转完整页：

    左 = x × W
    上 = y × H
    像素宽 = width × W
    像素高 = height × H

W=1000、H=2000 时 (0.1,0.2,0.3,0.1) 为 (100,400,300,200)。显示旋转 90 度只改呈现变换，不改存储坐标。上图为概念图，区域不按该数值比例绘制。

read_page 回传 ID、裁片、旋转、尺寸和坐标系。裁片用于看细节，不能把裁片像素当原页坐标。

## 阅读性能

有界缓存控制保留的栅格资源。阅读服务结合取消/代际处理避免旧工作覆盖新选文档。淘汰缓存影响速度/内存，不改持久原件。

## 删除与失败边界

界面枚举题干、图片、作答、教师、小问、参考等页引用，仓储也校验更新。不是当前题可见来源也可能仍是证据，不能随意删。

准备失败查格式、完整性、限制、原生组件。原件已存后模型失败应在任务阶段恢复，不静默丢源。

源码: [NativeMediaProcessor.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeMediaProcessor.cs) · [LibraryAssets.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryAssets.cs) · [PageViewportTransform.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PageViewportTransform.cs) · [BoundedPageCache.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/BoundedPageCache.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Architecture-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop-zh-CN)
