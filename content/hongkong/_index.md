---
additionalTitle: GroupDocs API References
date: 2026-12-21
description: 探索 GroupDocs.Merger 文件合併 API，快速跨平台合併、分割及處理 PDF、Office 檔案、影像等多種文件。
is_root: true
keywords:
- groupdocs.merger document merging api
- document merging and splitting
- cross-platform document processing
lastmod: 2026-12-21
linktitle: GroupDocs.Merger 教學
og_description: GroupDocs.Merger 文件合併 API 可讓您在 50 多種格式中合併、分割、重新排序及保護文件。快速了解 .NET 與
  Java 的跨平台整合。
og_image_alt: Guide to using GroupDocs.Merger for merging and splitting documents
og_title: GroupDocs.Merger 文件合併 API – 完整指南
schemas:
- author: GroupDocs
  dateModified: '2026-12-21'
  description: Explore the GroupDocs.Merger document merging API for fast, cross‑platform
    document merging, splitting, and processing of PDFs, Office files, images and
    more.
  headline: GroupDocs.Merger document merging API – complete guide to merging & splitting
  type: TechArticle
- questions:
  - answer: Yes, with a valid GroupDocs license. A free trial is available for evaluation.
    question: Can I use the API in a commercial product?
  - answer: Absolutely. You can open, modify, and re‑secure encrypted PDFs using the
      same API calls.
    question: Does the API support password‑protected PDFs?
  - answer: .NET Standard 2.0, .NET Framework 2.0+, .NET Core 2.0+, Mono 1.2+; Java
      7, 8, and 10+ are fully supported.
    question: Which .NET and Java versions are compatible?
  - answer: It streams data and uses memory‑efficient algorithms, allowing you to
      process multi‑gigabyte documents without exhausting system resources.
    question: How does the API handle very large files?
  - answer: While the core merging API focuses on structural operations, you can combine
      it with GroupDocs.Parser for advanced text extraction and OCR needs.
    question: Is there built‑in support for OCR or text extraction?
  type: FAQPage
tags:
- document merging
- groupdocs.merger
- .net document processing
- java document processing
title: GroupDocs.Merger 文件合併 API – 完整合併與分割指南
type: docs
url: /zh-hant/
weight: 11
---

# GroupDocs.Merger 文件合併 API – 完整的合併與拆分指南

The **GroupDocs.Merger 文件合併 API** 為您提供快速、跨平台的方式，直接在 .NET 或 Java 應用程式中結合、拆分及操作各種文件類型。無論您需要將多個 PDF 合併成單一報告、將大型合約拆分為單獨頁面，或是重新排列簡報投影片，這個 API 只需幾行程式碼即可完成。

## 快速回答
- **API 的功能是什麼？** 它可合併、拆分、重新排序，並保護超過 50 種格式的文件。  
- **支援哪些平台？** .NET（Standard、Framework、Core、Mono）和 Java（J2SE 7‑10）。  
- **需要外部軟體嗎？** 不需要——無需 Microsoft Office 或 Adobe 依賴。  
- **可以保護文件嗎？** 可以，您可以新增、移除或更新密碼與權限。  
- **檔案大小有上限嗎？** 此 API 為大型檔案與批次操作進行了最佳化。  

## 什麼是 GroupDocs.Merger 文件合併 API？

GroupDocs.Merger 文件合併 API 是一套 .NET 與 Java 函式庫，讓您以程式方式合併、拆分與操作文件。您只需載入來源檔案，呼叫簡單的合併或拆分方法，API 即會回傳新檔，同時保留版面配置、metadata 與安全設定，支援超過 50 種格式。整個工作流程只需幾行程式碼，且不依賴 Microsoft Office 或 Adobe。

## 為何選擇 GroupDocs.Merger 文件合併 API？

GroupDocs.Merger 為 .NET 與 Java 平台提供統一的文件合併、拆分與安全 API。它具備跨平台一致性，支援超過 50 種輸入與輸出格式，無需安裝 Microsoft Office 或 Adobe，並使用串流演算法處理多 GB 檔案，記憶體使用量低於 150 MB。這種高效能特性非常適合伺服器端批次處理與企業文件工作流程。

## GroupDocs.Merger 如何處理極大型檔案？

