---
date: 2026-12-16
description: Learn how to merge multiple pdfs java using GroupDocs.Merger for Java,
  split PDFs, combine pdf files java, and protect documents with password.
is_root: true
keywords:
- merge multiple pdfs java
- combine pdf files java
- password protect pdf java
- split pdf java
- groupdocs merger for java
lastmod: 2026-12-16
linktitle: GroupDocs.Merger for Java Tutorials
og_description: Learn how to merge multiple pdfs java using GroupDocs.Merger for Java,
  split PDFs, combine pdf files java, and protect documents with password.
og_image_alt: Guide to merging and splitting PDFs in Java with GroupDocs.Merger
og_title: How to merge multiple pdfs java with GroupDocs.Merger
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
title: How to merge multiple pdfs java with GroupDocs.Merger
type: docs
url: /java/
weight: 10
---

# How to merge multiple pdfs java with GroupDocs.Merger

In modern Java applications, merging and splitting PDFs is a routine need—whether you are consolidating invoices, extracting chapters, or protecting confidential reports. **GroupDocs.Merger for Java** lets you **merge multiple pdfs java**, split PDFs, combine files across 50+ formats, and add password protection, all with a few fluent method calls. This tutorial walks you through the core API, real‑world scenarios, and best‑practice tips so you can implement robust document workflows quickly.

## Quick answers
- **What is the primary use of GroupDocs.Merger?** Combine, split, and protect documents across more than 50 formats, including PDFs, Word, Excel, and images.  
- **Can I split PDFs in Java?** Yes – the API offers a dedicated “split pdf java” method that lets you define page ranges or size‑based splits.  
- **How do I merge multiple PDFs in Java?** Use the `Merger` class with the “merge pdf java” workflow to join files instantly.  
- **Is password protection available after merging?** Absolutely; the “protect pdf java” feature encrypts the result with a password you choose.  
- **Do I need a license for production?** A commercial GroupDocs.Merger license is required for any production deployment; a free trial is available for evaluation.

## What is merge multiple pdfs java?

Load your source PDFs, specify the pages you want, and call `merge()`. The library automatically preserves page ordering, metadata, and optional security settings, delivering a single, well‑structured PDF in milliseconds. This approach eliminates manual file handling and reduces the risk of corrupted output, making it ideal for batch processing or on‑the‑fly document generation.

## Why use GroupDocs.Merger for Java?

GroupDocs.Merger processes **up to 300 pages per second** on a typical 2 GHz server and supports **50+ input and output formats**—including PDF, DOCX, XLSX, PPTX, and image types. It works both on‑premises and in cloud environments without external dependencies, and its streaming mode can cut memory usage by **80 %** when handling large files. These quantified benefits translate into faster response times and lower infrastructure costs for enterprise applications.

## How to split PDF java?

Call the `split()` method on a `Merger` instance, provide the source file path, and define a `SplitOptions` object with page ranges or size limits. The API writes each segment to a separate file while preserving original quality, metadata, and annotations. This operation runs in linear time relative to the number of pages, making it suitable for processing thousands of pages in a single batch.

## How to merge multiple PDFs java?

Add each source document to a `Merger` instance with `addDocument()`, arrange them in the desired order, and invoke `merge(outputPath)`. The API automatically harmonises page dimensions, updates bookmarks, and consolidates document properties. Enabling **streaming mode** (`Merger.setStreaming(true)`) ensures that even multi‑hundred‑page PDFs are merged without loading the entire file into memory, reducing heap usage dramatically.

## Understanding the Merger class

The `Merger` class is the core component that orchestrates document combination, splitting, and security operations. It exposes fluent methods like `addDocument()`, `split()`, `protect()`, and `merge()` to build concise processing pipelines.

- `addDocument(String path)`: Queues a source file for later merging.  
- `split(String source, SplitOptions options)`: Divides a document based on page ranges or size limits.  
- `protect(String output, ProtectionOptions options)`: Applies password protection and permission restrictions.  
- `merge(String output)`: Executes the queued operations and writes the final document.

These methods are thread‑safe and can be chained for expressive, readable code.

## Common issues and solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| **Out‑of‑memory errors on large PDFs** | Loading whole file into memory | Enable streaming mode (`Merger.setStreaming(true)`) or split the file into smaller chunks before merging. |
| **Page orientation mismatch** | Source PDFs have mixed portrait/landscape pages | Use `rotatePage(int pageNumber, RotationAngle angle)` before merging to standardise orientation. |
| **Password‑protected source cannot be opened** | Missing decryption password | Provide the password via `DocumentLoadOptions.setPassword("yourPwd")` when adding the document. |
| **Metadata lost after merge** | Default merge discards custom metadata | Call `setPreserveMetadata(true)` on the `Merger` instance to retain original properties. |

## Frequently asked questions

**Q: How do I split PDFs using GroupDocs.Merger in Java?**  
A: Instantiate a `Merger`, call `split(sourcePath, new SplitOptions().setPageRanges("1-3,5,7-10"))`, and specify an output folder—each range becomes a separate PDF file.

**Q: Can I merge PDFs and Excel sheets together?**  
A: Yes—GroupDocs.Merger supports cross‑format merging, allowing you to combine PDFs with Excel files (`merge excel files java`) into a single PDF output.

**Q: How do I add password protection after merging?**  
A: After calling `merge()`, invoke `protect(outputPath, new ProtectionOptions().setPassword("Secret123"))` to encrypt the final document.

**Q: Is it possible to merge PDFs without loading the entire file into memory?**  
A: Enable streaming (`Merger.setStreaming(true)`) to process files in a buffered fashion, which dramatically reduces memory consumption for large documents.

**Q: What licensing is required for production use?**  
A: A commercial GroupDocs.Merger license is mandatory for production deployments; a free 30‑day trial is available for development and testing.

---

**Last Updated:** 2026-12-16  
**Tested With:** GroupDocs.Merger for Java 23.12 (latest at time of writing)  
**Author:** GroupDocs

## Related tutorials

- [Efficiently Merge PDFs Using GroupDocs.Merger for Java: A Step‑By‑Step Guide](/merger/java/format-specific-merging/merge-pdfs-groupdocs-merger-java-tutorial/)
- [How to Merge DOCX Files Easily with GroupDocs.Merger for Java: Step‑By‑Step Guide](/merger/java/format-specific-merging/merge-docx-files-groupdocs-merger-java/)
- [How to Merge PowerPoint Files in Java Using GroupDocs.Merger: A Step‑By‑Step Guide](/merger/java/format-specific-merging/merge-powerpoint-files-java-groupdocs-merger-guide/)

---

## GroupDocs.Merger for Java tutorial categories

- [Document Loading](./document-loading/)
- [Document Information](./document-information/)
- [Document Joining](./document-joining/)
- [Format‑Specific Merging](./format-specific-merging/)
- [Advanced Joining Options](./advanced-joining-options/)
- [Document Security](./document-security/)
- [Page Operations](./page-operations/)
- [Document Extraction](./document-extraction/)
- [Document Import](./document-import/)
- [Image Operations](./image-operations/)
- [Document Splitting](./document-splitting/)
- [Text Operations](./text-operations/)
- [Licensing](./licensing/)

---