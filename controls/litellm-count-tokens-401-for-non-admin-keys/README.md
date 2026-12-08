# LiteLLM: `/v1/messages/count_tokens` answers admin keys and refuses ordinary user keys

<!-- cover:start -->
## At a glance

LiteLLM is a gateway in front of many AI model APIs. Its new `/v1/messages/count_tokens` route was added and checked with an admin key, which skips the route check. For an ordinary user key, the route was not on the list of model API routes, so every ordinary user got 401 'Only proxy admin can be used…'. PR 15034 adds the route to the list. **Access control, web requests.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix. It is a Python web app, so it could be recorded with appmap-python using an admin key and an ordinary key.

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       BerriAI/litellm
    what it is     LLM gateway. The proxy exposes OpenAI and Anthropic shaped routes behind
                   virtual API keys. Admin keys may call anything. Ordinary user keys may
                   call only the routes on allow lists in `LiteLLMRoutes`
    stack          Python, FastAPI, Prisma on Postgres for keys and users (not needed on
                   this path)
    BASE           ebf72f5eb9f7de7fc6a4da15a80181767d4af779   parent of the fix
    HEAD           f22fd4cddd77bebd257ea98e3f2010120e0a3762   "Fix: Add /v1/messages/count_tokens
                                                              to Anthropic routes for non-admin
                                                              user access (#15034)", 2025-09-29
    pull request   https://github.com/BerriAI/litellm/pull/15034
    taxonomy       AI-J26  fix verified as an admin, the ordinary-user path was never exercised
    crawl record   files/crawl-record.json (agent: Copilot, kind: fixes, confidence: medium)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE.

## The defect, read from the code at BASE

`litellm/proxy/anthropic_endpoints/endpoints.py` registers
`POST /v1/messages/count_tokens` (line 229 at BASE). `litellm/proxy/_types.py` has:

```python
anthropic_routes = [
    "/v1/messages",
]
```

Authentication for a non-admin key goes through
`RouteChecks.non_proxy_admin_allowed_routes_check` (`proxy/auth/route_checks.py`):

```python
if RouteChecks.is_llm_api_route(route=route):
    pass
elif route in LiteLLMRoutes.info_routes.value: ...
...
else: raise 401 "Only proxy admin can be used to generate, delete, update info for new keys/users/teams"
```

and `is_llm_api_route` returns True when the route is in `openai_routes`, in
`anthropic_routes`, matches an MCP route, or matches one of the placeholder patterns.
`/v1/messages/count_tokens` is in none of them, so an ordinary user key is refused with
401. An admin key never reaches this function. The route was added with an admin key in
hand, which is the taxonomy shape: the path that was tested is the one that skips the
check.

## The fix

One line, `"/v1/messages/count_tokens"` appended to `anthropic_routes`, plus two unit
tests asserting `is_llm_api_route` on both routes. Full diff in `files/fix.diff`.

## Why nothing names it

The nearest catalogue entries are CWE-285 (improper authorization) and CWE-862 (missing
authorization), and both describe a check that is missing. Here the check is present and
correct. What is missing is a row in a table it consults, and the reason the row is
missing is a property of how the change was verified, not of the code. In a recording it
is the sibling-path shape: `/v1/messages` with a user key passes through
`non_proxy_admin_allowed_routes_check` to the handler, `/v1/messages/count_tokens` with the
same key stops in that function with a `ProxyException`.

## Reproduction plan (not run)

1. `pip install -e ".[proxy]"` at BASE (or the project's `poetry install`). No database:
   `user_api_key_auth` can be exercised with a `UserAPIKeyAuth` object built in the test,
   the way `tests/test_litellm/proxy/auth/test_route_checks.py` already does.
2. Probe, in that test file's style: for each of `/v1/messages` and
   `/v1/messages/count_tokens`, call `RouteChecks.non_proxy_admin_allowed_routes_check`
   with a `UserAPIKeyAuth(user_role=INTERNAL_USER)` and a request object for that route.
   Then the same two routes with `user_role=PROXY_ADMIN` through `user_api_key_auth`'s
   admin branch, which is a pass-through.
   BASE: internal user, `/v1/messages` passes, `/v1/messages/count_tokens` raises
   `ProxyException` 401. Admin, both pass.
   HEAD: all four pass.
3. Optional integration form: start the proxy with a `config.yaml` that has one model and
   a master key, create a user key through `/key/generate`, POST both routes with a
   `httpx` client. Requires the proxy's Postgres for key storage, in a container.
4. Record with `appmap-python` around pytest. `appmap.yml` records `litellm/proxy`,
   labels `RouteChecks.non_proxy_admin_allowed_routes_check` and `is_llm_api_route` as
   `security.authorization`. The finding is the two user-key traces side by side: the
   same function, one returns, one raises.

Expected: one of four probe cases fails on BASE, all pass on HEAD.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-J26 crawl record, verbatim
    files/fix.diff            the fix, litellm/proxy/_types.py and the test file
