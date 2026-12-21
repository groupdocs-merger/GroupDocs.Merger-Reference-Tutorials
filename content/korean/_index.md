---
additionalTitle: GroupDocs API References
date: 2026-12-21
description: 빠르고 cross‑platform 문서 병합, 분할 및 PDF, Office files, 이미지 등 다양한 형식 처리를 위해
  GroupDocs.Merger 문서 병합 API를 살펴보세요.
is_root: true
keywords:
- groupdocs.merger document merging api
- document merging and splitting
- cross-platform document processing
lastmod: 2026-12-21
linktitle: GroupDocs.Merger 튜토리얼
og_description: GroupDocs.Merger 문서 병합 API를 사용하면 50개 이상의 형식에서 문서를 병합, 분할, 순서 변경 및
  보안할 수 있습니다. .NET 및 Java용 빠르고 cross‑platform 통합 방법을 배우세요.
og_image_alt: Guide to using GroupDocs.Merger for merging and splitting documents
og_title: GroupDocs.Merger 문서 병합 API – 완전 가이드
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
title: GroupDocs.Merger 문서 병합 API – 병합 및 분할에 대한 완전 가이드
type: docs
url: /ko/
weight: 11
---

# GroupDocs.Merger 문서 병합 API – 병합 및 분할에 대한 완전 가이드

The **GroupDocs.Merger document merging API**는 .NET 또는 Java 애플리케이션에서 직접 다양한 문서 유형을 결합, 분할 및 조작할 수 있는 빠르고 크로스‑플랫폼 방법을 제공합니다. 여러 PDF를 하나의 보고서로 병합하거나, 큰 계약서를 개별 페이지로 분할하거나, 프레젠테이션의 슬라이드 순서를 재배열해야 할 경우에도 이 API는 몇 줄의 코드만으로 처리합니다.

## 빠른 답변
- **API는 무엇을 하나요?** 50개 이상의 형식에서 문서를 병합, 분할, 순서 변경 및 보안합니다.  
- **지원되는 플랫폼은 무엇인가요?** .NET (Standard, Framework, Core, Mono) and Java (J2SE 7‑10).  
- **외부 소프트웨어가 필요합니까?** No—no Microsoft Office or Adobe dependencies.  
- **문서를 보호할 수 있나요?** Yes, you can add, remove, or update passwords and permissions.  
- **파일 크기에 제한이 있나요?** The API is optimized for large files and batch operations.  

## GroupDocs.Merger document merging API란?
The GroupDocs.Merger document merging API is a .NET and Java library that enables programmatic merging, splitting, and manipulation of documents. You load source files, call simple merge or split methods, and the API returns a new file while preserving layout, metadata, and security settings across more than 50 formats. The workflow requires only a few lines of code and works without Microsoft Office or Adobe dependencies.

## 왜 GroupDocs.Merger document merging API를 선택해야 하나요?
GroupDocs.Merger provides a unified API for document merging, splitting, and security across .NET and Java platforms. It delivers cross‑platform consistency, supports over 50 input and output formats, requires no Microsoft Office or Adobe installations, and processes multi‑gigabyte files using streaming algorithms that keep memory usage under 150 MB. This high performance makes it ideal for server‑side batch processing and enterprise document workflows.

## GroupDocs.Merger는 매우 큰 파일을 어떻게 처리하나요?
GroupDocs.Merger streams document data and uses memory‑efficient algorithms, allowing you to process files larger than 5 GB while keeping RAM consumption below 200 MB. The library works page‑by‑page, never loading the entire file into memory, and can split or merge large archives in parallel batches, which is perfect for high‑throughput back‑end services.

## 여러 플랫폼에서 문서 관리 방식을 혁신하세요
GroupDocs.Merger provides a powerful, cross‑platform solution for document manipulation that streamlines how developers work with files in their applications. Our comprehensive API enables you to merge multiple documents into one, split documents into smaller components, reorder pages, apply security options, and much more—all with minimal code and maximum efficiency.

Whether you're developing in .NET or Java environments, GroupDocs.Merger delivers consistent, high‑performance document processing capabilities that work seamlessly with 50+ popular file formats including PDF, Office documents, images, and more.

