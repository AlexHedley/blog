---
title: PDF .NET
lead: Simple PDF merging in your browser, on your desktop, or from your terminal.
description: Bring your documents together, without the extra steps.
tags:
  - dotnet
  - csharp
  - copilot
author: alexhedley
published: 2026-12-31
image: /posts/images/dotNET/pdfnet/pdfnet-blog-header.png
imageattribution: https://github.com/AlexHedley/pdfnet/
---

<!-- # PDF .NET -->

<!-- ![Header](images/dotNET/pdfnet/pdfnet-blog-header.png "Header") -->

I had a need to merge 2 or more PDFs together. I didn't want to use an online service I had no control of and [GitHub Copilot](github-copilot) went to work creating various ways of doing so.

(A number of well made libraries have gone from OSS to paid licenses, which is all for the better, people deserve to compensated for their time.)

The outcome of this current project was a number of ways to achieve the same result. I kept the requirements very simple, a way to merge many existing PDFs, no other features. What started as a simple library and script to be the basis of a WASM app running in the browser with everything is client side turned into multiple desktops apps too.

- Library
- Script (I ❤️ [File-based apps](https://learn.microsoft.com/en-us/dotnet/core/sdk/file-based-apps))
- TUI
- WASM
- WinForms
- WinUI
- WPF

![One pager](images/dotNET/pdfnet/one-pager.png "One pager")

## 🌍 Website

- Marketing Site: https://alexhedley.com/pdfnet/site/
- WASM App: https://alexhedley.com/pdfnet/
- Docs: https://alexhedley.com/pdfnet/docs/
- Dependency Check: https://alexhedley.com/pdfnet/dependency-check/index.html

## Source

- https://github.com/AlexHedley/pdfnet
  - https://github.com/AlexHedley/pdfnet/releases

_pdfNET-AH_

[![NuGet Version](https://img.shields.io/nuget/v/pdfNET-AH.svg?logo=nuget)](https://www.nuget.org/packages/pdfNET-AH/)
[![NuGet Downloads](https://img.shields.io/nuget/dt/pdfNET-AH?logo=nuget/)](https://www.nuget.org/packages/pdfNET-AH/)

_pdfNET.Tui_

[![NuGet Version](https://img.shields.io/nuget/v/pdfNET.Tui.svg?logo=nuget)](https://www.nuget.org/packages/pdfNET.Tui/)
[![NuGet Downloads](https://img.shields.io/nuget/dt/pdfNET.Tui?logo=nuget/)](https://www.nuget.org/packages/pdfNET.Tui/)

- nuget packages
  - https://www.nuget.org/packages/pdfNET-AH
  - https://www.nuget.org/packages/PdfNet.Tui/
  - https://github.com/AlexHedley?tab=packages&repo_name=pdfnet