GroupDocs.Merger 以串流方式處理文件資料，使用記憶體效能高的演算法，讓您能在 RAM 消耗低於 200 MB 的情況下處理超過 5 GB 的檔案。函式庫以頁面為單位逐頁處理，從不一次將整個檔案載入記憶體，且可在平行批次中拆分或合併大型壓縮檔，非常適合高吞吐量的後端服務。

## 轉變多平台文件管理方式

GroupDocs.Merger 提供強大的跨平台文件操作解決方案，簡化開發人員在應用程式中處理檔案的方式。我們完整的 API 讓您能將多個文件合併為一個、將文件拆分為較小的組件、重新排序頁面、套用安全選項等，僅需最少的程式碼即可達到最高效率。

無論您在 .NET 或 Java 環境開發，GroupDocs.Merger 都能提供一致且高效能的文件處理能力，支援 50 多種常見檔案格式，包括 PDF、Office 文件、影像等。

## 主要功能與特性
- **完整的文件合併** – 將多個來源的整份文件或特定頁面合併成單一完整檔案。  
- **跨格式支援** – 合併不同檔案格式成統一文件（例如將 DOC、XLSX 與圖片合併為單一 PDF）。  
- **智慧文件拆分** – 依頁碼、範圍拆分文件，或將特定頁面抽取為獨立檔案。  
- **進階頁面操作** – 精確地移動、移除、旋轉、交換及抽取頁面。  
- **安全性管理** – 新增、移除或更新文件密碼與權限。  
- **OLE 物件支援** – 在 Word、Excel、PowerPoint 與 Visio 檔案中插入文件作為 OLE 物件。  
- **無外部依賴** – 處理文件時不需 Microsoft Office 或 Adobe 軟體。  
- **高效能** – 為大型文件與批次操作進行了效能最佳化。  

## 支援的檔案格式
GroupDocs.Merger 支援超過 50 種檔案格式，涵蓋多個類別：

- **文件**: PDF, DOC, DOCX, RTF, ODT, XPS, EPUB, HTML  
- **試算表**: XLS, XLSX, XLSM, XLSB, ODS, CSV, TSV  
- **簡報**: PPT, PPTX, PPS, PPSX, ODP  
- **影像**: JPG, PNG, BMP, GIF, TIFF, SVG  
- **圖表**: VSDX, VSDM, VSSX, VSTX, VDX, VSX, VTX  
- **壓縮檔**: ZIP, TAR, 7Z  
- **以及更多**  

## [GroupDocs.Merger for .NET 教程](./net)

了解如何將強大的文件處理功能整合到您的 .NET 應用程式中。我們完整的 .NET 教程會引導您從基礎操作到進階實作情境，全面掌握 GroupDocs.Merger API。

使用 GroupDocs.Merger for .NET，您可以建立跨多種 .NET 框架（包括 .NET Standard 2.0、.NET Framework 2.0+、.NET Core 2.0+、Mono Framework 1.2+）的穩健文件管理解決方案。

### 必備 .NET 教程

- [合併壓縮檔案](./net/merge-compress-files/) - 學習有效結合與壓縮檔案格式（7z、TAR、ZIP）  
- [影像合併](./net/image-merging/) - 掌握合併各種影像格式（BMP、GIF、PNG、SVG、TIFF）的技巧  
- [文件合併](./net/document-merging/) - 無縫合併 DOC、DOCX、PDF 及其他文件格式  
- [試算表合併](./net/spreadsheet-merging/) - 合併 Excel 檔案，同時保留資料、公式與格式  
- [Visio 合併](./net/visio-merging/) - 以精確控制合併 Visio 圖表與圖稿  
- [簡報合併](./net/presentation-merging/) - 合併 PowerPoint 簡報，同時保留投影片與動畫  

### 進階 .NET 操作