## 주요 기능 및 역량
- **포괄적인 문서 병합** – 여러 소스의 전체 문서 또는 특정 페이지를 하나의 일관된 파일로 결합합니다.  
- **크로스‑포맷 지원** – 서로 다른 파일 형식을 하나의 문서로 병합합니다 (예: DOC, XLSX 및 이미지들을 단일 PDF로).  
- **스마트 문서 분할** – 페이지 번호, 범위별로 문서를 나누거나 특정 페이지를 별도 파일로 추출합니다.  
- **고급 페이지 작업** – 페이지를 이동, 제거, 회전, 교체 및 추출할 수 있는 정밀 제어를 제공합니다.  
- **보안 관리** – 문서 비밀번호와 권한을 추가, 제거 또는 업데이트합니다.  
- **OLE 객체 지원** – Word, Excel, PowerPoint 및 Visio 파일 내에 문서를 OLE 객체로 삽입합니다.  
- **외부 종속성 없음** – Microsoft Office 또는 Adobe 소프트웨어 없이 문서를 처리합니다.  
- **고성능** – 대용량 문서와 배치 작업을 효율적으로 처리하도록 최적화되었습니다.

## 지원되는 파일 형식
GroupDocs.Merger works with over 50 file formats across multiple categories:

- **문서**: PDF, DOC, DOCX, RTF, ODT, XPS, EPUB, HTML  
- **스프레드시트**: XLS, XLSX, XLSM, XLSB, ODS, CSV, TSV  
- **프레젠테이션**: PPT, PPTX, PPS, PPSX, ODP  
- **이미지**: JPG, PNG, BMP, GIF, TIFF, SVG  
- **다이어그램**: VSDX, VSDM, VSSX, VSTX, VDX, VSX, VTX  
- **아카이브**: ZIP, TAR, 7Z  
- **And many more**

## [GroupDocs.Merger for .NET 튜토리얼](./net)

Discover how to integrate powerful document processing capabilities into your .NET applications. Our comprehensive .NET tutorials guide you through every aspect of the GroupDocs.Merger API, from basic operations to advanced implementation scenarios.

With GroupDocs.Merger for .NET, you can create robust document management solutions that work across various .NET frameworks including .NET Standard 2.0, .NET Framework 2.0+, .NET Core 2.0+, and Mono Framework 1.2+.

### 필수 .NET 튜토리얼

- [파일 병합 및 압축](./net/merge-compress-files/) - Learn to combine and compress archive formats (7z, TAR, ZIP) efficiently  
- [이미지 병합](./net/image-merging/) - Master techniques for merging various image formats (BMP, GIF, PNG, SVG, TIFF)  
- [문서 병합](./net/document-merging/) - Combine DOC, DOCX, PDF and other document formats seamlessly  
- [스프레드시트 병합](./net/spreadsheet-merging/) - Merge Excel files while preserving data, formulas, and formatting  
- [Visio 병합](./net/visio-merging/) - Combine Visio diagrams and drawings with precision control  
- [프레젠테이션 병합](./net/presentation-merging/) - Join PowerPoint presentations while maintaining slides and animations  

### 고급 .NET 작업

- [문서 로드](./net/document-loading/) - Explore various techniques for loading documents from different sources  
- [문서 정보](./net/document-information/) - Extract and analyze document metadata and properties  
- [문서 결합](./net/document-joining/) - Learn advanced document joining options and customizations  
- [형식별 병합](./net/format-specific-merging/) - Discover optimized merging techniques for specific file formats  
- [고급 결합 옵션](./net/advanced-joining-options/) - Master complex document joining scenarios  
- [문서 보안](./net/document-security/) - Implement robust document protection with password management  
- [페이지 작업](./net/page-operations/) - Manipulate document pages with precision controls  
- [문서 추출](./net/document-extraction/) - Extract specific content from larger documents  
- [문서 가져오기](./net/document-import/) - Import external content into documents  
- [이미지 작업](./net/image-operations/) - Process and manipulate image files effectively  
- [문서 분할](./net/document-splitting/) - Divide documents using various splitting strategies (document splitting)  
- [텍스트 작업](./net/text-operations/) - Work with text‑based documents efficiently  
- [라이선스](./net/licensing/) - Configure GroupDocs.Merger properly in your projects  

