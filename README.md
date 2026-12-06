# AgentTrafficCop Python SDK

[![PyPI version](https://img.shields.io/pypi/v/agenttrafficcop.svg)](https://pypi.org/project/agenttrafficcop/)
[![Python versions](https://img.shields.io/pypi/pyversions/agenttrafficcop.svg)](https://pypi.org/project/agenttrafficcop/)

**Check the next agent action before it runs.**

AgentTrafficCop provides deterministic checks for repeated actions, repeating
cycles, and step limits. Start with local in-process checks, or connect to the
hosted API for run history, shadow decisions, and spending coordination.

Checks do not automatically intercept your application. Put them at the
execution boundaries you want protected, and stop when a check rejects or
fails. Deterministic checks do not detect semantic similarity, cancel in-flight
work, or provide a provider-enforced spending cap.

## Install

Python 3.11 or newer:

```bash
python -m pip install --upgrade 'agenttrafficcop==2.9.0'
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
`LocalGuard` instance and stable session ID throughout a run. Local history is
in memory: it is not shared across processes and does not survive a restart.

To generate a no-credentials local demo:

```bash
atc init
```

For a complete local LangGraph loop with a harmless mock action:

```bash
python -m pip install 'agenttrafficcop[langgraph]==2.9.0'
atc init --framework langgraph-demo --output ./atc-langgraph-demo
python ./atc-langgraph-demo/atc_langgraph_demo.py
```

The LangGraph extra is needed to run this example. No hosted account, provider
key, or LLM is used at runtime.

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

Example with the asynchronous client:

```python
import asyncio
import os

from agenttrafficcop import AgentTrafficCopError, Guard

async def main():
    async with Guard(
        url="https://api.agenttrafficcop.com",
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

`atc init` generates local or hosted scaffolding. Hosted setup defaults to the
AgentTrafficCop API and creates an `.env.example`; it does not write a real
secret:

```bash
atc init --framework python --output ./atc-hosted
atc init --framework langgraph --output ./atc-langgraph
```

Before using hosted checks, run the read-only preflight:

```bash
atc hosted check
```

With `ATC_API_KEY` set, this checks service health and authenticated usage. It
does not route an action or consume a hosted check. Without a key, it sends no
network request. Never pass API keys as command-line arguments.

## SDK 2.9.0: gateway eligibility and reservation inspection

SDK 2.9.0 adds optional authenticated Pro/Team eligibility verification to
`atc gateway check`. When `ATC_API_KEY` is available, the command reports
whether paid-tier eligibility was verified. Without a key, it reports that
eligibility was not verified.

The live `atc gateway test` requires successful account verification before it
changes a budget or contacts a provider. This safeguard is not a provider-side
billing cap.

The new read-only `atc reservation inspect` command looks up one reservation:

```bash
atc reservation inspect --run-id RUN_ID --operation-id OPERATION_ID
```

Set `ATC_API_KEY` securely in the environment first. Inspection does not retry
provider work, settle a reservation, or release a hold. A `held` status does
not reveal whether the provider operation ran or incurred a charge. Reconcile
ambiguous outcomes using your provider operation ledger and trusted reporting
path.

## Optional provider gateway

The gateway can route supported OpenAI-compatible requests using your provider
key. Set up a provider and model first:

```bash
atc gateway init
atc gateway check --provider openai --model gpt-4o-mini
```

`atc gateway check` verifies service health and model pricing without sending
provider credentials or making a provider request. If an API key is present, it
also checks paid-tier eligibility.

Only when you intentionally want a live provider call, choose **one** path:

```bash
atc gateway test
# Or run the provider-specific example generated by `atc gateway init`.
```

A live test or generated example can incur provider charges. The test configures
a per-run budget, a 512-token ceiling, a 400-token warning threshold, and a
limited output size before making its request. Estimates are not exact, and
in-flight or out-of-band calls can exceed them.

OpenAI BYOK keys are sent with the HTTPS gateway request. Groq and Anthropic
credentials are stored in the encrypted credential vault for the ATC API key
before a live request. Keep credentials in a secret manager, not in source code
or chat.

## Route OpenAI calls through ATC

Install the optional OpenAI adapter:

```bash
python -m pip install 'agenttrafficcop[openai]==2.9.0'
```

Then create a configured client:

```python
import os

from agenttrafficcop import openai_gateway_client

with openai_gateway_client(
    atc_api_key=os.environ["ATC_API_KEY"],
    provider_api_key=os.environ["OPENAI_API_KEY"],
    run_id="order-742",
    base_url=os.getenv("ATC_BASE_URL", "https://your-atc-host/v2"),
) as client:
    response = client.chat.completions.create(
        model="your-configured-model",
        messages=[{"role": "user", "content": "Summarize this report."}],
        max_tokens=300,
    )
```

The adapter supports text-only, non-streaming Chat Completions for configured
models. Use `async_openai_gateway_client` for asynchronous applications. This
integration covers only calls made through the configured client; it does not
patch other clients or frameworks.

The adapter creates an operation ID for a request and reuses it across the
OpenAI SDK's internal retries. For deduplication across process restarts, pass a
persisted ID using
`extra_headers={"X-ATC-Operation-ID": durable_operation_id}`. Do not blindly
retry an ambiguous result with a new ID; that may create another provider call.

## Budgets and reservations

Hosted Pro/Team budgets coordinate reported costs for an API key and run. A
budget does not connect directly to provider billing; a trusted integration must
report incremental costs through the signed usage-reporting path.

Reservations hold estimated cost before participating work begins:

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

Use `await guard.get_reservation(session_id, reservation_id)` or the sync
equivalent for a read-only lookup. Use a stable, unique reservation ID for each
logical operation and keep an execution ledger or provider idempotency key for
recovery. A duplicate reservation is not permission to repeat provider work.

Unknown outcomes should remain held until reconciled. Do not release or settle a
hold based only on a timeout or a `held` status. Actual costs can exceed
estimates, and unreserved calls are not covered. These are coordination and
reporting features, not a hard provider spending limit.

## LangGraph

Install the optional framework extra:

```bash
python -m pip install 'agenttrafficcop[langgraph]==2.9.0'
```

For diagnostics, set `ATC_LANGGRAPH_CHECKPOINTER` to a hint such as `memory`,
`sqlite`, `postgres`, or `custom`, then run:

```bash
atc langgraph check
```

The variable is diagnostic only; it does not configure your graph's saver.
With an API key, the command performs the same read-only hosted preflight as
`atc hosted check`. It does not route an action or consume a hosted check.
Without a key, it skips network access and exits nonzero.

Wrap the specific node you want guarded:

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
automatically intercept every model/tool call. For human review and resume,
configure a durable checkpointer and follow the
[LangGraph review guide](https://agenttrafficcop.com/guide/#langgraph-review).
A CLI diagnostic cannot prove your checkpointer survives restarts; test
durability in your deployment.

## Additional capabilities

The SDK also includes:

- **Hash-only hosted checks:** omit raw payloads from the check request. Hashes
  can still reveal equality and are not encryption or guaranteed anonymization.
- **Shadow mode:** observe supported detector decisions without treating them
  as a substitute for enforcement.
- **Historical replay and threshold comparison:** compare supported repeat,
  cycle, and step policies against retained history. Replay is bounded and does
  not reconstruct missing actions or verify complete history.
- **Runtime execution helpers:** bind run context and explicitly execute the
  callable you provide. They do not intercept other calls.
- **Tool-policy packs:** wrap registered tools with explicit policy checks.
  Protection applies only through the wrappers you use.
- **Security and recovery helpers:** opt-in utilities for input sanitization,
  authorization, and bounded provider recovery. These are not a security
  guarantee or a substitute for trusted application identity and approvals.
- **Opt-in spans and registration hooks:** report selected operation metadata;
  unwrapped work remains invisible.
- **SemanticMonitor:** experimental, encoder-based warnings. It does not approve,
  block, or replace deterministic checks.

## Safety and operational limits

- Honor every rejected or failed check. Do not execute a protected action after
  a timeout or ambiguous failure.
- Raw payloads are the hosted default. Use hash-only mode when appropriate;
  hashes are not encryption or guaranteed anonymization.
- Use stable run and operation IDs. Do not repeat provider work based only on a
  reservation status or ambiguous response.
- Memory-backed state is not durable or shared across processes. Provision and
  configure persistent shared state where your deployment requires it.
- Budget estimates and reported usage do not prevent all overspend. Provider
  billing, in-flight work, unreserved calls, and estimate error can exceed a
  configured budget.
- The SDK is Alpha software, not a compliance certification or a guarantee of
  semantic accuracy, provider billing, or universal framework coverage.

## Release notes and documentation

- [Changelog](CHANGELOG.md)
- [Short integration recipes](QUICKSTARTS.md)
- [Runtime features and limitations](RUNTIME_FEATURES.md)
- [Feature overview](FEATURES.md)
- [Provider-free validation checklist](DOGFOOD.md)
- [Full developer guide](https://agenttrafficcop.com/guide/)

## Links

- [Website and plans](https://agenttrafficcop.com)
- [Dashboard](https://agenttrafficcop.com/dashboard.html)
- [PyPI](https://pypi.org/project/agenttrafficcop/)
- [SDK repository and issues](https://github.com/belalshafeq/AgentTrafficCop-sdk)

## License

The Python SDK is licensed under the [MIT License](LICENSE). This does not
license the hosted service or private backend.