- [文件載入](./net/document-loading/) - 探索從不同來源載入文件的各種技巧  
- [文件資訊](./net/document-information/) - 抽取與分析文件的中繼資料與屬性  
- [文件合併](./net/document-joining/) - 學習進階的文件合併選項與自訂  
- [格式特定合併](./net/format-specific-merging/) - 發掘針對特定檔案格式的最佳化合併技巧  
- [進階合併選項](./net/advanced-joining-options/) - 精通複雜的文件合併情境  
- [文件安全性](./net/document-security/) - 使用密碼管理實作強大的文件保護  
- [頁面操作](./net/page-operations/) - 以精確控制操作文件頁面  
- [文件抽取](./net/document-extraction/) - 從較大文件中抽取特定內容  
- [文件匯入](./net/document-import/) - 將外部內容匯入文件  
- [影像操作](./net/image-operations/) - 有效處理與操作影像檔案  
- [文件拆分](./net/document-splitting/) - 使用各種拆分策略分割文件（document splitting）  
- [文字操作](./net/text-operations/) - 高效處理文字型文件  
- [授權](./net/licensing/) - 在專案中正確設定 GroupDocs.Merger  

## [GroupDocs.Merger for Java 教程](./java)

將強大的文件處理功能帶入您的 Java 應用程式。我們的 Java 教程提供詳細指引，說明如何在 Java 環境中實作 GroupDocs.Merger，並提供跨 Windows、Linux、macOS 等主要平台的完整範例。

GroupDocs.Merger for Java 支援 J2SE 7.0（1.7）、J2SE 8.0（1.8）與 Java 10，幾乎相容所有基於 Java 的開發專案。

### 必備 Java 教程

- [文件載入](./java/document-loading/) - 精通從檔案、串流與 URL 載入文件的技巧  
- [文件資訊](./java/document-information/) - 抽取有價值的文件中繼資料與屬性  
- [文件合併](./java/document-joining/) - 以精確控制將多個檔案合併為單一文件  
- [格式特定合併](./java/format-specific-merging/) - 學習針對不同檔案格式的最佳化方法  
- [進階合併選項](./java/advanced-joining-options/) - 探索複雜的合併情境與自訂  
- [文件安全性](./java/document-security/) - 實作強大的文件保護與權限控制  
- [頁面操作](./java/page-operations/) - 操作文件內的單一頁面  
- [文件抽取](./java/document-extraction/) - 從文件中抽取特定內容  
- [文件匯入](./java/document-import/) - 將外部內容匯入文件  
- [影像操作](./java/image-operations/) - 處理影像檔案與轉換  
- [文件拆分](./java/document-splitting/) - 使用各種拆分策略分割文件（document splitting）  
- [文字操作](./java/text-operations/) - 有效處理文字型文件  
- [授權](./java/licensing/) - 在 Java 環境中設定 GroupDocs.Merger  

## 常見使用情境與好處
- **自動化報告產生**：將資料驅動的 PDF 與 Excel 工作表合併為單一報告以供分發。  
- **法律文件管理**：將大型合約拆分為個別章節，便於審閱與簽署。  
- **內容遷移**：將多種格式的舊有文件轉換並合併為標準化的 PDF 檔案庫。  
- **安全文件傳遞**：在將機密檔案寄送給客戶前套用密碼與權限。  

## 常見問題

**Q: 可以在商業產品中使用此 API 嗎？**  
A: 可以，只要擁有有效的 GroupDocs 授權。亦提供免費試用供評估。

**Q: API 是否支援受密碼保護的 PDF？**  
A: 當然支援。您可以使用相同的 API 呼叫開啟、修改並重新加密受保護的 PDF。

**Q: 哪些 .NET 與 Java 版本相容？**  
A: .NET Standard 2.0、.NET Framework 2.0+、.NET Core 2.0+、Mono 1.2+；Java 7、8 與 10+ 均完整支援。

**Q: API 如何處理極大型檔案？**  
A: 它以串流方式處理資料並使用記憶體效能高的演算法，讓您在不耗盡系統資源的情況下處理多 GB 文件。

**Q: 是否內建 OCR 或文字抽取支援？**  
A: 雖然核心合併 API 專注於結構操作，但您可結合 GroupDocs.Parser 以實作進階文字抽取與 OCR 需求。

**Q: 如何快速上手？**  
A: 為 .NET 安裝 NuGet 套件 (`GroupDocs.Merger`) 或於 Java 加入 Maven 依賴，然後依照「文件載入」教程載入第一個檔案。

**Q: 能否將不同檔案類型合併成單一 PDF？**  
A: 可以——API 能將 PDF、Word、Excel、影像等多種格式合併為單一 PDF 輸出。

**最後更新：** 2026-12-21  
**測試版本：** GroupDocs.Merger 23.12（最新穩定版）  
**作者：** GroupDocs