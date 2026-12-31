# aos-client-sdk Repository Specification

**Version**: 1.1.0  
**Status**: Active  
**Last Updated**: 2026-12-31

## Overview

`aos-client-sdk` is the application framework and Python SDK for building **Azure Functions apps** powered by the **Agent Operating System (AOS)**. Client applications use this SDK to define business workflows, communicate with AOS via HTTP and Azure Service Bus, handle authentication, register with AOS for infrastructure provisioning, and deploy to Azure — while staying focused on business logic.

## Scope

- Repository role in the AOS ecosystem
- Technology stack, package layout, and coding patterns
- Testing and validation workflows
- Key design principles for contributors

## Repository Role

| Concern | Owner |
|---------|-------|
| SDK / framework: `AOSApp`, `AOSClient`, `AOSAuth`, `AOSServiceBus`, `AOSRegistration`, `AOSDeployer` | **aos-client-sdk** |
| Azure Functions scaffolding, HTTP/Service Bus triggers, auth middleware | **aos-client-sdk** (via `AOSApp`) |
| Agent lifecycle, perpetual orchestration, messaging, storage, monitoring | AOS infrastructure |
| Agent catalog (C-suite agents, capabilities) | RealmOfAgents |
| Business logic / workflow definitions | Client apps (e.g. `business-infinity`) |

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Python 3.10+ |
| Package | `aos-client-sdk` (`aos_client`) — version 7.0.0 |
| Core deps | `pydantic>=2.0.0`, `aiohttp>=3.9.0` |
| Azure extras (`[azure]`) | `azure-identity`, `azure-servicebus`, `azure-functions` |
| AOS kernel extras (`[aos]`) | `aos-kernel[azure]>=5.0.0` |
| Intelligence extras (`[intelligence]`) | `aos-intelligence>=2.0.0` |
| Tests | `pytest` + `pytest-asyncio` (asyncio_mode = auto) |
| Linter | `pylint` |
| Build / deploy | `azure.yaml` (Azure Developer CLI) |

## Directory Structure

```
aos-client-sdk/
├── src/
│   └── aos_client/
│       ├── __init__.py        # Public API — all exports live here
│       ├── app.py             # AOSApp, WorkflowRequest, workflow_template
│       ├── auth.py            # AOSAuth, TokenClaims
│       ├── client.py          # AOSClient — HTTP/Service Bus orchestration client
│       ├── deployment.py      # AOSDeployer, DeploymentResult
│       ├── foundry.py         # Foundry Agent Service integration (internal)
│       ├── gateway.py         # API gateway helpers
│       ├── identity.py        # Azure identity helpers
│       ├── mcp.py             # MCPServerConfig
│       ├── models.py          # All Pydantic models
│       ├── observability.py   # ObservabilityConfig, structured logging
│       ├── registration.py    # AOSRegistration, AppRegistration
│       ├── reliability.py     # Circuit breaker, retry, idempotency
│       ├── service_bus.py     # AOSServiceBus
│       └── testing.py         # MockAOSClient for local dev/tests
├── tests/                     # pytest unit tests (one file per module)
├── examples/                  # Usage examples
├── pyproject.toml             # Build config, dependencies, pytest settings
└── azure.yaml                 # Azure Developer CLI deployment config
```

## Core Patterns

### AOSApp Setup

```python
from aos_client import AOSApp, ObservabilityConfig

app = AOSApp(
    name="my-app",
    observability=ObservabilityConfig(
        structured_logging=True,
        correlation_tracking=True,
        health_checks=["aos", "service-bus"],
    ),
)
```

### Workflow Registration

```python
from aos_client import AOSApp, WorkflowRequest
from typing import Dict, Any

@app.workflow("workflow-name")
async def my_workflow(request: WorkflowRequest) -> Dict[str, Any]:
    agents = await request.client.list_agents()
    status = await request.client.start_orchestration(
        agent_ids=[a.agent_id for a in agents],
        purpose="Describe the perpetual goal",
        context=request.body,
    )
    return {"orchestration_id": status.orchestration_id, "status": status.status.value}
```

### Azure Functions Entry Point

```python
# function_app.py — zero boilerplate in client apps
from my_app.workflows import app
functions = app.get_functions()
```

### MockAOSClient for Testing

```python
from aos_client.testing import MockAOSClient

client = MockAOSClient()
# configure mock responses, then inject into workflow under test
```

## Testing Workflow

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run all tests
pytest tests/ -v

# Lint
pylint src/aos_client/ --disable=C0114,C0115,C0116

