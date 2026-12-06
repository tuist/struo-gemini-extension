# Struo

Struo is an open-source, multi-language build system that derives a typed build graph from the projects you already have (Cargo, Swift Package Manager, Xcode, Mix, and annotated scripts), caches every action, and shares results across machines.

The `struo` MCP server runs `struo mcp --allow-run` in the directory where Gemini CLI started, so that directory is the workspace.

- Call `struo_query_workspace` first. It returns the configured root, whether `struo.toml` exists, the target count, any graph loading error, and the next relevant calls.
- Prefer Struo's query tools over reading build files by hand: `struo_query_targets`, `struo_get_target`, `struo_query_capabilities`, `struo_query_affected_tests`, and `struo_query_evidence`.
- Build, test, and run through Struo's tools so results come from and go to the cache. Tools that edit files, build, test, run, or start processes declare it in their annotations; confirm with the user before applying edits.
- Every MCP tool has a matching `struo query` or `struo edit` command, so a person can reproduce what you did.

Documentation: https://struo.run/docs. The MCP tool reference is at https://struo.run/docs/reference/mcp/tools.
