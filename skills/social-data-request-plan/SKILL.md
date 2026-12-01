---
name: social-data-request-plan
description: >-
  Create a validated public social-data request plan from a user's research goal.
  Use when someone asks which social-data operation fits a task, which inputs it
  needs, or what a request would look like before spending API credits. Returns
  an offline preview with snapshot cost caveats; does not retrieve source data.
  Trigger with "plan a social-data request" or "preview a transcript request".
allowed-tools:
  - mcp__socialmediascraper__list_operations
  - mcp__socialmediascraper__describe_operation
  - mcp__socialmediascraper__preview_request
argument-hint: "[research goal and public source URL]"
version: 1.0.0
author: Rui Hua <rhua4070@gmail.com>
license: MIT
compatibility: >-
  Claude Code with the separately installed SocialMediaScraper local MCP adapter
  configured as socialmediascraper. Python 3.11+, Git and uv are required for
  that adapter. No API key or prepaid credits are needed for these three tools.
tags:
  - mcp
  - api
  - research
---

# Social-data request planning

This skill helps developers prepare one validated request before they authorize
any paid social-data retrieval.

## Overview

Turn a concrete research question into one checked request plan, keeping the
requested evidence, the operation schema and the cost estimate distinct. The
result is useful to a developer preparing an integration or an analyst checking
whether a public profile, post, comment or transcript task is supported.

Website: https://socialmediascraper.org/ . This skill uses the separate local
adapter's bundled OpenAPI snapshot. It does not use the hosted OAuth server's
six-tool vocabulary. A successful preview is not a successful source retrieval.

## Prerequisites

The user must already have configured the MIT local adapter as the MCP server
`socialmediascraper`. Its documented pinned installation is in the plugin
README. Installation downloads source and dependencies; the three planning
tools then work offline. Stop if any named tool is unavailable. Do not install
packages, change a user's configuration, add credentials or enable paid requests
as an incidental part of running this skill.

The bundled snapshot used for validation is version `2026-11-23.2`, with 197
operations. It can age. Check current documentation separately before a user
approves execution; do not treat an old snapshot price as a live quote.

No account, API key or prepaid credit is needed for planning. Keep secrets,
private account data and credentials out of sample parameters and output.

## Instructions

1. Restate the requested public evidence and the intended source. If the source,
   identifier or desired evidence is ambiguous, ask only for the missing input
   needed to choose one operation. Do not guess a private account identifier.
2. Call `mcp__socialmediascraper__list_operations` with a narrow task search and a
   bounded limit, such as 5. Use only exact operation IDs returned by that call.
   Explain an empty search rather than inventing an endpoint.
3. Call `mcp__socialmediascraper__describe_operation` for the selected exact ID.
   Read its required fields, alternatives, enum values and version metadata.
   Summarize unsupported fields or provider limits before preparing the request.
4. Collect only the schema's required inputs and the user's expressly requested
   optional fields. Ask for a missing required value; do not replace it with a
   fabricated real-world example and imply that it came from the user.
5. Prepare a unique 8–128-character idempotency key for this plan. Call
   `mcp__socialmediascraper__preview_request` with the selected operation, the
   validated parameters and the key. A preview constructs a request and does not
   send it. Do not follow or fetch the URL returned in the preview.
6. Return the structured plan below, including the snapshot caveat and any
   unresolved limitations. If preview validation fails, return the actual field
   problem and request a correction. Do not silently coerce ambiguous inputs.
7. Stop after the plan. Do not call `execute_request`, a hosted `query`, curl,
   a browser or another tool to obtain the underlying paid data. If the user
   asks for execution, explain that it is a separate approval and workflow.

The allowlist makes the intended tool scope explicit, but is not a claim that
an arbitrary host session has no other capabilities. Review the host's actual
tool permissions. Do not request broader permissions to finish a plan.

## Output

Return a readable explanation and the actual preview object, preserving exact
operation IDs, method, URL, body, idempotency key, estimated USD price, price
version and spec version where returned. Mark missing fields as unavailable
instead of fabricating them. Label the outcome `preview_only` in the explanation.

Include: the task the plan addresses; the source and inputs supplied by the
user; whether validation succeeded; snapshot and provider limitations; and a
statement that no source data was fetched or paid request made by this workflow.
Do not claim that a transcript exists merely because its request is valid.

## Error Handling

- Missing MCP tools: stop with the setup documentation link. Do not install a
  similarly named unverified npm or PyPI package.
- Empty catalog search: report no matching operation in the installed snapshot.
  Ask the user to narrow the source or consult current docs separately.
- Missing or invalid input: name the exact missing field or allowed enum value;
  ask for a correction and keep the failed plan distinct from a valid preview.
- Conflicting evidence: prefer the operation schema over assumptions. Preserve
  the discrepancy and do not substitute the hosted server's tool names.
- Timeout or tool failure: state that planning was not completed. This skill
  never retries an execution request because it never initiates one.
- Execution requested: stop at the boundary. Live retrieval can spend prepaid
  credits, each page can be billable, and uncertain outcomes need reconciliation.
  The local adapter defaults paid execution OFF and process budget to zero;
  process budgets reset on restart and are not account-wide spending limits.

## Examples

**Successful plan.** The user supplies a public video URL and asks for an English
YouTube transcript request plan. Search `transcript`, describe the returned
`youtube_transcript` operation, then preview with the user's URL, an explicitly
requested language only if supported, and a unique key. Return the JSON request
preview and the exact snapshot price, with no transcript text and no data fetch.
The public example URL in the README is a synthetic planning input, not evidence
that the video has a retrievable transcript.

**Missing input.** The user asks for a transcript but supplies no URL. Describe
the operation, identify its required URL and ask for it. Do not issue a preview
with a made-up target and call it the user's plan.

**Unsupported task.** The user requests posting a private-account message. Do
not turn this into a public data query. Report that this planning workflow does
not send social posts or access private accounts.

## Resources

- [Website](https://socialmediascraper.org/)
- [Local adapter and installation](https://github.com/aistudio12/socialmediascraper-mcp)
- [API documentation](https://socialmediascraper.org/docs/)
- [Hosted OAuth MCP, a separate integration](https://socialmediascraper.org/mcp/)
- [Current pricing](https://socialmediascraper.org/pricing/)
- [Privacy](https://socialmediascraper.org/privacy/)
- [Terms](https://socialmediascraper.org/terms/)

- [Recorded offline preview example](references/preview-example.json)
