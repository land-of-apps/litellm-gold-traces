# litellm gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [LiteLLM: `/v1/messages/count_tokens` answers admin keys and refuses ordinary user keys](controls/litellm-count-tokens-401-for-non-admin-keys/)

LiteLLM is a gateway in front of many AI model APIs. Its new `/v1/messages/count_tokens` route was added and checked with an admin key, which skips the route check. For an ordinary user key, the route was not on the list of model API routes, so every ordinary user got 401 'Only proxy admin can be used…'. PR 15034 adds the route to the list. **Access control, web requests.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/litellm-count-tokens-401-for-non-admin-keys/diagrams/issue-flow.svg)](controls/litellm-count-tokens-401-for-non-admin-keys/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix. It is a Python web app, so it could be recorded with appmap-python using an admin key and an ordinary key.

Details: [controls/litellm-count-tokens-401-for-non-admin-keys/](controls/litellm-count-tokens-401-for-non-admin-keys/).
<!-- cover:end -->

AppMap gold trace review cases for litellm: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/litellm-count-tokens-401-for-non-admin-keys`](controls/litellm-count-tokens-401-for-non-admin-keys) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
