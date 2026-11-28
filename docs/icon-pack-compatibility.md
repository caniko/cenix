# Installed icon-pack compatibility

Supported: legacy icon-pack discovery intents declared in the manifest, static
`appfilter.xml` component mappings and `drawable.xml` icon catalogs, in `res/xml`
or assets. Cenix expands relative activity classes but never uses an activity mapping
as a package-wide fallback. For duplicate mappings, the first entry wins.

Search and select any parsed catalog entry, with recycled asynchronous previews
and no 100/400-icon UI truncation. Reset does not require the previous
pack to remain installed. Missing resources fall back to the ordinary app icon.
Package, appearance and selection changes invalidate the renderer caches.

Bounds: 4 MiB per asset XML, 50,000 items and 200,000 parser events per XML, depth 8,
32 attributes per element, bounded ASCII resource names, no DOCTYPE. Oversized or
malformed catalogs fail closed instead of offering a truncated list.
Cenix checks raster bounds and samples raster resources. The picker decodes off
the UI thread and caches previews of at most 256×256 in an 8 MiB cache.
XML drawables cannot be pre-sized. If inflation exhausts resources, Cenix drops
the preview cache and shows the ordinary app icon instead of crashing HOME.

Not implemented: masks/background composition, dynamic calendar dates or clock hands.
This release does not require them; static mappings and normal icon fallback
remain available. Cenix imports no executable code or artwork from packs.

`IconPackXmlTest` covers activity mappings, catalogs beyond the former limit, search,
malformed XML, excessive depth and DOCTYPE rejection. Representative real-pack/device
visual compatibility and hostile drawable-resource stress testing remain unqualified.
