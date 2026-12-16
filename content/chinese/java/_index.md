---
date: 2026-12-16
description: 了解如何使用 GroupDocs.Merger for Java 在 Java 中合并多个 PDF、拆分 PDF、合并 PDF 文件以及使用密码保护文档。
is_root: true
keywords:
- merge multiple pdfs java
- combine pdf files java
- password protect pdf java
- split pdf java
- groupdocs merger for java
lastmod: 2026-12-16
linktitle: GroupDocs.Merger for Java 教程
og_description: 了解如何使用 GroupDocs.Merger for Java 在 Java 中合并多个 PDF、拆分 PDF、合并 PDF 文件以及使用密码保护文档。
og_image_alt: Guide to merging and splitting PDFs in Java with GroupDocs.Merger
og_title: 如何使用 GroupDocs.Merger 在 Java 中合并多个 PDF
schemas:
- author: GroupDocs
  dateModified: '2026-12-16'
  description: Learn how to merge multiple pdfs java using GroupDocs.Merger for Java,
    split PDFs, combine pdf files java, and protect documents with password.
  headline: How to merge multiple pdfs java with GroupDocs.Merger
  type: TechArticle
- questions:
  - answer: Instantiate a `Merger`, call `split(sourcePath, new SplitOptions().setPageRanges("1-3,5,7-10"))`,
      and specify an output folder—each range becomes a separate PDF file.
    question: How do I split PDFs using GroupDocs.Merger in Java?
  - answer: Yes—GroupDocs.Merger supports cross‑format merging, allowing you to combine
      PDFs with Excel files (`merge excel files java`) into a single PDF output.
    question: Can I merge PDFs and Excel sheets together?
  - answer: After calling `merge()`, invoke `protect(outputPath, new ProtectionOptions().setPassword("Secret123"))`
      to encrypt the final document.
    question: How do I add password protection after merging?
  - answer: Enable streaming (`Merger.setStreaming(true)`) to process files in a buffered
      fashion, which dramatically reduces memory consumption for large documents.
    question: Is it possible to merge PDFs without loading the entire file into memory?
  - answer: A commercial GroupDocs.Merger license is mandatory for production deployments;
      a free 30‑day trial is available for development and testing.
    question: What licensing is required for production use?
  type: FAQPage
tags:
- merge pdf
- GroupDocs.Merger
- Java document processing
- PDF manipulation
- split PDF
title: 如何使用 GroupDocs.Merger 在 Java 中合并多个 PDF
type: docs
url: /zh/java/
weight: 10
---

# 如何在 Java 中使用 GroupDocs.Merger 合并多个 PDF

在现代 Java 应用程序中，合并和拆分 PDF 是常见需求——无论是整合发票、提取章节，还是保护机密报告。**GroupDocs.Merger for Java** 让您能够 **merge multiple pdfs java**，拆分 PDF，跨 50 多种格式合并文件，并添加密码保护，只需几行流式方法调用。本教程将带您了解核心 API、真实场景以及最佳实践技巧，帮助您快速实现稳健的文档工作流。

## 快速答案
- **GroupDocs.Merger 的主要用途是什么？** 合并、拆分并保护文档，支持超过 50 种格式，包括 PDF、Word、Excel 和图像。  
- **我可以在 Java 中拆分 PDF 吗？** 是的——API 提供了专用的 “split pdf java” 方法，允许您定义页码范围或基于大小的拆分。  
- **如何在 Java 中合并多个 PDF？** 使用 `Merger` 类并通过 “merge pdf java” 工作流即时合并文件。  
- **合并后是否可以进行密码保护？** 当然；“protect pdf java” 功能会使用您选择的密码对结果进行加密。  
- **生产环境是否需要许可证？** 任何生产部署都需要商业版 GroupDocs.Merger 许可证；可免费试用进行评估。  

## 什么是 merge multiple pdfs java？

加载源 PDF，指定所需页面，然后调用 `merge()`。库会自动保留页面顺序、元数据和可选的安全设置，在毫秒内生成单个结构良好的 PDF。此方法消除手动文件处理，降低输出损坏的风险，非常适合批量处理或即时文档生成。

## 为什么使用 GroupDocs.Merger for Java？

GroupDocs.Merger 在典型的 2 GHz 服务器上可处理 **每秒高达 300 页**，并支持 **50 多种输入和输出格式**——包括 PDF、DOCX、XLSX、PPTX 和图像类型。它可在本地和云环境中运行，无需外部依赖，其流式模式在处理大文件时可将内存使用量降低 **80 %**。这些量化优势转化为更快的响应时间和更低的企业应用基础设施成本。

## 如何在 Java 中拆分 PDF？

