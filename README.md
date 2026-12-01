<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile/header.svg" />
  <img src="./profile/header.svg" alt="Skymly · 落笔wys — Ink in. APIs out." width="100%" />
</picture>

<br />

[![.NET](https://img.shields.io/badge/.NET-6D28D9?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-4F46E5?style=flat-square&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![F#](https://img.shields.io/badge/F%23-5B21B6?style=flat-square&logo=fsharp&logoColor=white)](https://fsharp.org/)
[![Roslyn](https://img.shields.io/badge/Roslyn-source%20generators-5B21B6?style=flat-square&logo=dotnet&logoColor=white&labelColor=1E293B)](https://github.com/dotnet/roslyn)
[![Avalonia](https://img.shields.io/badge/Avalonia-cross--platform-4F46E5?style=flat-square&labelColor=1E293B)](https://avaloniaui.net/)
[![R3](https://img.shields.io/badge/R3-reactive-7C3AED?style=flat-square&labelColor=1E293B)](https://github.com/Cysharp/R3)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/pipeline-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile/pipeline.svg" />
  <img src="./profile/pipeline.svg" alt="Declare attributes, analyze Roslyn symbols, emit generated C# APIs, run on a tiny runtime" width="100%" />
</picture>

</div>

## About · 关于

- **Compile-time .NET**: Authoring Roslyn source generators, analyzers, and NativeAOT-ready runtime primitives (**Observables**, **DesignPatterns**, **AssemblyMeta**, **FastReflection**).
- **Agent & Dev Tooling**: Building semantic tooling for coding agents (**dotnet-mcp**), alongside cross-platform apps (**Mailtide**, **PolyPage**, **graver**).
- **MVVM Open Source**: Maintaining **[MvvmAIO](https://github.com/MvvmAIO)** for Prism source generators and WPF / Avalonia XAML markup extensions.

## Featured · 主推

<p align="center">
  <a href="https://github.com/Skymly/Observables"><picture><source media="(prefers-color-scheme: dark)" srcset="./profile/card-observables-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./profile/card-observables.svg" /><img src="./profile/card-observables.svg" alt="Observables — Bridge .NET events and 9 I/O protocols to R3 or Rx" width="49.5%" /></picture></a><a href="https://github.com/Skymly/dotnet-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="./profile/card-dotnet-mcp-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./profile/card-dotnet-mcp.svg" /><img src="./profile/card-dotnet-mcp.svg" alt="dotnet-mcp — C#, VB, F# and XAML semantic tools for coding agents" width="49.5%" /></picture></a>
</p>
<p align="center">
  <a href="https://github.com/Skymly/DesignPatterns"><picture><source media="(prefers-color-scheme: dark)" srcset="./profile/card-designpatterns-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./profile/card-designpatterns.svg" /><img src="./profile/card-designpatterns.svg" alt="DesignPatterns — Composable patterns, generators, analyzers and DI" width="49.5%" /></picture></a><a href="https://github.com/Skymly/PolyPage"><picture><source media="(prefers-color-scheme: dark)" srcset="./profile/card-polypage-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./profile/card-polypage.svg" /><img src="./profile/card-polypage.svg" alt="PolyPage — Web, PDF, OCR and subtitle bilingual translator" width="49.5%" /></picture></a>
</p>

<p align="center">
  <a href="https://skymly.github.io/Observables.Docs/">Observables docs</a>
  ·
  <a href="https://skymly.github.io/DesignPatterns.Docs/">DesignPatterns docs</a>
  ·
  <a href="https://www.nuget.org/packages/Skymly.DotNetMcp">dotnet-mcp on NuGet</a>
  ·
  <a href="https://www.nuget.org/packages/AssemblyMeta">AssemblyMeta on NuGet</a>
  <br />
  <code>dnx Skymly.DotNetMcp --yes -- --roots /path/to/repo</code>
</p>

## More Projects · 更多开源

### .NET Libraries & Tooling

- **[AssemblyMeta](https://github.com/Skymly/AssemblyMeta)** — Roslyn source generator emitting MSBuild, assembly, Git & resource metadata as strongly-typed C# / VB constants ([NuGet](https://www.nuget.org/packages/AssemblyMeta)).
- **[FastReflection](https://github.com/Skymly/FastReflection)** — High-performance .NET runtime reflection with compiled delegates, `TypeAccessor` / `ObjectAccessor`, and NativeAOT support.

### Apps & Experiments

- **[Mailtide](https://github.com/Skymly/Mailtide)** — Offline-first, multi-account IMAP/SMTP email client for Windows, Linux, and Android built with .NET & Avalonia.
- **[GitPulse](https://github.com/Skymly/GitPulse)** — Cross-platform .NET MAUI GitHub client for Windows and Android showcasing `Observables`.
- **[graver](https://github.com/Skymly/graver)** — Experimental Windows TSF input method (IME): Rust text service & composition engine with an F# Avalonia settings UI.

### Organization · MvvmAIO

- **[Prism.SourceGenerators](https://github.com/MvvmAIO/Prism.SourceGenerators)** — Roslyn source generators & analyzers for Prism 8 / 9 (WPF, Avalonia, MAUI, Uno) · [docs](https://mvvmaio.github.io/Prism.SourceGenerators.Docs/) · [samples](https://github.com/MvvmAIO/Prism.SourceGenerators.Samples).
- **[MvvmAIO.Markup](https://github.com/MvvmAIO/MvvmAIO.Markup)** — XAML markup extensions for common CLR types on WPF and Avalonia.

## Now · 当前

近期聚焦于 .NET 编码代理工具（dotnet-mcp）、Roslyn 源码生成器生态，以及跨平台客户端与双语阅读扩展。

## Stats · 概览

<p align="center">
  <a href="https://github.com/Skymly">
    <img height="168" src="./profile/stats.svg" alt="GitHub stats" />
  </a>
  <a href="https://github.com/Skymly?tab=repositories">
    <img height="168" src="./profile/top-langs.svg" alt="Top languages" />
  </a>
</p>

## Contact · 交流

Issues and focused PRs welcome in each repo. Also active in **[MvvmAIO](https://github.com/MvvmAIO)**.

[![QQ](https://img.shields.io/badge/QQ-3023066532-4F46E5?style=flat-square&logo=tencentqq&logoColor=white&labelColor=1E293B)](tencent://message/?uin=3023066532&Site=&Menu=yes)
[![NuGet: Skym](https://img.shields.io/badge/NuGet-Skym-6D28D9?style=flat-square&logo=nuget&logoColor=white&labelColor=1E293B)](https://www.nuget.org/profiles/Skym)
[![MvvmAIO](https://img.shields.io/badge/org-MvvmAIO-7C3AED?style=flat-square&logo=github&logoColor=white&labelColor=1E293B)](https://github.com/MvvmAIO)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile/footer.svg" />
    <img src="./profile/footer.svg" alt="Skymly · 落笔wys · Ink in. APIs out." width="100%" />
  </picture>
</p>
