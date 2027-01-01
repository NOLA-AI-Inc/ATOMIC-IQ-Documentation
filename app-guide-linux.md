# Using AtomicIQ on Linux

Install, startup, and local file details for Linux. Use the Debian package on
a Debian 12 or Ubuntu 24.04 computer. Use Docker Compose on a server, on other
distributions, or for NVIDIA GPU inference. For the shared application walkthrough
(Chat, Library, Validator, Marketplace, Curator, Account, Settings), see
[Using AtomicIQ](app-guide.md). For Windows, see
[Using AtomicIQ on Windows](app-guide-windows.md).

## Install

### Debian and Ubuntu package

Requires 64-bit (x64) Debian 12 or Ubuntu 24.04. The package includes the app,
its Python runtime, and a CPU build of `llama.cpp`. It does not use a GPU.
Allow about 3 GB of free disk space for the app, plus several GB for the models
and space for source documents.

1. Download the latest `.deb` package from
   [downloads.nola-ai.app/debian](https://downloads.nola-ai.app/debian).
2. In the directory that contains the download, install it with APT, which also
   installs the system libraries it needs:

   ```bash
   sudo apt install ./atomiciq_*_amd64.deb
   ```
3. Start AtomicIQ as your regular user, not as root:

   ```bash
   atomiciq
   ```

   Or choose **AtomicIQ** from the applications menu, which opens a terminal
   for the running app.

The first launch downloads the models into `~/ATK/models`, so it needs internet
access and can take several minutes. AtomicIQ then opens
`http://127.0.0.1:8880` in your browser.

To update, close AtomicIQ, download the newer `.deb`, and install it the same
way. Keep only the newer file in the directory, or type its full name.
`sudo apt remove atomiciq` removes the app and keeps your configuration,
corpus, and models in `~/ATK`.

### Docker Compose

Requires Docker and the Docker Compose plugin. An NVIDIA GPU is recommended;
AMD GPUs are not supported. To use the GPU, install the NVIDIA Container
Toolkit (`nvidia-smi` should work inside containers). AtomicIQ also runs on the
CPU, which works for evaluation but is not recommended for production
workloads. Self-hosting requires accepting the license agreement shown at
[atomizer.ai/get-started](https://atomizer.ai/get-started).

AtomicIQ runs as one container, `atk-ee`. It includes the app, its own
`llama.cpp` `llama-server`, and the embedded corpus store (LanceDB + RocksDB +
OverGraph), so there is no model server or database to run alongside it.

1. Create a project directory and save the following as `docker-compose.yml`.
   This pulls the published image, `ghcr.io/nola-ai-inc/atomiciq`. No local
   build or source checkout is required. On a computer without an NVIDIA GPU,
   delete the `deploy` section; Docker refuses to start the container with it.

   ```yaml
   services:
     atk-ee:
       image: ghcr.io/nola-ai-inc/atomiciq:${TAG:?Set TAG in .env to a release tag}
       environment:
         ATOMIC_ENGINE: atomiciq
         models__hf_token: ${HF_TOKEN:-}
       volumes:
         - ./data:/app/data
       ports:
         - "${ATK_BIND_HOST:-127.0.0.1}:${ATK_PORT:-8880}:8880"
       # Delete this "deploy" section on a computer without an NVIDIA GPU.
       deploy:
         resources:
           reservations:
             devices:
               - driver: nvidia
                 count: 1
                 capabilities: [gpu]
       restart: unless-stopped
   ```

2. In the same directory, save the following as `.env` and adjust if needed.

   `TAG` is the release to run. Use the tag of the newest release on the
   [releases page](https://github.com/NOLA-AI-Inc/ATOMIC-IQ-Documentation/releases/latest).
   Do not use `latest`: that image tag is an older version that does not work
   with this file.

   `ATK_BIND_HOST` defaults to `127.0.0.1`, so the UI/API port is only reachable
   from the Docker host itself. Docker otherwise publishes a port on every
   network interface, which would expose AtomicIQ to your whole LAN. If you are
   deploying to a server and want to reach it from other machines, set
   `ATK_BIND_HOST=0.0.0.0` (or a specific interface IP) here, ideally behind a
   reverse proxy or firewall rule that restricts who can connect.

   Set `HF_TOKEN` only if you choose a model that is gated on Hugging Face.

   ```bash
   TAG=v2026.12.31.933
   ATK_PORT=8880
   ATK_BIND_HOST=127.0.0.1
   # HF_TOKEN=
   ```
3. Start AtomicIQ:

   ```bash
   docker compose up -d
   ```
4. Watch startup. The first start needs an internet connection: it downloads
   the bundled 4B model (Gemma 4 E4B, about 4.3 GB) and the smaller search and
   document models into `./data/models`. After that, AtomicIQ runs offline.

   ```bash
   docker compose logs -f atk-ee
   ```
5. Open `http://localhost:8880` (or your `ATK_BIND_HOST`/`ATK_PORT` override) in
   your browser. Chat works once the model is ready. To check, read the health
   endpoint: `inference_server` shows the download progress, then
   `"online": true`.

   ```bash
   curl http://localhost:8880/v1/health
   ```

#### Move from the two-container setup

Earlier versions of this guide ran `llama-server` in a second container with a
2B model. On Linux, the current release cannot open a library made with that
setup. Do not start it on your old `data/` directory: it adds files there that
stop search from working, even if you go back to the old version.

Use a new directory instead:

1. In the old directory, run `docker compose down`. Leave its files as they are.
2. Follow the steps above in a new directory.
3. Create your account and add your documents again.

Keep the old directory until you have moved everything. To open the old library
again, run `docker compose down` in the new directory, then
`docker compose up -d` in the old one.

#### Update to a newer release

Back up your data first. The container owns some of these files, so the copy
needs `sudo`:

```bash
docker compose down
sudo cp -a data data-backup
```

Then set `TAG` in `.env` to the new release's tag and run `docker compose up -d`.

## License and third-party notices

The Debian package installs the license agreement at
`/usr/share/doc/atomiciq/LICENSE.md` and the dependency inventory at
`/usr/share/doc/atomiciq/third-party-licenses.json`.

The application image includes the ATOMICIQ single-machine,
non-distribution license agreement and generated third-party notices at
`/app/LICENSE`. This file is included directly in the image layers; it does
not depend on a data volume or a startup download. `/app/LICENSE.md` contains
the same text. Use the agreement bundled with your image tag when reviewing
the terms for that release.

To read it from a running stack:

```bash
docker compose exec -T atk-ee cat /app/LICENSE
```

To read it without starting the application, override the image entrypoint:

```bash
docker run --rm --entrypoint cat ghcr.io/nola-ai-inc/atomiciq:v2026.12.31.933 /app/LICENSE
```

Replace the tag with your installed release tag to inspect that exact release.
The machine-readable dependency inventory is included at
`/app/third-party-licenses.json` in release builds. Any missing license evidence
is marked for review; generated notices do not replace the individual
third-party license terms. Downloaded models are subject to their own
licenses.

## Start and reopen the interface

### Debian and Ubuntu package

Run `atomiciq`, or choose **AtomicIQ** from the applications menu. Choosing the
menu entry again keeps the running app. To stop AtomicIQ, press Ctrl+C in its
terminal or close that terminal.

If port `8880` is in use, choose another:

```bash
community__api_port=8881 atomiciq
```

### Docker Compose

After the initial install, run `docker compose up -d` from the project
directory any time to (re)start AtomicIQ, then open `http://localhost:8880`
once `http://localhost:8880/v1/health` responds. The
published port is fixed by `docker-compose.yml` (override with the
`ATK_BIND_HOST`/`ATK_PORT` variables in `.env`), so there is no launcher port
file to read.

## Local files

### Debian and Ubuntu package

AtomicIQ keeps its files in `~/ATK`: configuration in `config.env`, models in
`models/`, and logs in `atk.log` and `llama-server.log`. The embedded corpus
store is in `iq-stores/`.

### Docker Compose

The Docker Compose deployment keeps runtime state in the bind-mounted `data/`
directory next to your `docker-compose.yml`: downloaded models under
`data/models/`, persistent configuration in `data/config.env`, and the
embedded corpus store alongside them. There is no `launcher_ports.env`; the
API is always published on `http://localhost:8880` by default. Use
`docker compose logs -f atk-ee` for the application log. It is also saved in
`data/atk.log`, and the model server's log is in `data/llama-server.log`.
