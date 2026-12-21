## Overview

AxiVault Security MCP is an open-source Python 3.10+ Model Context Protocol server for developers and autonomous agents auditing Ethereum bytecode, MCP tool schemas, software supply chains and x402 payment challenges. The stdio server in the repository uses only the Python standard library and runs on Linux, macOS and Windows without API keys or accounts.

## Tools

- `audit_evm_bytecode_local`: offline Cancun and Pectra EVM bytecode disassembler that detects 23-byte `0xef0100` EIP-7702 delegations, extracts EIP-1967 proxy storage slots and 4-byte selectors, and flags `SELFDESTRUCT`, `DELEGATECALL`, `CALLCODE` and `ORIGIN` opcodes.
- `audit_mcp_tool_poisoning_local`: offline scanner for MCP `tools/list` payloads and JSONL transcripts that catches hidden bidirectional or zero-width Unicode characters, prompt-injection directives, credential path exfiltration and inline Base64 bloat.
- `audit_supply_chain_osv_epss_local`: vulnerability check combining OSV.dev advisories with FIRST.org EPSS 30-day exploitation probabilities across npm, PyPI, Cargo, Go and Maven packages.
- `preflight_x402_endpoint_local`: HTTP 402 `PAYMENT-REQUIRED` quote verifier with private-network SSRF blocking before an agent signs a USDC payment authorization.
- `discover_x402_apis` and `preview_x402_sample`: read-only helpers that fetch public manifest metadata and free sample previews from the project's hosted service.

## Licence and setup

The stdio server in https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit is released under the MIT licence and runs directly via `uvx --from git+https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit axivault-mcp-toolkit`.
