# Marcin Kulakowski

I build tools that help data teams see how their platforms behave when something goes wrong: a lost server, a stalled pipeline, a query that quietly got expensive.

Most of my work is with ClickHouse, Snowflake, Postgres and Apache Iceberg.

## Start here: ClickHouse Resilience Lab

**Will your ClickHouse design survive losing a server or a site?**

The [ClickHouse Resilience Lab](https://github.com/mkulakowski2/clickhouse-resilience-lab) starts a real replicated cluster on your Mac, kills parts of it, repairs it, and checks that the data is still correct.

It also includes a quick check of whether a layout survives losing any one zone. That part runs on Linux too, and you can add it to a pull request.

- **Its claims come with a check.** The lab includes the commands that test what its README says.
- **Its limits are written down.** The README says what the drills do not prove.
- **It uses synthetic data only.**

*For platform and reliability engineers.*

## Data Platform Ops Skills

**How can an AI agent help run your data platform safely?**

[Data Platform Ops Skills](https://github.com/mkulakowski2/data-platform-ops-skills) is a set of six skills for AI coding agents: incident triage, postmortems, Iceberg decisions, Postgres migrations, Snowflake reviews and ClickHouse reviews. Every bundled query is read-only.

*For data engineers who use AI agents such as Claude Code.*

## Also

- [clickhouse-architecture-advisor](https://github.com/ClickHouse/agent-skills/pull/19), a skill I contributed to ClickHouse's official agent skills
- [Account Intelligence OS](https://github.com/mkulakowski2/account-intelligence-os), a blueprint for account research with AI agents

Questions and corrections are welcome: open an issue on the project it concerns.

<sub>These are personal projects, not official products of any company named here.</sub>
