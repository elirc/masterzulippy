# Risk Register

> Status 2026-10-06: All five rows re-checked statically against the snapshot commit. Anchors still land on the cited code: `do_send_messages` (`@transaction.atomic` at 927) and post-commit fan-out at 1291-1335; `channel`→`stream` normalization at `message_send.py:136-140` and the `subject` alias on `OptionalTopic` at `typed_endpoint.py:109-113`; `fetch_initial_state_data` at `events.py:167`; nullable `is_realm_public`/`is_web_public` caches at `models/messages.py:756-772` with their `filter(..., __isnull=True).update(...)` fill-ins in `attachments.py:69`/`118`; worker `cv.wait(timeout=backoff)` loop at `missedmessage_emails.py:143-165`. These remain design risks, not confirmed bugs.

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Message-send hotspot is easy to regress | large multi-phase function | `zerver/actions/message_send.py:927-1045`, `1291-1335` | High | High | focused send + event tests | staged extraction/refactor | High |
| Compatibility vocabulary drift | multiple old/new term bridges | `zerver/views/message_send.py:130-140`, `zerver/lib/typed_endpoint.py:109-113` | Medium | High | contract tests | central normalization map | High |
| Initial state growth may hurt large realms | wide state builder | `zerver/lib/events.py:167-285` | High | Medium | payload/query profiling | measure and split/incrementalize | Medium |
| Attachment auth regressions could leak files | subtle cached auth | `zerver/lib/attachments.py:96-155`, `zerver/models/messages.py:756-772` | High | Medium | upload auth tests | protect invariants and cache invalidation | High |
| Worker batching/recovery can stall silently | custom loop/backoff | `zerver/worker/missedmessage_emails.py:127-220` | Medium | Medium | worker/unit tests, operational probes | add observability and simplify where possible | Medium |