## [GroupDocs.Merger for Java 튜토리얼](./java)

Transform your Java applications with powerful document processing capabilities. Our Java tutorials provide detailed guidance for implementing GroupDocs.Merger in Java environments, with complete examples that work across major platforms including Windows, Linux, and macOS.

GroupDocs.Merger for Java supports J2SE 7.0 (1.7), J2SE 8.0 (1.8), and Java 10, making it compatible with virtually any Java‑based development project.

### 필수 Java 튜토리얼

- [문서 로드](./java/document-loading/) - Master techniques for loading documents from files, streams, and URLs  
- [문서 정보](./java/document-information/) - Extract valuable document metadata and properties  
- [문서 결합](./java/document-joining/) - Combine multiple files into single documents with precision control  
- [형식별 병합](./java/format-specific-merging/) - Learn optimized approaches for different file formats  
- [고급 결합 옵션](./java/advanced-joining-options/) - Explore complex joining scenarios and customizations  
- [문서 보안](./java/document-security/) - Implement robust document protection and permission controls  
- [페이지 작업](./java/page-operations/) - Manipulate individual pages within documents  
- [문서 추출](./java/document-extraction/) - Extract specific content from documents  
- [문서 가져오기](./java/document-import/) - Import external content into documents  
- [이미지 작업](./java/image-operations/) - Work with image files and conversions  
- [문서 분할](./java/document-splitting/) - Divide documents using various splitting strategies (document splitting)  
- [텍스트 작업](./java/text-operations/) - Process text‑based documents effectively  
- [라이선스](./java/licensing/) - Configure GroupDocs.Merger in Java environments  

## 일반적인 사용 사례 및 이점
- **자동 보고서 생성:** 데이터 기반 PDF와 Excel 시트를 하나의 보고서로 병합하여 배포합니다.  
- **법률 문서 관리:** 큰 계약서를 개별 섹션으로 분할하여 검토 및 서명을 용이하게 합니다.  
- **콘텐츠 마이그레이션:** 여러 형식의 레거시 문서를 변환·병합하여 표준화된 PDF 아카이브로 만듭니다.  
- **보안 문서 전달:** 비밀번호와 권한을 적용한 후 기밀 파일을 클라이언트에게 전송합니다.  

## 자주 묻는 질문

**Q:** 상업 제품에 API를 사용할 수 있나요?  
A: Yes, with a valid GroupDocs license. A free trial is available for evaluation.

**Q:** API가 비밀번호로 보호된 PDF를 지원합니까?  
A: Absolutely. You can open, modify, and re‑secure encrypted PDFs using the same API calls.

**Q:** 어떤 .NET 및 Java 버전과 호환됩니까?  
A: .NET Standard 2.0, .NET Framework 2.0+, .NET Core 2.0+, Mono 1.2+; Java 7, 8, and 10+ are fully supported.

**Q:** API가 매우 큰 파일을 어떻게 처리합니까?  
A: It streams data and uses memory‑efficient algorithms, allowing you to process multi‑gigabyte documents without exhausting system resources.

**Q:** OCR 또는 텍스트 추출에 대한 내장 지원이 있습니까?  
A: While the core merging API focuses on structural operations, you can combine it with GroupDocs.Parser for advanced text extraction and OCR needs.

**Q:** 빠르게 시작하려면 어떻게 해야 합니까?  
A: Install the NuGet package (`GroupDocs.Merger`) for .NET or add the Maven dependency for Java, then follow the “Document Loading” tutorial to load your first file.

**Q:** 서로 다른 파일 유형을 하나의 PDF로 병합할 수 있나요?  
A: Yes – the API can merge PDFs, Word, Excel, images, and many other formats into a single PDF output.

---

**최종 업데이트:** 2026-12-21  
**테스트 환경:** GroupDocs.Merger 23.12 (latest stable)  
**작성자:** GroupDocs