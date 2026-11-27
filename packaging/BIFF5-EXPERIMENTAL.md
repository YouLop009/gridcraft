# BIFF5 experimental build

Unofficial, unsigned Windows x64 build from YouLop009/gridcraft. This is not an official
GridCraft release. It adds the first BIFF5 reader increment from craft-libs PR #3833, plus a fix for BIFF5 files saved by newer Excel versions whose worksheet BOF contains a BIFF8 version marker.

Run GridCraft-BIFF5-Experimental.exe, open the old .xls file, and save to a new .xlsx file.
Keep the source workbook. The existing importer uses Save As; it does not write .xls.

Reads single-byte Windows/DOS/Mac Roman text, numbers, cached results, cell formats and
common formulas. Unsupported formula tokens keep their cached results with a warning.
BIFF5 encryption, multibyte code pages, defined names/named styles, drawings/comments,
array constants and name/external/3-D formula tokens are not supported in this increment.
The original reported workbook has not yet been tested.

Source: https://github.com/YouLop009/gridcraft/tree/experimental/universal-excel-binary
Upstream proposals: storytold/craft-libs#3833 and storytold/gridcraft#4833.
The experimental dependency override and build workflow are outside the upstream PR.

## Universal binary import roadmap (not implemented by this build)

- BIFF5/7: real-file fixtures, variant headers, code pages, formula tokens, names, formatting and safe diagnostics.
- BIFF2/3/4: distinguish raw worksheet streams and BIFF4 workbooks from CFB files; version-aware records and tests.
- BIFF8: preserve existing behavior and run regression tests.
- XLSB: detect OPC binary workbook parts and implement or integrate a dedicated MS-XLSB reader.
- Keep native import first; evaluate a bounded, explicit alternative reader for unsupported formats only. Do not silently turn missing formulas into blanks, overwrite source files, execute macros or fetch external links.
- Compare original and imported sheet names, values, formulas, formats and date systems; warn about unsupported content. Save copies as XLSX.
