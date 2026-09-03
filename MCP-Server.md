# FullCalendar Vaadin MCP Server — discontinued

**The FullCalendar Vaadin MCP server has been shut down and removed from the project (September 2026).**
The endpoint `https://v-herd.eu/vaadin-fullcalendar-mcp/mcp` is no longer served. If you have it in a
`.mcp.json`, `claude_desktop_config.json` or a project `CLAUDE.md`, remove that entry.

## Why

The server was a small Node.js service, and its npm dependency tree produced a steady stream of
security advisories — every one of which had to be triaged and patched. Since the server did nothing
but re-serve this wiki in a machine-readable form, that maintenance burden was out of proportion to
what it added.

## What to use instead

Nothing is lost: the wiki was always the source of truth the server extracted from. Point your AI
assistant at it directly:

- [Getting Started](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Getting-Started) — Maven coordinates and first calendar
- [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features) — feature overview
- [Samples](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Samples) — code examples
- [Migration guides](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guides) and [Release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes)
- [FAQ](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FAQ) and [Known Issues](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Known-Issues)

Most assistants read a URL you give them. For a project-level setup, linking these pages from your
own `CLAUDE.md` (or equivalent) works as well as the MCP server did.
