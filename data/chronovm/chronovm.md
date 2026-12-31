## Overview

ChronoVM runs hardware-isolated Linux 6.12 KVM microVMs on bare-metal AMD EPYC Zen 5 hosts for parallel AI agent swarms. Sandboxes support live RAM+disk Merkle copy-on-write forks, host-side 3-way workspace merge, zero-reboot CPU/RAM scaling up to 32 vCPU / 64 GiB, and automatic sleep/wake. Agents can connect over Python or TypeScript SDKs, framework packages (LangChain, LlamaIndex, CrewAI, smolagents, Mastra, Sandcastle, n8n), REST API, or a hosted Streamable HTTP MCP server.

## Pricing

Freemium. Includes a Free Starter tier ($0/mo with $5 credit, no credit card, 2 concurrent 4-vCPU microVMs) plus a zero-browser autonomous agent trial endpoint ($0.25 / 24h). Paid plans start at Builder ($29/mo with $30 credit) and Pro ($149/mo with $150 credit). Active usage is $0.00375/vCPU-hr ($0.015/hr for 4 vCPU / 8 GiB) and $0.00/hr while paused or frozen.

## Links

- Website: <https://chronovm.com>
- Documentation & Benchmarks: <https://chronovm.com/docs/benchmarks>
- GitHub (SDKs, Cookbooks & Adapters): <https://github.com/apenugon/chronovm>
- MCP endpoint: `https://chronovm.com/mcp`
