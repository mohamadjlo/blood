# stream

Pure-Blood, zero-unsafe, bounded-memory streaming codecs and archive writers (`caps: []`).

## Components

- **`NdjsonDecoder`**: Incremental line/NDJSON decoder supporting arbitrary chunk splits (down to 1 byte), `\r\n` normalization, `max_line_bytes`, `max_records`, and typed `@derive(std.Json)` decoding.
- **`JsonArrayDecoder`**: Incremental top-level JSON array (`[item1, item2, ...]`) decoder yielding each item as it completes, with strict `max_item_bytes` and `max_items` bounds.
- **`ZipWriter`**: Streaming ZIP writer emitting APPNOTE bit-3 data-descriptor entries (`Stored` and `Deflated`) directly into an output sink without buffering archive payloads in memory, compatible with `pkg/zip`.
