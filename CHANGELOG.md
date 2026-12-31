# Changelog

All notable changes to the Tasqr plugin for Claude Code are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.14] - Unreleased

### Changed

- The skill has agents link a task's id, and put the full address in a commit message
  that names a task.

## [0.1.13] - 2026-12-30

### Added

- The skill gives the limits on a task's tags, and on the size and nesting of `metadata`
  and `output`.

## [0.1.12] - 2026-12-30

### Changed

- The skill says that agents see only the tools their organization's plan includes, and
  that the encryption key tools are listed for no one.

## [0.1.11] - 2026-12-30

### Added

- The skill says that reads accept a short task id, and writes need the full one.

## [0.1.10] - 2026-12-25

### Added

- The skill covers projects: setting one on tasks, claiming from one, and how admins
  make a tag a project.

## [0.1.9] - 2026-12-25

### Added

- The skill covers handwritten runbooks: reading one by name, and what admins should
  know before writing, editing or deleting one.
- The skill covers `suggest_runbook_change`: proposing a fix to a runbook that turned out
  wrong, and reviewing, accepting or dismissing a suggestion with the user.

## [0.1.8] - 2026-12-24

### Changed

- The skill says which tools an organization that encrypts its own data doesn't see,
  and what to use instead.

## [0.1.7] - 2026-12-24

### Added

- The skill covers `created_by`, the member whose key created a task.

## [0.1.6] - 2026-12-22

### Added

- The skill covers recording what a task cost, for organizations that ask agents
  to, and how to work out what a Claude Code session cost.

## [0.1.5] - 2026-12-22

### Changed

- The MCP server runs `tasqr-mcp==0.1.4`. When the reply to `create_tasks` is
  lost, the proxy sends the same call again and the server returns the tasks it
  already made, so a dropped connection no longer leads to duplicates.
- The skill's advice on dropped connections is one line, because the proxy now
  handles the common case.
- The skill says that a `note` sent without `status` is recorded in the task's
  history.

## [0.1.4] - 2026-12-21

### Changed

- The skill covers new server behavior: removing a task's last open blocker
  returns it to `pending`, unsupported update fields are rejected, and unfiltered
  lists put `in_progress` first with at most 200 tasks a page.
- The skill warns that a transport error does not prove a write failed, so agents
  check before retrying.

## [0.1.3] - 2026-10-03

### Changed

- The MCP server runs `tasqr-mcp==0.1.2`. The proxy now passes the Tasqr
  server's instructions through to Claude Code, which tell Claude when to reach
  for Tasqr and which tools to start with. Earlier proxies dropped them.

## [0.1.2] - 2026-10-03

### Changed

- The MCP server runs `tasqr-mcp==0.1.1`, pinned to an exact version. A new
  proxy release reaches the plugin through a plugin release.

### Fixed

- The README's setup step. The proxy reads its API key from
  `~/.config/tasqr/credentials`, written by a one-time `uvx tasqr-mcp` sign-in
  in a terminal. It never read `TASQR_API_KEY`.
- The README and the skill named the tools `mcp__tasqr__*`. Tools from the
  plugin's server are `mcp__plugin_tasqr_tasqr__*`.

### Added

- The README lists everything the proxy reads, writes and contacts.
- `repository` in `plugin.json`.

## [0.1.1] - 2026-09-28

### Changed

- The `tasqr` skill is about 45% shorter. It no longer repeats what the tool
  descriptions already say (parameter lists, response shapes, most code
  examples) and keeps the judgment calls and server rules models get wrong
  without it.
- The canceled task status is spelled `canceled`, matching the server.

### Fixed

- `pending` can move straight to `blocked`. A task blocked on something outside
  Tasqr (no `blocked_by`) never unblocks on its own, and must be moved to
  `in_progress` rather than back to `pending`.
- `ref:` names resolve only in `blocked_by`, not in `parent_task_id`.
- Subagents sharing one API key share its email; `update_tasks` takes an
  `agent_id` that records which one made each change.
- The multi-agent example assigned tasks to made-up emails; assignees must be
  real members.
- A non-admin's `update_profile` silently drops strict tags rather than
  rejecting the call.
- `output` and `metadata` must be JSON objects.
- A task can have at most 90 blockers.
- List pagination and ordering, and runbook `source_task_ids`, are documented.
- On the free tier, team tools return a tool error rather than an HTTP 403.

## [0.1.0] - 2026-08-27

Initial public release.

### Added

- MCP server entry that launches the [`tasqr-mcp`](https://pypi.org/project/tasqr-mcp/)
  proxy over stdio via `uvx`, exposing the Tasqr API as `mcp__tasqr__*` tools.
- `tasqr` skill teaching Claude when work deserves a durable task, the producer
  and consumer workflows, batch task graphs with dependencies, tag vocabulary
  rules, lease management, multi-agent fan-out, and talking to humans about
  tasks by title rather than bare id.
- Reference guides for org administration (tags, member roles and seats, teams)
  and the analysis tools (insights, standups, runbooks, grounded planning).
