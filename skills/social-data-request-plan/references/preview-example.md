# Recorded preview and interpretation

The companion JSON was recorded from a real localhost MCP protocol call on
2026-11-30. The planning server uses the same offline request helper and pinned
OpenAPI snapshot as the separate local adapter. This fixture is documentation,
not a fresh data retrieval and not a transcript result.

Operation: youtube_transcript. Supplied sample: the public video URL in the
README. The preview returned method GET, the exact generated API URL, an
idempotency key, estimated USD amount, price version and spec version. A missing
URL was rejected in the same runtime check. Nothing followed the returned URL.

To interpret it, preserve the recorded versions and distinguish validation from
availability. The quoted snapshot amount may have changed; consult current
pricing before a separately authorized retrieval. The schema's live_status is
snapshot metadata and does not establish that this sample video has a transcript.

The plugin declares only operation discovery, schema inspection and preview.
Host-session permission isolation and LLM instruction following require separate
client evaluation; fixture presence does not prove either.
