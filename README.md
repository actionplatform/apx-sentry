<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">apx-sentry</h1>

<p align="center">
  <strong>Sentry access and post-deploy errors, inside Action Platform.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/apx-sentry/"><img alt="PyPI" src="https://img.shields.io/pypi/v/apx-sentry?style=flat-square&logo=pypi&logoColor=white&color=2ea44f"></a>
  <a href="https://github.com/actionplatform/apx-sentry/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/actionplatform/apx-sentry?style=flat-square&logo=github&color=2ea44f"></a>
  <a href="https://github.com/actionplatform/apx-sentry/actions/workflows/code-quality.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/actionplatform/apx-sentry/code-quality.yml?branch=master&style=flat-square&label=ci"></a>
  <a href="https://github.com/actionplatform/apx-sentry/blob/master/LICENSE"><img alt="License" src="https://img.shields.io/pypi/l/apx-sentry?style=flat-square&color=blue"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-%E2%89%A53.11-3776ab?style=flat-square&logo=python&logoColor=white">
</p>

---

After a release, the question is "what broke?"; before it, "who can see our Sentry?". **apx-sentry** is the [Action Platform](https://github.com/actionplatform/action-platform) plugin that answers both: the access provider the core's access engine drives, and two read-only tools over issues — the ones first seen in a release, and the unresolved ones since a deploy. `apx-` is the prefix every Action Platform extension carries.

## What you get

- **Access management.** Organization and team membership next to the other services, through the core's `access_audit`, `access_who`, `access_sync`, `access_grant`, `access_revoke` and `access_offboard`. Changes are dry runs until applied. See [Access](#access).
- **No pasted token on a hosted platform.** Access uses the organization's Sentry connection (**Settings → Services → Connect Sentry**, core 0.34 or later). See [The Sentry connection](#the-sentry-connection).
- **Two read-only issue tools.** `sentry_release_issues` and `sentry_latest_errors`, also as `action-platform sentry release-issues|latest-errors`. See [Tools](#tools).

## Install

```bash
action-platform plugin install sentry
export AP_SENTRY_ORG=… AP_SENTRY_TOKEN=…     # or Plugins → Sentry → Configure on the platform
action-platform sentry release-issues web web@1.4.0
action-platform sentry latest-errors web 2026-11-24T14:30:00Z
```

The access capability runs where the core runs service access: on a hosted platform whose API image carries this plugin, with the options filled under **Plugins** for the organization. It needs no pasted token there: it uses the organization's Sentry connection (**Settings → Services → Connect Sentry**, core 0.34 or later). The tools and commands run on the machine that installed it.

## Access

With `org` set, the core's access tools (`access_audit`, `access_who`, `access_sync`, `access_grant`, `access_revoke`, `access_offboard`) read and change Sentry next to the other services. Accounts are member emails.

| Resource | Levels, lowest first |
|---|---|
| `org` | `member`, `billing`, `admin`, `manager`, `owner` |
| `team/<slug>` | `contributor`, `admin` |

- A member's organization role comes from `orgRole`; a team member's role from `teamRole` (a team member without one is a `contributor`).
- Adding a member sends Sentry's invitation email; the member counts as granted while the invitation is pending.
- The last owner of the organization is never removed or demoted.
- Reads follow Sentry's `Link: rel="next"` paging through every page of members, teams and team members.
- Changes are dry runs until the core's tools are told to apply.

## Tools

Read-only. MCP tools are `sentry_<name>`; each is also `action-platform sentry <name>` with dashes. Both return, per issue: `id`, `short_id`, `title`, `culprit`, `level`, `status`, `count` (events), `users`, `first_seen`, `last_seen`, `permalink`, `project`.

| Tool | Does |
|---|---|
| `sentry_release_issues(project, release, period="30d", limit=25)` | Issues first seen in a release of a project, newest first (`firstRelease:"<release>"` on the organization's issues, sorted by first seen). `period` is how far back Sentry looks. |
| `sentry_latest_errors(project, since, limit=25)` | Unresolved issues of a project with events from `since` (ISO 8601, e.g. the deploy's time) until now, most recently seen first. |

`project` is the project's slug; `limit` is at most 100. A `since` with an offset is converted to UTC.

## Options

An organization fills them in under Plugins → Sentry → Configure; on a machine the tools read `AP_SENTRY_<KEY>` first, then the plugin's options file. Access reads the options and the platform's Sentry connection only.

| Option | |
|---|---|
| `org` | Organization slug. Access is off while it is empty. |
| `token` | Secret, optional on a hosted platform: when empty, access uses the organization's Sentry connection. A personal or internal integration token otherwise. |
| `url` | Only for a self-hosted Sentry; empty means `https://sentry.io`. |

### The Sentry connection

On a hosted platform (core 0.34 or later) set only `org`, then **Settings → Services → Connect Sentry** with a Sentry account that is a Manager or Owner of the organization. The platform asks Sentry for the scopes this plugin declares — `org:read`, `member:admin`, `team:write` — keeps the token sealed and refreshes it before it expires. A connection that lacks one of them fails the audit with the missing scope; *Reconnect Sentry* grants it. Connecting needs the platform's Sentry OAuth app once (Sentry → User settings → API → Applications, Confidential, the callback URL the platform shows). The token option, when set, wins over the connection. The issue tools (`sentry_*`, `action-platform sentry …`) run on a machine and still read a token from `AP_SENTRY_TOKEN` or the options file.

### Token scopes

| For | Scopes |
|---|---|
| Reading access | `member:read`, `team:read`, `org:read` |
| Changing access | `member:admin`, `team:write`, `org:read` |
| The issue tools | `project:read`, `event:read` |

## Develop

```bash
pip install -e ".[dev]"
ruff check . && ruff format --check . && pytest -q
```

Tests run without a network against `tests/fake.py`, which answers only the routes and fields Sentry's [API reference](https://docs.sentry.io/api/) documents. `tests/live/` reads a real Sentry and changes nothing:

```bash
AP_SENTRY_LIVE=1 AP_SENTRY_ORG=… AP_SENTRY_TOKEN=… AP_SENTRY_PROJECT=<slug> AP_SENTRY_RELEASE=<version> pytest tests/live
```

## How it fits in Action Platform

[Action Platform](https://github.com/actionplatform/action-platform) turns scaffold, CI, versioning and deploy into one set of verbs on a CLI, a web app and an MCP server, with roles and scoped tokens on every operation. This plugin adds Sentry to its access engine and gives agents and the terminal a way to read what a release or a deploy shipped. It is listed in [plugins-index](https://github.com/actionplatform/plugins-index); [apx-example](https://github.com/actionplatform/apx-example) is the template for writing another plugin.

## Contributing

Git-flow branches (`<kind>/<issue>-slug`), Conventional Commits and one pull request per change, as in the [main repository's guide](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md). Rules for contributors and agents are in [`AGENTS.md`](AGENTS.md); see [Develop](#develop) for the test setup.

## License

Apache 2.0 — see [LICENSE](LICENSE).