在 `Merger` 实例上调用 `split()` 方法，提供源文件路径，并使用页码范围或大小限制定义 `SplitOptions` 对象。API 将每个片段写入单独的文件，同时保留原始质量、元数据和批注。该操作的运行时间随页数线性增长，适合在单批处理中处理数千页。

## 如何在 Java 中合并多个 PDF？

使用 `addDocument()` 将每个源文档添加到 `Merger` 实例，按所需顺序排列后调用 `merge(outputPath)`。API 会自动统一页面尺寸、更新书签并合并文档属性。启用 **流式模式** (`Merger.setStreaming(true)`) 可确保即使是数百页的 PDF 也能在不将整个文件加载到内存的情况下合并，大幅降低堆内存使用。

## 了解 Merger 类

`Merger` 类是协调文档合并、拆分和安全操作的核心组件。它提供了流式方法，如 `addDocument()`、`split()`、`protect()` 和 `merge()`，用于构建简洁的处理管道。

- `addDocument(String path)`: 将源文件加入队列以供后续合并。  
- `split(String source, SplitOptions options)`: 根据页码范围或大小限制划分文档。  
- `protect(String output, ProtectionOptions options)`: 应用密码保护和权限限制。  
- `merge(String output)`: 执行队列中的操作并写入最终文档。

这些方法是线程安全的，可链式调用，以实现简洁、可读的代码。

## 常见问题及解决方案

| Issue | Cause | Solution |
|-------|-------|----------|
| **大 PDF 的内存不足错误** | 将整个文件加载到内存中 | 启用流式模式 (`Merger.setStreaming(true)`) 或在合并前将文件拆分为更小的块。 |
| **页面方向不匹配** | 源 PDF 包含混合的纵向/横向页面 | 在合并前使用 `rotatePage(int pageNumber, RotationAngle angle)` 将方向标准化。 |
| **受密码保护的源文件无法打开** | 缺少解密密码 | 在添加文档时通过 `DocumentLoadOptions.setPassword("yourPwd")` 提供密码。 |
| **合并后元数据丢失** | 默认合并会丢弃自定义元数据 | 在 `Merger` 实例上调用 `setPreserveMetadata(true)` 以保留原始属性。 |

## 常见问答

**问：如何在 Java 中使用 GroupDocs.Merger 拆分 PDF？**  
答：实例化 `Merger`，调用 `split(sourcePath, new SplitOptions().setPageRanges("1-3,5,7-10"))`，并指定输出文件夹——每个范围会生成一个单独的 PDF 文件。

**问：我可以将 PDF 与 Excel 表格合并吗？**  
答：可以——GroupDocs.Merger 支持跨格式合并，允许您将 PDF 与 Excel 文件（`merge excel files java`）合并为单个 PDF 输出。

**问：合并后如何添加密码保护？**  
答：调用 `merge()` 后，使用 `protect(outputPath, new ProtectionOptions().setPassword("Secret123"))` 对最终文档进行加密。

**问：是否可以在不将整个文件加载到内存的情况下合并 PDF？**  
答：启用流式模式 (`Merger.setStreaming(true)`) 以缓冲方式处理文件，这可显著降低大文档的内存消耗。

**问：生产使用需要什么许可证？**  
答：生产部署必须拥有商业版 GroupDocs.Merger 许可证；提供免费 30 天试用供开发和测试使用。

---

**最后更新：** 2026-12-16  
**测试环境：** GroupDocs.Merger for Java 23.12（撰写时的最新版本）  
**作者：** GroupDocs

## 相关教程

- [使用 GroupDocs.Merger for Java 高效合并 PDF：分步指南](/merger/java/format-specific-merging/merge-pdfs-groupdocs-merger-java-tutorial/)
- [如何使用 GroupDocs.Merger for Java 轻松合并 DOCX 文件：分步指南](/merger/java/format-specific-merging/merge-docx-files-groupdocs-merger-java/)
- [如何在 Java 中使用 GroupDocs.Merger 合并 PowerPoint 文件：分步指南](/merger/java/format-specific-merging/merge-powerpoint-files-java-groupdocs-merger-guide/)

---

## GroupDocs.Merger for Java 教程分类

- [文档加载](./document-loading/)
- [文档信息](./document-information/)
- [文档合并](./document-joining/)
- [特定格式合并](./format-specific-merging/)
- [高级合并选项](./advanced-joining-options/)
- [文档安全](./document-security/)
- [页面操作](./page-operations/)
- [文档提取](./document-extraction/)
- [文档导入](./document-import/)
- [图像操作](./image-operations/)
- [文档拆分](./document-splitting/)
- [文本操作](./text-operations/)
- [许可证](./licensing/)