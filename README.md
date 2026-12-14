# AgentTrafficCop Python SDK

[![PyPI version](https://img.shields.io/pypi/v/agenttrafficcop.svg)](https://pypi.org/project/agenttrafficcop/)
[![Python versions](https://img.shields.io/pypi/pyversions/agenttrafficcop.svg)](https://pypi.org/project/agenttrafficcop/)

**Check the next agent action before it runs.**

AgentTrafficCop provides deterministic checks for repeated actions, repeating
cycles, and step limits. Guard tool calls and agent nodes with an explicit
wrapper — then honor every rejected or failed check. ATC does not automatically
intercept your application, and it is not a provider-enforced spending cap.

## Install

Python 3.11 or newer:

```bash
python -m pip install --upgrade 'agenttrafficcop==3.0.1'
python -c "from importlib.metadata import version; print(version('agenttrafficcop'))"
```

Use a virtual environment. Framework and provider integrations are optional
extras with their own dependencies.

## Start locally

The local guard needs no account, API key, network, model, or provider:

```python
from agenttrafficcop import LocalGuard

guard = LocalGuard(max_repeats=3, max_steps=50)

for _ in range(3):
    decision = guard.check(
        session_id="example-run",
        payload={"tool": "search", "arguments": {"query": "refund policy"}},
    )
    if not decision.approved:
        print("Not executed:", decision.reason)
        break

    print("Approved step:", decision.step)
    # Execute the protected action here.
```

The repeated action is blocked before the third execution. Reuse the same
`LocalGuard` instance and a stable session ID throughout a run. Local history
is in memory: it is not shared across processes and does not survive a restart.

No-credentials demo scaffold:

```bash
atc init
```

For a local LangGraph loop with a harmless mock action:

```bash
python -m pip install 'agenttrafficcop[langgraph]==3.0.1'
atc init --framework langgraph-demo --output ./atc-langgraph-demo
python ./atc-langgraph-demo/atc_langgraph_demo.py
```

No hosted account, provider key, or LLM is used at runtime.

## SDK 3.0.1: one entry point for task-scoped tools

```python
from agenttrafficcop import ATC, AgentTrafficCopError

atc = ATC()

@atc.tool
def search(query: str):
    return f"Found documentation for: {query}"

with atc.task("ticket-123", tenant_id="customer-42"):
    for _ in range(3):
        try:
            print(search("refund"))
        except AgentTrafficCopError as error:
            print("Blocked:", error.error_code)
            break
```

Sync/async tools share the same pattern. Missing task context blocks execution.
Reuse instance and tenant/task IDs across retries; context exit is not a reset.
Inputs are detached finite JSON snapshots, not arbitrary Python objects.

### Fixed in 3.0.1

- **`ToolPolicyPack` approval binding:** the wrapper now reviews the *effective*
  call — every argument plus omitted and keyword-only defaults, bound through
  the callable's signature (including `functools.partial`) — instead of only
  the literal `args`/`kwargs` the caller passed. Generator/async-generator
  tools are refused at registration; uninspectable signatures fail closed.
- Production startup now rejects placeholder, duplicate, and too-short API keys.
- `atc init --framework simple` no longer prints "unreleased source" checkout
  instructions.

3.0.0 is superseded. Existing code that passed arguments explicitly is unaffected.

## Local or hosted?

| Capability | `LocalGuard` | Hosted `Guard` / `GuardSync` |
|---|---:|---:|
| API key and network required | No | Yes |
| Repeated-action, cycle, and step checks | Yes | Yes |
| Dashboard run history | No | Yes |
| Shadow decisions and historical replay | No | Yes |
| Shared budgets and reservations | No | Pro/Team |
| Automatic interception of tools or models | No | No |

## Hosted checks

Create an account and API key in the
[dashboard](https://agenttrafficcop.com/dashboard.html). Keep the key in your
server-side environment or secret manager:

```bash
export ATC_API_KEY="your-server-issued-key"
```

```python
import asyncio
import os

from agenttrafficcop import AgentTrafficCopError, Guard

async def main():
    async with Guard(
        url="https://agenttrafficcop.com",
        api_key=os.environ["ATC_API_KEY"],
        dry_run=False,
    ) as guard:
        try:
            decision = await guard.check(
                session_id="order-742",
                sender="planner",
                recipient="worker",
                payload={"tool": "search", "arguments": {"query": "refund"}},
            )
        except AgentTrafficCopError as exc:
            print("Not executed:", exc.error_code)
            return

        if decision.approved:
            print("Approved step:", decision.step)
            # Execute the protected action here.

asyncio.run(main())
```

`GuardSync` provides the same check without `await`. Use a stable session ID
within each run and call the guard at every execution boundary you want
protected. Catch failures and do not execute after a rejection, timeout, or
other check error.

## CLI setup and preflights

```bash
atc init                       # local no-credentials demo
atc init --framework simple    # task-scoped tools project
atc init --framework langgraph # hosted LangGraph sample
atc setup check                # offline boundary self-test
atc hosted check               # read-only hosted health/usage preflight
```

`atc hosted check` verifies `/health` and authenticated usage without routing
an action or consuming a hosted check. Without `ATC_API_KEY` it sends no network
request. Never pass API keys as command-line arguments.

## Optional provider gateway

```bash
atc gateway init
atc gateway check --provider openai --model gpt-4o-mini   # no provider call
atc reservation inspect --run-id RUN_ID --operation-id OPERATION_ID
```

`atc gateway check` verifies service health and model pricing without sending
provider credentials or making a provider request. A live `atc gateway test` or
the generated example makes one real provider call and can incur charges; it
sets a per-run budget, a 512-token ceiling, and a 400-token warning threshold
before sending. Estimates are not exact, and in-flight or out-of-band calls can
exceed them. `atc reservation inspect` is read-only and never retries, settles,
or releases a hold.

## Route OpenAI calls through ATC

```bash
python -m pip install 'agenttrafficcop[openai]==3.0.1'
```

```python
import os

from agenttrafficcop import openai_gateway_client

with openai_gateway_client(
    atc_api_key=os.environ["ATC_API_KEY"],
    provider_api_key=os.environ["OPENAI_API_KEY"],
    run_id="order-742",
    base_url=os.getenv("ATC_BASE_URL", "https://agenttrafficcop.com/v2"),
) as client:
    response = client.chat.completions.create(
        model="your-configured-model",
        messages=[{"role": "user", "content": "Summarize this report."}],
        max_tokens=300,
    )
```

The adapter supports text-only, non-streaming Chat Completions for configured
models. Use `async_openai_gateway_client` for async applications. It covers
only calls made through the configured client; it does not patch other clients
or frameworks. Groq credentials must be stored encrypted first with
`store_provider_credential(...)`.

## Budgets and reservations

Hosted Pro/Team budgets coordinate reported costs for an API key and run. A
budget does not connect directly to provider billing; a trusted integration
must report incremental costs through the signed usage-reporting path.

```python
hold = await guard.reserve_spend(
    session_id=run_id,
    reservation_id="operation-123",
    estimated_cost_usd="0.20",
)
if hold["duplicate"] or hold["status"] != "held":
    raise RuntimeError("Recover through your execution ledger; do not execute twice")

# Execute the operation once, after all required checks pass.
```

A duplicate reservation is not permission to repeat provider work. Unknown
outcomes should remain held until reconciled. These are coordination and
reporting features, not a hard provider spending limit.

## LangGraph

```bash
python -m pip install 'agenttrafficcop[langgraph]==3.0.1'
```

```python
from agenttrafficcop.langgraph import guarded_node

builder.add_node(
    "reviewer",
    guarded_node(
        reviewer_fn,
        guard=guard,
        sender="coder",
        recipient="reviewer",
        session_id=lambda state: state["run_id"],
        payload=lambda state: {"draft": state["draft"]},
        hash_only=True,
        raise_on_trip=True,
    ),
)
```

Only wrapped nodes are checked. The SDK does not inspect the compiled graph or
intercept every model/tool call. For human review and resume, configure a
durable checkpointer; a CLI diagnostic (`atc langgraph check`) cannot prove your
checkpointer survives restarts.

## Additional capabilities

- **Tool-policy packs:** `ToolPolicyPack` wraps registered tools with explicit
  fail-closed policy checks; protection applies only through the wrappers you use.
- **Hash-only hosted checks:** omit raw payloads from the check request. Hashes
  reveal equality and are not encryption or guaranteed anonymization.
- **Shadow mode, historical replay, threshold comparison.**
- **Security and recovery helpers:** opt-in sanitization, authorization, and
  bounded provider recovery; not a security guarantee.
- **SemanticMonitor:** experimental encoder-based warnings; does not approve or block.

## Safety and operational limits

- Honor every rejected or failed check. Do not execute a protected action after
  a timeout or ambiguous failure.
- Raw payloads are the hosted default. Use hash-only mode when appropriate.
- Use stable run and operation IDs. Do not repeat provider work based only on a
  reservation status or ambiguous response.
- Memory-backed state is not durable or shared across processes.
- Budget estimates and reported usage do not prevent all overspend.
- The SDK is Alpha software, not a compliance certification or a guarantee of
  semantic accuracy, provider billing, or universal framework coverage.

## Links

- [Website and plans](https://agenttrafficcop.com)
- [Dashboard](https://agenttrafficcop.com/dashboard.html)
- [PyPI](https://pypi.org/project/agenttrafficcop/)
- [Public SDK repository and issues](https://github.com/belalshafeq/AgentTrafficCop-sdk)
- [Full developer guide](https://agenttrafficcop.com/guide/)

## License

The Python SDK is licensed under the [MIT License](LICENSE). This does not
license the hosted service or private backend.
