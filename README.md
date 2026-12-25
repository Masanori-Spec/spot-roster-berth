# SpotRosterBerth

[配布ZIPをダウンロード](./SpotRosterBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Reconcile spot-color plate labels across restricted PDF print proofs, without conflating physically different inks.**

Jobs can use several aliases for the same intended ink, or reuse one label for different inks in separate documents. The user explicitly identifies each physical ink role; this tool assigns different approved canonical labels to the roles with minimum weighted renames. Identical alternate CMYK is required within a role, but does NOT prove two physical inks are identical. No automatic ink matching.

## Quick start
Python 3.10+ standard library planner; pypdf, Pillow, Ghostscript tiffsep and Poppler pdftoppm for native proof.

    python3 spot_roster_berth.py examples/print-kit.json decision.json
    python3 pdf_export.py fixture examples/print-kit.json source-proofs
    python3 pdf_export.py proof source-proofs examples/print-kit.json decision.json revised-proofs

Output folder: pdfs/, actual process/spot TIFF at 72/144dpi, RGB previews and audit. Original PDFs untouched. READY planning is not completion until native proof passes. This is a narrow, rectangle proof interchange format, not an arbitrary commercial PDF editor.

### Scan a supported existing set

    python3 pdf_export.py scan source-proofs inventory.json

Only supported PDF files with short unique ASCII filenames in input directory. The inventory includes document hashes and decoded stream hashes, old label, alternate signature and all page rectangles. Role is null until identified. Copy and edit roles (id and allowed names), each resource role, weight, locked. Do not edit original inventory fields, IDs, source/content hashes or rectangle ops.

    python3 spot_roster_berth.py edited-inventory.json reviewed.json
    python3 pdf_export.py apply source-proofs edited-inventory.json reviewed.json reviewed-proofs

Reconstructs a new PDF of the restricted subset. Decoded content-stream bytes and page MediaBox, resource keys, alternate function signature and all rectangle operators are preserved. The only semantic change is Separation name. Object numbers, xref, trailer and general metadata are not retained. This is not a redaction utility or general PDF roundtrip. Actual Ghostscript separations checked against reverse-order rectangle oracle, old aliases of each role united and compared to new canonical plate; process plate, composite CMYK and actual Poppler RGB preview must match. No failed or HOLD output.

## Format

schema spot-roster-berth-v1; name; roles (1–12, ≤18 globally unique allowed names); documents (1–12), each pages (1–12). Role id and allowed canonical names (1–8). ASCII letter first then ASCII letters/digits/dot/dash/underscore, max32 chars. Exact case-sensitive names; reserved All/None/process/device names excluded case-insensitively. Page size [w,h] 1–256 integer pt. spaces (1–12 per page) each key, old name, alternate [C,M,Y,K] integers 0–4 representing quarters, role id, weight1–20, locked Boolean. ≤256 total resource slots. Every space used. Rectangle [key,tint,x,y,width,height], tint0 or1, integer in-bounds, up to256 per page in painting order. Tint0 clears lower paint (opaque knockout).

One raw label with differing roles/signatures within a document is ambiguous and HOLD. Separate documents may reuse one label with different roles. All uses of a role must share exactly one alternate signature. Locked uses constrain role to old name. Distinct role labels assigned within approved candidates. Lex minimum weighted changed slots, changed slots, deterministic name vector in role order via exact bitmask DP. Unused/mismatched role or ambiguous source holds. If assignment impossible, Hall's deficiency witness gives a smallest-cardinality subset of roles requiring more distinct labels than available.

## Examples

- print-kit: two documents/three pages, three roles. Unique labels4→3, cross-role name conflicts Accent/Leaf2→0, extra aliases3→0. Five changed slots, weighted cost9. Green: Accent, red: Leaf, locked finish: Satin. All names synthetic. Overlapping and tint0 knockout rectangles.
- separate-roles: two distinct inks declared by user share same alternate CMYK; preserve distinct roles, one rename, cost2.
- same-role-zero: one alias merged, tint0 knockout verified. Missing all-blank spot plate treated as blank; nonblank required plate must exist.
- hall-hold: common singleton allowed name; lock-hold: incompatible locked old names; alternate-hold: same role with alternate mismatch; ambiguous-source: same raw label inconsistent within document.

## Profile/limits

Simple catalog /Type /Pages; each page /Type /Parent /MediaBox /Resources /Contents only, origin0 integer MediaBox and /ColorSpace resources only. Each [ /Separation /Name /DeviceCMYK function ], Type2 explicit Domain[0 1], C0[0 0 0 0], C1 quarter CMYK, N1 and no other function fields. Contents repeated q /Key cs tint scn x y w h re f Q. Default graphics state, opaque fill rectangles only. No overprint, DeviceN, transparency, images, strokes, text, transforms/clips, forms/annotations, rotation, output intent/ICC, encryption or arbitrary PDF. ≤12 distinct original spot labels per doc. No real press/ink-chemistry/spot-color/PDF-X or arbitrary renderer guarantee. Synthetic only.

Distinct from PlateOverBerth (process CMYK overprint), TrapMosaic (registration shifts): this plans **Separation resource labels** by explicit physical ink roles. No patent/newness claim. Original MIT, no external API/payment.

Primary [Adobe PDF Reference 1.7, Separation](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.7old.pdf#page=266), [Ghostscript tiffsep](https://ghostscript.readthedocs.io/en/gs10.04.0/Devices.html), [Ghostscript devices documentation](https://github.com/ArtifexSoftware/ghostpdl/blob/master/doc/src/Devices.rst). Replay: bash tests/verify_release.sh /tmp/spot-roster-new
