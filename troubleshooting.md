# Troubleshooting AtomicIQ

Start with the narrowest failing layer. A reachable health route does not prove
that authentication, corpus processing, or the attached `llama.cpp` inference
server is ready.

## Collect the basics

Before changing configuration, record:

- effective `ATOMIC_API_URL`;
- `inference_server.online` from `/v1/health`;
- the screen or API route that failed;
- HTTP status and response detail;
- whether the failure affects one user or every user; and
- a short, redacted excerpt from `atk.log`.

Never include API keys, access tokens, cookies, model credentials, or private
corpus text.

## The app does not open a browser

On macOS, AtomicIQ is a menu-bar application. Confirm its menu-bar item
is running, then inspect:

```bash
grep '^ATOMIC_API_URL=' "$HOME/Library/Application Support/ATK/launcher_ports.env"
tail -n 100 "$HOME/Library/Application Support/ATK/atk.log"
```

Open the recorded URL manually. The launcher prefers `8880` but automatically
selects another free port when necessary.

On Windows, open **AtomicIQ** from the Start menu and wait for the desktop
window to finish starting the bundled backend. First-launch model downloads
can take several minutes. Inspect `%LOCALAPPDATA%\ATK\logs\atk.log`,
`atk.server.log`, and `atk.err.log` in the same directory for startup errors.
The default interface URL is `http://127.0.0.1:8880/`. If the launcher reports
that port `8880` is in use, close the conflicting service and relaunch AtomicIQ.

On Linux with the Debian package, read the terminal that runs `atomiciq`, and
`~/ATK/atk.log` and `~/ATK/llama-server.log`. The first launch downloads models,
which can take several minutes. Then open `http://127.0.0.1:8880/` manually.

With Docker Compose on Linux, AtomicIQ does not open a browser itself. Check
the container's status and log instead:

```bash
docker compose ps
docker compose logs -f atk-ee
```

Open `http://localhost:8880` manually once `http://localhost:8880/v1/health`
responds; this port is fixed by default (`ATK_PORT` in `.env`) and does not
change between runs.

