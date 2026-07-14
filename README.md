iTextSharp (LGPL / MPL) 4.1.6 — c-trace internal fork
=====================================================

> **Internal fork.** This is c-trace's fork of iTextSharp **4.1.6**, not an official iText
> release and not affiliated with iText Group NV. It carries a small WMF charset fix on top of
> the upstream 4.1.6 source. See [CHANGES.md](CHANGES.md) for the exact modifications and provenance.
> The assembly identity (`itextsharp`, token `8354ae6d2174ddca`) is left unchanged, so the build
> is a binary drop-in for the stock iTextSharp 4.1.6.

iTextSharp is a port of the iText open source Java library for PDF generation written entirely in C# for the .NET platform. This repository contains the source code of the last version of the library released under the Mozilla Public License and the LGPL, before the project moved to the AGPL. You can use this version if you need a free PDF library for use in closed-source projects.

NuGet package
-------------

This fork is published to the c-trace-internal Gitea NuGet feed as `Ctrace.iTextSharp-LGPL`.
Package metadata (id, authors, description) is defined in `src/core/packaging.props`.

The unmodified upstream binary of iTextSharp 4.1.6 remains available on the public NuGet feed as
`iTextSharp-LGPL`:

    Install-Package iTextSharp-LGPL

Updates and bug fixes
---------------------

This repository is frozen to iTextSharp version 4.1.6; it carries only c-trace's documented WMF-charset patch (see [CHANGES.md](CHANGES.md)) and does *not* merge upstream releases.

For more recent versions (available under AGPL and commercial licenses), please refer to:

- [Corporate homepage of iText](http://itextpdf.com/)
- [Official NuGet package "iTextSharp"](https://www.nuget.org/packages/iTextSharp/)
- [Official GitHub repository "itext/iTextSharp"](https://github.com/itext/itextsharp)
