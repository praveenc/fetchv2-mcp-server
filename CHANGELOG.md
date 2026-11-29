# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.0] - 2026-11-29

### Added

- `fetch` asks the user before it fetches a page that `robots.txt` disallows, when the MCP client supports form elicitation. Accept fetches the page. Decline or cancel returns a normal "Not fetched" result (#5).
- `fetch_llms_txt` with `include_content=True` asks the user before it fetches more than 10 linked pages. Decline or cancel returns only the index and a `fetch_batch` hint (#5).
- Kiro Power packaging in the Agent Plugins format: `plugin.json`, `mcp.json`, and four Agent Skills in `skills/` (`discover-and-batch`, `paginate-long-pages`, `llms-txt-index`, `robots-and-safety`) (#6).
- Each skill description has a "Do not use" clause, so agents do not load a skill for near-miss requests (#7).
- README flowchart of how `fetch` decides, and a "Use as a Kiro Power" section (#5, #6).

### Notes

- Clients without form elicitation keep the 2.1.0 behavior: the same `robots.txt` error, and `fetch_llms_txt` fetches all pages.
- Kiro CLI in headless mode (`--no-interactive`) supports elicitation but cancels every prompt. A `robots.txt`-blocked fetch then returns "Not fetched". Use `bypass_robots_txt=true` only for a URL the user asked for.
- The private network guard never asks the user. Only `FETCHV2_ALLOW_PRIVATE_NETWORKS` changes it.
- Tool names, parameters, and defaults do not change.

## [2.1.0] - 2026-11-16

### Changed

- **Behavior change:** all tools now refuse private and local addresses by default. Set `FETCHV2_ALLOW_PRIVATE_NETWORKS=1` to restore the old behavior.
- **Behavior change:** responses over 5 MB are truncated, or refused when `Content-Length` is over 5 MB.

### Security

- Refuse requests to loopback, private, link-local (including cloud metadata), unspecified, multicast, shared, and reserved addresses, for IPv4 and IPv6. The check runs on every redirect hop and on the `robots.txt` request.
- Add the `FETCHV2_ALLOW_PRIVATE_NETWORKS=1` environment variable to allow local and private hosts. The guard is on by default.
- Limit each response body to 5 MB. Refuse a larger `Content-Length` early, and cut a streamed body at the limit with a `Truncated` comment.

## [1.1.0] - 2025-12-05

### Added

- `fetch_llms_txt` tool - Parse and fetch LLM-friendly documentation from llms.txt files
- Support for the [llms.txt](https://llmstxt.org) specification
- `include_content` parameter to explicitly fetch all linked pages in one request
- Automatic resolution of relative URLs to absolute URLs (handles Raycast-style paths)

### Notes

- By default, only the llms.txt index is fetched — linked .md files are NOT downloaded
- Set `include_content=True` to fetch all linked documentation pages

## [1.0.1] - 2025-12-04

### Changed

- Improved README with one-click install buttons for Cursor and VS Code
- Added Prerequisites section
- Added Basic Usage section with example prompts
- Converted tool parameters to tables for better readability
- Added Windows config location for Claude Desktop

## [1.0.0] - 2025-12-04

### Added

- Initial release
- `fetch` tool - Single URL fetching with Trafilatura extraction
- `fetch_multiple` tool - Batch fetch up to 10 URLs
- `extract_links` tool - Link discovery with regex filtering
- `fetch_manual` prompt - User-initiated fetch bypassing robots.txt
- `research_topic` prompt - Research helper
- Robots.txt compliance with graceful timeout handling
- Pagination support via `start_index` parameter
- Automatic markdown URL detection (.md, .markdown, .mdx)
- Metadata extraction (title, author, date)
