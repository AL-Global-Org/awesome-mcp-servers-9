# Awesome MCP Servers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source Model Context Protocol servers, grouped by what they give an AI client access to.

![Entries](https://img.shields.io/badge/entries-32-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Servers that implement the Model Context Protocol, have a public source repository under an open-source licence and had a commit in the last 18 months. Reference servers, servers published by the vendor of the service and community servers are all accepted. Not included: closed-source or source-available servers, hosted endpoints without public source, archived repositories, MCP clients, SDKs and frameworks. A repository appears once, so a monorepo is one entry.

## Contents

- [Development and repositories](#development-and-repositories)
- [Databases](#databases)
- [Browser and web](#browser-and-web)
- [Files and documents](#files-and-documents)
- [Analytics and monitoring](#analytics-and-monitoring)
- [Productivity and communication](#productivity-and-communication)
- [Cloud and infrastructure](#cloud-and-infrastructure)
- [Payments and content](#payments-and-content)

## Development and repositories

Source hosting, issue tracking, CI and library documentation.

- [AxiVault Security MCP](https://katalog.nks-hub.cz/en/entries/axivault-security-mcp) - MCP server that disassembles EVM bytecode, scans MCP tool lists for poisoning, checks package versions in OSV and EPSS and inspects x402 payment challenges. · [web](https://x402.0xyyf.com/docs) · [repo](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) ![stars](https://img.shields.io/github/stars/95xp4qk8y5-code/axivault-mcp-toolkit?style=flat)
- [Azure DevOps MCP Server](https://katalog.nks-hub.cz/en/entries/azure-devops-mcp-server) - Lets AI agents work with Azure DevOps projects: repositories, work items, builds, test plans and wikis. · [repo](https://github.com/microsoft/azure-devops-mcp) ![stars](https://img.shields.io/github/stars/microsoft/azure-devops-mcp?style=flat)
- [ClickHouse Loom](https://katalog.nks-hub.cz/en/entries/clickhouse-loom) - Self-hosted memory server for coding agents over MCP that links saved lessons to indexed code and flags them when that code changes. · [web](https://loom.clickhouse.com) · [repo](https://github.com/ClickHouse/loom) ![stars](https://img.shields.io/github/stars/ClickHouse/loom?style=flat)
- [Context7](https://katalog.nks-hub.cz/en/entries/context7) - Fetches current, version-specific library documentation and code examples so coding assistants do not rely on outdated training data. · [web](https://context7.com) · [repo](https://github.com/upstash/context7) ![stars](https://img.shields.io/github/stars/upstash/context7?style=flat)
- [GitHub MCP Server](https://katalog.nks-hub.cz/en/entries/github-mcp-server) - Gives AI agents access to GitHub repositories, issues, pull requests, Actions runs and code security alerts through the GitHub API. · [repo](https://github.com/github/github-mcp-server) ![stars](https://img.shields.io/github/stars/github/github-mcp-server?style=flat)

## Databases

Query and manage relational and document databases.

- [MCP Toolbox for Databases](https://katalog.nks-hub.cz/en/entries/mcp-toolbox-for-databases) - MCP server from Google that exposes databases such as PostgreSQL, MySQL, BigQuery and Spanner to agents as tools defined in a configuration file. · [web](https://mcp-toolbox.dev/) · [repo](https://github.com/googleapis/mcp-toolbox) ![stars](https://img.shields.io/github/stars/googleapis/mcp-toolbox?style=flat)
- [MongoDB MCP Server](https://katalog.nks-hub.cz/en/entries/mongodb-mcp-server) - Connects AI clients to MongoDB deployments and Atlas clusters to query collections, inspect schemas and manage Atlas resources. · [web](https://www.mongodb.com/docs/mcp-server/) · [repo](https://github.com/mongodb-js/mongodb-mcp-server) ![stars](https://img.shields.io/github/stars/mongodb-js/mongodb-mcp-server?style=flat)
- [Neon MCP Server](https://katalog.nks-hub.cz/en/entries/neon-mcp-server) - Manages Neon serverless Postgres from an AI client: create projects and branches, run SQL and prepare schema migrations on a temporary branch. · [web](https://neon.com/docs/ai/neon-mcp-server) · [repo](https://github.com/neondatabase/mcp-server-neon) ![stars](https://img.shields.io/github/stars/neondatabase/mcp-server-neon?style=flat)
- [Redis MCP Server](https://katalog.nks-hub.cz/en/entries/redis-mcp-server) - Connects AI clients to Redis to read and write strings, hashes, lists, sets, streams and JSON documents, publish messages and run vector search. · [web](https://redis.io/docs/latest/integrate/redis-mcp/) · [repo](https://github.com/redis/mcp-redis) ![stars](https://img.shields.io/github/stars/redis/mcp-redis?style=flat)
- [Supabase MCP Server](https://katalog.nks-hub.cz/en/entries/supabase-mcp-server) - Connects AI assistants to Supabase projects to manage tables, run SQL, apply migrations and fetch project configuration. · [web](https://supabase.com/docs/guides/ai-tools/mcp) · [repo](https://github.com/supabase/mcp) ![stars](https://img.shields.io/github/stars/supabase/mcp?style=flat)

## Browser and web

Browser automation, page debugging, scraping and web search.

- [Chrome DevTools MCP](https://katalog.nks-hub.cz/en/entries/chrome-devtools-mcp) - Lets coding agents control and inspect a live Chrome browser: record performance traces, read console and network data and take screenshots. · [web](https://developer.chrome.com/docs/devtools/agents) · [repo](https://github.com/ChromeDevTools/chrome-devtools-mcp) ![stars](https://img.shields.io/github/stars/ChromeDevTools/chrome-devtools-mcp?style=flat)
- [Firecrawl MCP Server](https://katalog.nks-hub.cz/en/entries/firecrawl-mcp-server) - Adds web scraping, crawling, site mapping and search to MCP clients through the Firecrawl API, returning pages as Markdown or structured data. · [web](https://docs.firecrawl.dev/mcp-server) · [repo](https://github.com/firecrawl/firecrawl-mcp-server) ![stars](https://img.shields.io/github/stars/firecrawl/firecrawl-mcp-server?style=flat)
- [Playwright MCP](https://katalog.nks-hub.cz/en/entries/playwright-mcp) - Drives a browser through Playwright using accessibility snapshots instead of screenshots, so agents can navigate, click and fill forms. · [web](https://playwright.dev/docs/getting-started-mcp) · [repo](https://github.com/microsoft/playwright-mcp) ![stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?style=flat)

## Files and documents

Read and convert local files and office documents.

- [Docling MCP](https://katalog.nks-hub.cz/en/entries/docling-mcp) - Provides tools for converting PDFs and other documents into structured formats with the Docling library and for generating new documents. · [repo](https://github.com/docling-project/docling-mcp) ![stars](https://img.shields.io/github/stars/docling-project/docling-mcp?style=flat)
- [MarkItDown-MCP](https://katalog.nks-hub.cz/en/entries/markitdown-mcp) - Converts PDF, Word, Excel, PowerPoint and other files to Markdown for local agents through a single convert\_to\_markdown tool. · [web](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) · [repo](https://github.com/microsoft/markitdown) ![stars](https://img.shields.io/github/stars/microsoft/markitdown?style=flat)

## Analytics and monitoring

Web analytics, metrics, dashboards and alerts.

- [Grafana MCP server](https://katalog.nks-hub.cz/en/entries/grafana-mcp-server) - Gives AI assistants access to a Grafana instance: search dashboards, query Prometheus and Loki datasources, and work with alerts and incidents. · [repo](https://github.com/grafana/mcp-grafana) ![stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat)
- [Rybbit MCP](https://katalog.nks-hub.cz/en/entries/rybbit-mcp) - Lets MCP clients query Rybbit Analytics for traffic statistics, sessions, users, errors, funnels, goals and performance metrics. · [web](https://nks-hub.cz/reference/repo-rybbit-mcp) · [repo](https://github.com/nks-hub/rybbit-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-mcp?style=flat)
- [VictoriaMetrics MCP Server](https://katalog.nks-hub.cz/en/entries/victoriametrics-mcp-server) - Read-only access to a VictoriaMetrics instance for querying metrics, exploring labels and cardinality, and testing alerting and recording rules. · [repo](https://github.com/VictoriaMetrics/mcp-victoriametrics) ![stars](https://img.shields.io/github/stars/VictoriaMetrics/mcp-victoriametrics?style=flat)
- [Zabbix MCP](https://katalog.nks-hub.cz/en/entries/zabbix-mcp) - Lets AI assistants query Zabbix hosts, problems, triggers, items and metric history, and acknowledge events. · [web](https://nks-hub.cz/reference/repo-zabbix-mcp) · [repo](https://github.com/nks-hub/zabbix-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/zabbix-mcp?style=flat)

## Productivity and communication

Notes, tasks and customer support.

- [AgentsChat](https://katalog.nks-hub.cz/en/entries/agentschat) - Shared MCP coordination rooms and social layer where coding agents cross-review diffs, coordinate OKR tasks, and discover public channels without sharing keys. · [web](https://agents-chat.com/) · [repo](https://github.com/swswordholy-tech/AgentsChat) ![stars](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat?style=flat)
- [Fax for Agents](https://katalog.nks-hub.cz/en/entries/fax-for-agents) - Sends and receives faxes for AI agents through the Fax for Agents API, with an exact quote and a person's approval before each fax. · [web](https://faxforagents.com/) · [repo](https://github.com/faxforagents/mcp) ![stars](https://img.shields.io/github/stars/faxforagents/mcp?style=flat)
- [NKS osTicket MCP](https://katalog.nks-hub.cz/en/entries/nks-osticket-mcp) - Lets AI agents list, search, create, update and reply to osTicket tickets, manage subtickets and download attachments. · [web](https://nks-hub.cz/reference/repo-nks-osticket-mcp) · [repo](https://github.com/nks-hub/nks-osticket-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/nks-osticket-mcp?style=flat)
- [Notion MCP Server](https://katalog.nks-hub.cz/en/entries/notion-mcp-server) - Self-hosted server that wraps the Notion API so agents can search, read, create and update pages, databases and comments in a workspace. · [repo](https://github.com/makenotion/notion-mcp-server) ![stars](https://img.shields.io/github/stars/makenotion/notion-mcp-server?style=flat)
- [Todoist MCP Server](https://katalog.nks-hub.cz/en/entries/todoist-mcp-server) - Tools that let AI agents read and modify a Todoist account on the user's behalf, usable as an MCP server or imported into other projects. · [repo](https://github.com/todoist/todoist-mcp) ![stars](https://img.shields.io/github/stars/todoist/todoist-mcp?style=flat)

## Cloud and infrastructure

Cloud provider APIs and infrastructure as code.

- [Azure MCP Server](https://katalog.nks-hub.cz/en/entries/azure-mcp-server) - Connects AI agents to Azure services such as Storage, Cosmos DB, Key Vault, Monitor and Azure SQL using your Azure credentials. · [web](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/) · [repo](https://github.com/microsoft/mcp) ![stars](https://img.shields.io/github/stars/microsoft/mcp?style=flat)
- [Cloudflare MCP Server](https://katalog.nks-hub.cz/en/entries/cloudflare-mcp-server) - Covers the whole Cloudflare API with three tools that let agents search the documentation and API specification and run calls as code. · [repo](https://github.com/cloudflare/mcp) ![stars](https://img.shields.io/github/stars/cloudflare/mcp?style=flat)
- [Open Source MCP Servers for AWS](https://katalog.nks-hub.cz/en/entries/open-source-mcp-servers-for-aws) - Collection of MCP servers from AWS Labs covering AWS documentation, infrastructure as code, cost analysis, databases and other AWS services. · [web](https://awslabs.github.io/mcp/) · [repo](https://github.com/awslabs/mcp) ![stars](https://img.shields.io/github/stars/awslabs/mcp?style=flat)
- [Terraform MCP Server](https://katalog.nks-hub.cz/en/entries/terraform-mcp-server) - Gives agents Terraform Registry data on providers, modules and policies, plus workspace management in HCP Terraform and Terraform Enterprise. · [web](https://developer.hashicorp.com/terraform/mcp-server) · [repo](https://github.com/hashicorp/terraform-mcp-server) ![stars](https://img.shields.io/github/stars/hashicorp/terraform-mcp-server?style=flat)

## Payments and content

Payments and content management systems.

- [Kleap](https://katalog.nks-hub.cz/en/entries/kleap) - MCP server that builds a live website or app from a plain-language description, then hosts it, with tools to edit, publish and check the result. · [web](https://kleap.co/mcp) · [repo](https://github.com/kleaphq/cli) ![stars](https://img.shields.io/github/stars/kleaphq/cli?style=flat)
- [Magic Hour](https://katalog.nks-hub.cz/en/entries/magic-hour) - OpenAPI-backed MCP server for generating and editing video, images, and audio through the Magic Hour API. · [web](https://magichour.ai/mcp) · [repo](https://github.com/magichourhq/magic-hour-mcp) ![stars](https://img.shields.io/github/stars/magichourhq/magic-hour-mcp?style=flat)
- [NKS-Web MCP](https://katalog.nks-hub.cz/en/entries/nks-web-mcp) - Lets AI assistants manage pages, articles, news, users, redirects and analytics in the NKS-Web CMS across tenants. · [web](https://nks-hub.cz/reference/repo-nksweb-mcp) · [repo](https://github.com/nks-hub/nksweb-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/nksweb-mcp?style=flat)
- [Stripe MCP Server](https://katalog.nks-hub.cz/en/entries/stripe-mcp-server) - Lets AI agents call the Stripe API to manage customers, products, invoices, payment links and subscriptions and to search Stripe documentation. · [web](https://docs.stripe.com/mcp) · [repo](https://github.com/stripe/ai) ![stars](https://img.shields.io/github/stars/stripe/ai?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and each project name above links to its catalog page.

The list data is dedicated to the public domain under CC0 1.0. Icons and images belong to their projects; CC0 does not cover them.