# Run a specific test file
pytest tests/test_app.py -v
```

**CI**: GitHub Actions runs `pytest` and `pylint` across Python 3.10, 3.11, and 3.12 on every push/PR to `main`.

→ **CI workflow**: `.github/workflows/ci.yml`

## Related Repositories

| Repository | Role | Connection |
|-----------|------|-----------|
| [business-infinity](https://github.com/ASISaga/business-infinity) | Example client application using this SDK | Uses SDK |
| [aos-dispatcher](https://github.com/ASISaga/aos-dispatcher) | AOS Orchestration API (HTTP + Service Bus dispatcher) | SDK calls its REST API via `AOSClient` |
| [realm-of-agents](https://github.com/ASISaga/realm-of-agents) | Agent catalog (C-suite agents) | SDK calls `/api/realm/agents` via `AOSClient.list_agents()` |
| [mcp](https://github.com/ASISaga/mcp) | MCP server registry (Model Context Protocol) | SDK calls MCP endpoints via `AOSClient.call_mcp_tool()` |
| [aos-kernel](https://github.com/ASISaga/aos-kernel) | OS kernel (orchestration, messaging, storage) | Optional Python dep (`[aos]`); `foundry.py` delegates to `FoundryAgentManager` |
| [aos-intelligence](https://github.com/ASISaga/aos-intelligence) | ML intelligence layer (LoRA, DPO, RAG) | Optional Python dep (`[intelligence]`); enables LoRA routing |
| [purpose-driven-agent](https://github.com/ASISaga/purpose-driven-agent) | Agent base class | Used by agents that the SDK orchestrates |

### Ecosystem Connection Details

The SDK connects to the AOS ecosystem at two levels:

**HTTP (always active):**
- `AOSClient` → `aos-dispatcher` HTTP endpoints (orchestration, knowledge base, risk, audit, etc.)
- `AOSClient.list_agents()` → `realm-of-agents` HTTP endpoint
- `AOSClient.call_mcp_tool()` → `mcp` HTTP endpoint via dispatcher

**Python packages (optional):**
- `pip install aos-client-sdk[aos]` → `aos-kernel` installed; `foundry.py` delegates agent registration to `FoundryAgentManager`; SDK becomes the Foundry transport layer for the kernel's `FoundryOrchestrationEngine`
- `pip install aos-client-sdk[intelligence]` → `aos-intelligence` installed; `LoRAOrchestrationRouter` available for ML-driven model selection

## Key Design Principles

1. **Zero boilerplate for clients** — Client apps declare `@app.workflow`; the SDK handles all Azure Functions scaffolding
2. **Purpose-driven orchestrations** — Perpetual, described by intent not implementation
3. **Foundry-internal** — Foundry Agent Service is an AOS implementation detail, never exposed to SDK consumers
4. **Enterprise-ready** — Knowledge Base, Risk Registry, Audit Trail, Covenant Management, Analytics built in
5. **Testable** — `MockAOSClient` enables full unit testing without AOS infrastructure

## Code Compliance Audit

States below reflect this repository's current code and tests. “Partial” means the SDK exposes only part of the described behavior or the claim depends on an external service that this repository cannot verify. The Boardroom 5.0 architecture questions are recorded here without rewriting the existing claims; they need a proposal in `ASISaga/architect-agent`.

| Requirement | State | Code evidence / observation |
|-------------|-------|-----------------------------|
| SDK framework exports: `AOSApp`, `AOSClient`, `AOSAuth`, `AOSServiceBus`, `AOSRegistration`, `AOSDeployer` | built | All are imported and included in `aos_client.__all__`. |
| SDK owns Azure Functions scaffolding, HTTP/Service Bus triggers, and auth middleware through `AOSApp` | partial | `AOSApp.get_blueprint()` registers workflow HTTP routes, optional Service Bus result handling, health, and auth; the host application must register the Blueprint. |
| AOS infrastructure owns agent lifecycle, orchestration, messaging, storage, and monitoring | partial | The SDK calls AOS endpoints and does not implement these backend services; their Boardroom 5.0 ownership and storage topology are external to this repository. |
| RealmOfAgents owns the agent catalog; client applications own business workflows | built | `AOSClient` has catalog methods; this SDK does not implement client-application workflow definitions. |
| Python 3.10+, package version 7.0.0, `pydantic`, `aiohttp`, Azure/AOS/intelligence extras | built | Declared in `pyproject.toml`; Python minimum is `>=3.10`. |
| Tests use pytest and pytest-asyncio with automatic asyncio mode; pylint is the linter | built | Test dependencies and `asyncio_mode = "auto"` are configured in `pyproject.toml`; CI runs pytest and pylint. |
| `azure.yaml` provides Azure Developer CLI build/deploy configuration | partial | The file exists, but its service uses `host: ai.agent`; this alone does not establish the Azure Functions deployment described elsewhere in the spec. |
| Listed `src/aos_client` modules, `tests/`, `examples/`, `pyproject.toml`, and `azure.yaml` layout | built | The listed paths exist in the repository. |
| AOSApp setup example imports `AOSApp` and `ObservabilityConfig` from `aos_client` | built | `ObservabilityConfig` is exported from the package root. |
| Workflow registration example uses `WorkflowRequest`, async client calls, and an orchestration result | built | `AOSApp.workflow()` registers handlers; `AOSClient.start_orchestration()` accepts purpose and context. |
| `function_app.py` entry point calls `app.get_functions()` | missing | The implementation provides `get_blueprint()`; `tests/test_app.py` explicitly asserts `get_functions()` is absent. |
| `MockAOSClient` supports local workflow tests | built | The mock implements client APIs and is covered by `tests/test_testing_mock.py`. |
| Documented install, pytest, pylint, and targeted-test commands | built | Dependencies and the commands are present in `pyproject.toml` and the test/lint configuration is exercised by CI. |
| CI runs pytest and pylint on Python 3.10, 3.11, and 3.12 for pushes and pull requests to `main` | built | `.github/workflows/ci.yml` defines the stated matrix, events, and commands. |
| `business-infinity` consumes this SDK | partial | This repository provides the SDK; the external client integration is not verified by this code audit. |
| `aos-dispatcher` is the HTTP + Service Bus orchestration dispatcher used by the SDK | partial | The SDK has HTTP/service-bus client code, but the dispatcher architecture is external and the claim that it is an Azure Functions dispatcher is stale against Boardroom 5.0. |
| `realm-of-agents` supplies agents through `AOSClient.list_agents()` | partial | The client has an agent-catalog request path; the live external catalog is not verified here. |
| MCP calls use an MCP endpoint via the dispatcher | partial | MCP client methods exist; the stated dispatcher route and Boardroom 5.0 service topology are not verified here. |
| Optional `aos-kernel` integration delegates agent lifecycle to `FoundryAgentManager` | partial | `foundry.py` attempts the optional integration; installed-kernel behavior is not established by the standard test suite. |
| Optional `aos-intelligence` enables LoRA routing | partial | The optional dependency and conditional import exist; the integration's runtime behavior is not established by the standard test suite. |
| `purpose-driven-agent` is the base class for agents orchestrated by this SDK | missing | No dependency or direct use of this base class appears in the SDK code. |
| Ecosystem HTTP calls target dispatcher, catalog, and MCP routes as described | partial | Client HTTP APIs are implemented, but the remote routes and their ownership are outside this repository's tests. The dispatcher assertion needs Boardroom 5.0 review. |
| Foundry remains internal and is never exposed to SDK consumers | partial | Foundry classes are not exported at package root, but `aos_client.foundry` is an importable module and Foundry is named in package metadata and documentation. Hosted-agent behavior is not proven by these tests. |
| Knowledge Base, Risk Registry, Audit Trail, Covenants, and Analytics are built in | partial | Corresponding SDK methods and models exist; the SDK cannot verify whether these capabilities use separate stores or the Boardroom 5.0 Mind as the one store. |
| `MockAOSClient` enables unit testing without AOS infrastructure | built | Mock client behaviors are covered by unit tests. |
| `.github/specs/workflows.md` business workflow implementations (`strategic-review`, `market-analysis`, `budget-approval`, selection/template/update handlers) | missing | The spec names `src/business_infinity/workflows.py`, which is not part of this SDK. Per the repository role above, client apps own business workflow definitions. |
| `.github/specs/enterprise-capabilities.md` workflow handlers (`knowledge-search`, risk, decision, covenant, agent, and MCP workflows) | missing | This spec describes BusinessInfinity workflow handlers, not SDK handlers. Related client methods exist, but the workflow implementations are not part of this repository. |

## References

→ **Agent framework**: `.github/specs/agent-intelligence-framework.md`  
→ **Conventional tools**: `.github/docs/conventional-tools.md`  
→ **Python coding standards**: `.github/instructions/python.instructions.md`  
→ **Azure Functions patterns**: `.github/instructions/azure-functions.instructions.md`
