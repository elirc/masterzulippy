# Verification Log

> Status 2026-10-06: The workspace now lives at `C:\Users\Owner\Desktop\claiufe\masterzulippy\zulip` and the repo has one snapshot commit ("Back up Desktop workspace snapshot"). A static re-check of all 192 distinct `path:line` anchors found every cited file present and every range in bounds except `package.json:1-197` (file is 183 lines; corrected). Spot-checked range starts/ends still land on the named symbols (`do_send_messages` at `zerver/actions/message_send.py:927-928`, `send_event_on_commit` at `zerver/tornado/django_api.py:240`, `validate_attachment_request` at `zerver/lib/attachments.py:96`, `create_channel` at `zerver/views/streams.py:675-678`, `api_fetch_api_key` at `zerver/views/auth.py:1149`). Two prose fixes: `UserMessage` insertion range now `:983-1021`, and the webhook flow's `test_message_send.py:182-217` reference is labeled as a bot-to-empty-channel test. Version pinned: `12.0-dev+git`, API feature level 503. Still nothing executed (no provision/tests).

Date: 2026-05-18  
Workspace: `c:\Users\Owner\Desktop\masterzulipPY\zulip`

## Commands run

- `git status --short` - passed
- `rg --files .` - passed
- `Get-ChildItem -Name` - passed
- Many targeted `Get-Content` and `rg -n` inspections across:
  - `README.md`
  - `CONTRIBUTING.md`
  - `pyproject.toml`
  - `package.json`
  - `.github/workflows/zulip-ci.yml`
  - `manage.py`
  - `zproject/settings.py`
  - `zproject/urls.py`
  - `tools/run-dev`
  - `tools/test-backend`
  - `tools/lint`
  - `web/src/compose.ts`
  - `web/src/transmit.ts`
  - `web/src/channel.ts`
  - `web/src/server_events.js`
  - `web/src/server_events_state.ts`
  - `zerver/views/message_send.py`
  - `zerver/actions/message_send.py`
  - `zerver/lib/message.py`
  - `zerver/lib/queue.py`
  - `zerver/tornado/django_api.py`
  - `zerver/views/events_register.py`
  - `zerver/lib/events.py`
  - `zerver/tornado/views.py`
  - `zerver/views/streams.py`
  - `zerver/lib/streams.py`
  - `zerver/models/messages.py`
  - `zerver/models/streams.py`
  - `zerver/models/users.py`
  - `zerver/views/upload.py`
  - `zerver/lib/upload/__init__.py`
  - `zerver/lib/attachments.py`
  - `zerver/worker/queue_processors.py`
  - `zerver/worker/missedmessage_emails.py`
  - `zerver/webhooks/zapier/view.py`
  - `zerver/lib/webhooks/common.py`
  - `docs/development/setup-recommended.md`
  - `docs/testing/testing.md`

## What I did not run

- `./tools/provision`
- `./tools/run-dev`
- `./tools/test-backend`
- `./tools/lint`
- `./tools/test-js-with-node`
- `./tools/test-js-with-puppeteer`

Reason: those are higher-cost environment and test commands; this pass prioritized code-grounded documentation without requiring full setup or external services.

## Uncertainties

- Some operational behavior is documented from source reading rather than live execution.
- I did not inspect every secondary subsystem such as billing/corporate, all webhooks, or every management command in depth.
- A few suggested tickets are deliberately docs/test oriented to stay realistic without making speculative product requests.