The first start downloads several GB of models into `./data/models`, so Chat is
not ready right away. Use `docker compose logs -f atk-ee` to follow the
download. If `docker compose ps` also lists a `llama-server` container, you are
on the older two-container setup. See
[Move from the two-container setup](app-guide-linux.md#move-from-the-two-container-setup).

## Library does not open after a Docker update

If `/v1/health` reports `This library needs a supported legacy data migration
before it can open`, the `data/` directory was made by the older two-container
setup. The current release cannot open it on Linux. Stop the container with
`docker compose down`, and follow
[Move from the two-container setup](app-guide-linux.md#move-from-the-two-container-setup).

## Health endpoint cannot connect

On macOS:

```bash
ATOMICIQ_URL=$(sed -n 's/^ATOMIC_API_URL=//p' "$HOME/Library/Application Support/ATK/launcher_ports.env")
curl -sS --max-time 5 "$ATOMICIQ_URL/v1/health"
```

On Windows, check the default local endpoint from PowerShell:

```powershell
curl.exe -sS --max-time 5 http://127.0.0.1:8880/v1/health
```

On Linux, the port is fixed by default:

```bash
curl -sS --max-time 5 http://localhost:8880/v1/health
```

If it fails:

1. On macOS, confirm the menu-bar app is running; on Windows, confirm the
  installed AtomicIQ desktop app is running; on Linux, confirm the terminal
  running `atomiciq` is open or, with Docker Compose, that the `atk-ee`
  container is running with `docker compose ps`.
2. On macOS, re-read `launcher_ports.env`; do not assume port `8880`. On
  Windows the port is `8880` by default; on Linux it is `8880` unless you
  set another port.
3. Inspect the end of `atk.log` (macOS), the files under
  `%LOCALAPPDATA%\ATK\logs\` (Windows), `~/ATK/atk.log` (Debian package), or
  `docker compose logs --tail 100 atk-ee` (Docker Compose) for a startup or port error.
4. Quit and relaunch the app (macOS, Windows, or Debian package) or use
  `docker compose restart atk-ee` (Docker Compose) after preserving useful error details.
5. Confirm security software or a firewall is not blocking loopback
   connections.

## Health responds but `inference_server.online` is `false`

This means the HTTP service is up but the attached `llama.cpp` server is not
reachable — Chat and Tasks requests will fail or hang even though `/v1/health`
itself returns `200`.

- On a first run, wait for the GGUF download to finish (see "The app does not
  open a browser" above); this can take several minutes depending on
  connection speed.
- On macOS, Windows, and the Debian package, confirm the bundled `llama.cpp`
  sidecar has started a process listening on `127.0.0.1:8100`.
- With Docker Compose, the same sidecar runs inside the `atk-ee` container.
  Check `docker compose logs --tail 100 atk-ee` and `data/llama-server.log` for
  a download or startup error.
- If you set `llm__llamacpp_gguf_repo` or `llm__llamacpp_gguf_filename`, confirm
  they name a file that exists in that repository.
- If `models__allow_hf_model_download=0`, confirm the GGUF and embedding
  model were copied into `~/Library/Application Support/ATK/models/`
  (macOS), `%LOCALAPPDATA%\ATK\models\` (Windows), `~/ATK/models/` (Debian
  package), or `./data/models/` (Docker Compose) manually.

## The interface loads but login fails

- Confirm the local service is healthy.
- Check whether registration is restricted to organization-approved email
  addresses.
- Refresh the browser to obtain current session and CSRF state.
- Sign out and sign in again after an app restart or credential change.
- Inspect the response detail for `/api/v1/auth/*`; do not share its tokens.

## API returns `401 Unauthorized`

The request has no accepted session or API key, or the key was revoked.

- Create a fresh, dedicated key in **Account**.
- Send it as `Authorization: Bearer atk_...` or `X-API-Key: atk_...`.
- Confirm no shell quoting or whitespace altered the value.
- Verify the integration points to the same AtomicIQ instance where the
  key was created.

The complete key is displayed once. Losing it requires creating a replacement,
not recovering it from AtomicIQ storage.

## API returns `403 CSRF token missing`

The bearer credential may be valid. AtomicIQ also protects authenticated POST, PUT,
PATCH, and DELETE requests with a double-submit CSRF check.

Your client must:

1. retain the `fullauth_csrf` cookie issued by a safe GET;
2. send that cookie on the state-changing request; and
3. echo its value in `X-CSRF-Token`.

Follow the complete example in [Local API reference](api-reference.md). A stale
or rotated CSRF response should trigger one cookie refresh and one retry, not an
unbounded retry loop.

## API returns another `403`

The authenticated user may lack the required permission. Common boundaries are:

| Operation | Permission |
|---|---|
| Grounded Chat and Tasks | `inference:use` |
| Corpus reads | `corpus:view` |
| Upload, process, or clear corpus | `corpus:ingest` |
| View or change settings | settings permissions assigned by the server |

Do not work around permission failures by sharing a more powerful personal key.
Ask an administrator to grant the appropriate role or create an integration
identity consistent with organizational policy.

## Upload succeeds but the document is absent

An accepted upload can still be queued or fail during extraction.

1. Check Library → Explore → Catalog processing status.
2. Check `GET /v1/ingest/jobs` for the job's state.
3. Confirm the file type is PDF, DOCX, TXT, Markdown, a spreadsheet/CSV
   format, or JSON Lines.
4. Supply title, author, category, and publication date for ordinary documents.
5. Try a small, text-based source to isolate format from service health.
6. Inspect `atk.log` for extraction, embedding, or store errors.

Do not repeatedly upload the same large file until you understand whether the
first request is still processing.

## Grounded answers are empty or generic

- Confirm the source appears in the Library catalog.
- Confirm `inference_server.online` is `true`.
- Ask a question whose answer is unique to that source.
- Inspect the `citations` event rather than judging only the prose; check
  `answerable` and the returned `segments`.
- Add consistent metadata and categories.
- Split broad documents into coherent sections when retrieval is too diffuse.

If a source says nothing about the question, the correct result may be a
visible knowledge gap.

## Chat is slow or appears stuck

`llama.cpp` cold start, retrieval, and generation have different timing. A
client should stream the `crawl_status` phases, stream answer deltas, allow
cancellation, and use a longer idle timeout for the first request after
launch or a model download.

Check the log before restarting a working cold start. If every request stalls,
confirm `inference_server.online` and inspect Settings for the configured
`llm__llamacpp_base_url` and model files.

## Streaming text is malformed

`/v1/chat/stream/v2` returns Server-Sent Events, not one JSON document. Parse
each `data:` frame independently. Only `choices[0].delta.content` is assistant
text; `crawl_status`, `routing`, `carets`, and `citations` payloads have their
own shapes. End the stream on `[DONE]`.

See [Local API reference](api-reference.md) for current event types.

## A Settings change did not persist

- Confirm the field exists in `/v1/settings/schema`.
- Use the Settings screen or supported settings routes.
- Distinguish a runtime update from a persistent update.
- Restart AtomicIQ when the setting requires it.
- Reopen Settings and verify the effective value after restart.

Avoid manually adding unknown keys to `config.env`; unsupported names can make
startup validation fail.

## Find logs and configuration on macOS

```text
~/Library/Application Support/ATK/launcher_ports.env
~/Library/Application Support/ATK/config.env
~/Library/Application Support/ATK/models/
~/Library/Application Support/ATK/iq-stores/
~/Library/Application Support/ATK/atk.log
~/Library/Application Support/ATK/atk.*.log
```

The app may rotate logs. Capture the relevant time window soon after a failure.
Treat configuration and logs as sensitive because they can reveal local paths,
user details, provider names, or source identifiers.

## Find logs and configuration on Windows

Paste `%LOCALAPPDATA%\ATK\` into File Explorer's address bar. Important paths:

```text
%LOCALAPPDATA%\ATK\config.env
%LOCALAPPDATA%\ATK\models\
%LOCALAPPDATA%\ATK\iq-stores\default\
%LOCALAPPDATA%\ATK\logs\atk.log
%LOCALAPPDATA%\ATK\logs\atk.server.log
%LOCALAPPDATA%\ATK\logs\atk.err.log
```

Capture the relevant log window soon after a failure and redact sensitive
configuration, local paths, and user details before sharing it.

## Find logs and configuration on Linux

With the Debian package, configuration is in `~/ATK/config.env` and logs are in
`~/ATK/atk.log` and `~/ATK/llama-server.log`:

```bash
tail -n 100 ~/ATK/atk.log ~/ATK/llama-server.log
```

With Docker Compose, runtime state lives in the bind-mounted `data/` directory
next to your `docker-compose.yml`. Logs are in `data/atk.log` and
`data/llama-server.log`, and Docker shows the application log too:

```bash
docker compose ps
docker compose logs --tail 100 atk-ee
tail -n 100 data/llama-server.log
```

Treat this log output as sensitive for the same reasons as the macOS files.

## Report a reproducible issue

Include:

```text
Platform (macOS / Windows / Linux) and architecture:
effective AtomicIQ URL (no credentials):
inference_server.online (from /v1/health):
screen or HTTP method/path:
time of failure:
HTTP status and redacted detail:
expected result:
actual result:
smallest reproduction:
relevant redacted log lines:
```

State whether the same action succeeds in the shipped interface. That separates
an API/client problem from a service or corpus problem.
