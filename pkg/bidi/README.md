# bidi

Pure-Blood, zero-unsafe Unicode Bidirectional (UAX #9) text reordering and Arabic contextual shaping (`caps: []`).

Designed for terminal and GPU UI packages (`pkg/ui`, `pkg/tui`, `pkg/terminal`) that need native Arabic/Hebrew RTL rendering alongside Latin and numbers.

## Features

- **Paragraph direction detection** (`detect_direction`, `is_rtl_text`) following UAX #9 P2/P3 first-strong rules.
- **BiDi level resolution and visual run reordering** (`resolve_line`, `reorder_visual`) with weak/neutral resolution, digit preservation in RTL, bracket mirroring, and combining-mark preservation.
- **Arabic contextual shaping** (`shape_arabic`) mapping Arabic letters to Unicode Presentation Forms-B (`Isolated`, `Final`, `Initial`, `Medial`), handling transparent Tashkeel diacritics and mandatory Lam-Alef ligatures (`لا`, `لأ`, `لإ`, `لآ`).
- **One-call visual pipeline** (`to_visual`) ready for display buffers.

## Example

```blood
let visual = bidi.to_visual("مرحبا Blood 2027 (اختبار)")
```
