# CHANGES — c-trace WMF charset fix

**Base:** iTextSharp 4.1.6 (schourode/iTextSharp-LGPL, commit `f75cdad`)
**Change date:** 2026-07-13
**License:** MPL 1.1 / LGPL 2.1 (unchanged)
**Provenance:** derived independently from the 4.1.6 source + documented Win32 WMF/codepage behaviour.
**No code copied from iText 5.x / 7+ (AGPL/commercial).** Maintainer rule: do not consult or copy from
iText 5.x / 7+ (AGPL) when maintaining this fork.

## Behavioural change

### `src/core/iTextSharp/text/pdf/codec/wmf/MetaFont.cs`
- Field `charset` made **`internal`** (so `MetaDo` can read the current font's charset).
- Added two static helpers (Win32 LOGFONT `lfCharSet` id → Windows codepage / iTextSharp encoding name;
  charset `0/1` → `1252`, i.e. identical to stock behaviour):
  - `internal static int CharsetToCodepage(int charset)`
  - `internal static string CharsetToEncodingName(int charset)`
- `Font` property — rendering `BaseFont` encoding: `BaseFont.CP1252` → `CharsetToEncodingName(charset)`
  (both occurrences: the `FontFactory.GetFont(...)` and the `BaseFont.CreateFont(...)` paths).

### `src/core/iTextSharp/text/pdf/codec/wmf/MetaDo.cs`
- `ReadAll()`, `META_EXTTEXTOUT` handler — WMF text decode:
  `System.Text.Encoding.GetEncoding(1252)` →
  `System.Text.Encoding.GetEncoding(MetaFont.CharsetToCodepage(state.CurrentFont.charset))`.
  (The surrounding `catch → ASCII` fallback is unchanged.)

> Note: the identical decode line in the `META_TEXTOUT` handler and the face-name decode in
> `MetaFont.Init` were **left unchanged** — measurement (ablation) showed they have no effect on the
> affected documents (`GdipEmfToWmfBits` emits only `META_EXTTEXTOUT`; font names are ASCII).

## Build / packaging (not library behaviour)
- `AssemblyInfo.cs`: removed the deprecated `AssemblyKeyFile` / `AssemblyKeyName` / `AssemblyDelaySign`
  attributes (CS1699). `AssemblyVersion("4.1.6")` retained.
- Replaced the VS2003 `itextsharp.csproj` with an SDK-style **net48** project. Signs with the upstream
  `itextsharp.snk` (→ original identity, token `8354ae6d2174ddca`) and embeds the 15 font resources.

## Backward compatibility
Documents without a Central/Eastern-European charset (charset `0`/`1`) resolve to codepage `1252` —
**byte-identical** to unmodified iTextSharp 4.1.6.
