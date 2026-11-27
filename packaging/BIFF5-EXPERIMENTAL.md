# BIFF5 experimental build

Unofficial, unsigned Windows x64 build from YouLop009/gridcraft. This is not an official
GridCraft release. It adds the first BIFF5 reader increment from craft-libs PR #3833.

Run GridCraft-BIFF5-Experimental.exe, open the old .xls file, and save to a new .xlsx file.
Keep the source workbook. The existing importer uses Save As; it does not write .xls.

Reads single-byte Windows/DOS/Mac Roman text, numbers, cached results, cell formats and
common formulas. Unsupported formula tokens keep their cached results with a warning.
BIFF5 encryption, multibyte code pages, defined names/named styles, drawings/comments,
array constants and name/external/3-D formula tokens are not supported in this increment.
The original reported workbook has not yet been tested.

Source: https://github.com/YouLop009/gridcraft/tree/experimental/biff5-windows
Upstream proposals: storytold/craft-libs#3833 and storytold/gridcraft#4833.
The experimental dependency override and build workflow are outside the upstream PR.
