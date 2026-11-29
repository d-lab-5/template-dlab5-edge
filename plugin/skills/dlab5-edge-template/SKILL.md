---
name: dlab5-edge-template
description: Making and working in a D-LAB-5 EDGE: the local Python app (Flask page, MCP server, AI chat) that a person, a home server or a robot runs and links to a cloud made from template-dlab5-cloud. An edge is ERP-LAB-5/python-tool-template plus the template-dlab5-edge Copier layer (cloud link with the RFC 8628 device flow, token renewal, A-Box sync, jobs, first start, chat proposals, a localhost-only guard, installers, edge_kind human | iot (Node-RED) | robot (ROS 2)). Use to start a new edge, add the edge layer to a tool, update either template, or when a repo shows the tells: a `<package>/edge/` folder with cloud.py, sync.py, routes.py and settings.py, a `.copier-answers.edge.yml`, scripts/edge-wire.py. Covers who owns which file, the two-step generation, where product decisions go (settings.py), the wire rules (426, 410 vs Gone, tenant from the token), and the traps already hit (ffmpeg/claude stderr deadlocks, tokens lapsing while unused).
---

# D-LAB-5 edges (template-dlab5-edge)

An **edge** is the local half of a cloud-and-edge product: it makes or holds
what the cloud shows, and keeps what must stay private. Examples: the
Mediathek edge (a person's PC: photos, films, faces), DigitalHome's
`digitalhome-edge` (a home server with Node-RED; Node.js, same wire). The
cloud half is template-dlab5-cloud (skill **dlab5-cloud-template**); the
patterns both follow are the blueprint (skill **dlab5-cloud-edge-blueprint**).

## Making one

```bash
COPIER=~/.local/share/dlab5-tools/copier/bin/copier      # see pytool-kit:new-tool
"$COPIER" copy --trust --defaults --data tool_name=fleet-edge --data title="Fleet Edge" \
  --data port=8772 gh:ERP-LAB-5/python-tool-template ~/D-LAB-5/fleet-edge
cd ~/D-LAB-5/fleet-edge && git init -b main && git add -A && git commit -m "Start fleet-edge from the D-LAB-5 tool template"
"$COPIER" copy --trust --data-file .copier-answers.yml -a .copier-answers.edge.yml \
  --data edge_kind=human --data cloud_name="Fleet" --data tenant_noun=team --data space_noun=board \
  gh:d-lab-5/template-dlab5-edge .
./test.sh && ./run.sh
```

Ports: check `ss -ltn` and other tools' answers (8765, 8766, 8770, 8771 taken).
`scripts/edge-wire.py` runs as a Copier task and adds, once, the layer's
lines to the tool's own files (pyproject, requirements.txt, app.py,
mcp_server.py, the page). It prints what it could NOT wire: do those by hand
(docs/edge.md in the tool says how).

## Who owns what

| | Owner | On `copier update` |
|---|---|---|
| `<pkg>/core/` | base template | rewritten — never edit; fix upstream (python-tool-template) |
| `app.py`, `mcp_server.py`, `templates/`, `static/`, `pyproject.toml`, `requirements.txt` | the tool | kept |
| `<pkg>/edge/*.py`, `edge/static/`, `edge/bridges/`, `scripts/install*`, `scripts/publish-to-cloud.sh`, `tests/test_edge_*.py` | edge layer | rewritten — change `settings.py` instead |
| `<pkg>/edge/settings.py`, `edge/ontology/`, `__main__.py` | the tool | written once, kept |

```bash
copier update --trust                                   # the base
copier update --trust -a .copier-answers.edge.yml       # the edge layer
```

**Product decisions go in `edge/settings.py`**: the chat's prompt and
`CHAT_ALLOWED` (what a chat proposal may call), `SINGLE_VALUED` facts (a
merge conflict when both sides change them), `FIRST_START` steps (models,
downloads). Register the tool's own background work with
`edge.jobs.JOBS.register(kind, run)`, and its changing MCP tools with
`edge.mcp_tools.act()` so the chat panel turns them into proposals.

**The chat remembers, on this computer only.** Waiting proposals survive a
restart (`chat-proposals.json`, rechecked against `CHAT_ALLOWED` on read);
ids are `p<run>-<n>`, so a card from an earlier run never confirms a newer
proposal. The person's decisions are told to Claude before their next
message, and `proposals()` lists every outcome, including why a confirmed
one failed. The last ten conversations can be read again and continued
(`chat-history.json`; the transcript is copied into the new run's private
folder for `--resume`). A tool whose page has a selection sets
`CHAT_SELECTION` (and optionally `CHAT_SELECTION_NOTICE`) in settings.py and
gives Claude its own tool that reads the items; `CHAT_TITLE_SKIP` keeps
page-written prompts out of history titles.

**The panels use the tool's core** (python-tool-template core.js, v0.5 and
later): every button carries `data-help`, shown above it after a delay, and
what the person starts (linking, confirming, continuing a conversation)
shows the core's loading card; polling and the streaming answer stay quiet.
Give the tool's own buttons `data-help` too, never `title=`. Those three are optional: an
edge whose settings.py predates them works unchanged.

**Where stage and prod meet is `SYNC_SCOPE`.** `"merged"` (the default) keeps
one local copy of each A-Box and syncs it with every linked connection, so
what is added in stage reaches prod. `"per-connection"` gives each connection
its own folder (`<data>/<connection>/`, from `knowledge.scope_dir()`), syncs
it with that connection alone, and lets the page switch between them: put
`<div id="edge-env"></div>` in the side bar, name the clouds in
`ENVIRONMENTS = {"prod": "https://<site>", "stage": "https://stage.<site>"}`,
and drop the tool's caches in `routes.ON_SWITCH`. A tool keeping files of its
own uses `scope_dir()`, never `data_dir()`, for them; keys stay in
`data_dir()`. Spaces are matched by name once, then by id
(`.sync/<connection>/spaces.json`), so a rename in the cloud keeps the local
graph; one removed there is reported `gone`, never deleted. `sync.listing()`
gives the space list without a call. Linking needs only the cloud's site: it
publishes `/.well-known/dlab5-edge.json` (`scripts/well-known.mjs` in the
cloud template), which `cloud.discover()` reads.

Copy the cloud's `packages/ontology` (tbox/, shapes/) into `edge/ontology/`
so the edge validates A-Boxes exactly as the cloud does.

**Decisions and diagrams** of a product with a cloud and edges live in its
public `<product>-shared` repository, made from `d-lab-5/template-dlab5-shared`
and built into docs.dlab5.net; the edge cites them as "ADR-00NN in
`<product>-shared`". See the `dlab5-shared-docs` skill.

## The page

- **Every subscreen has a way back.** A view opened from another, a panel and
  a dialog each show a **Back** or **Cancel** where the eye starts: top left
  on a view, beside the main button in a dialog, and Escape closes a dialog.
  Back returns to the view it came from, else to its parent. The cloud's
  pages follow the same rule (the `dlab5-cloud-template` skill).

## Wire rules (docs/specs/edge-cloud-api.md in the cloud)

- Every call carries `X-Edge-Version`; **426** means update the edge.
- **410 bare = revoked** (forget the token, re-pair). **410 with a product
  error code = one item gone** (`cloud.Gone`): never treat it as a revoke.
- 403 `no_tenant`: linked before it had a tenant; link again.
- The cloud takes the tenant from the **token row**, never from a body.
- Spaces are matched by **name** (`cloud.space_slug`): ids differ between sites.
- Several clouds at once: each is a **connection** (sandbox, stage, prod) with
  its own token in `~/.config/<tool>/cloud.json` (0600).

## Traps already hit

- **A subprocess's stderr must be drained while it runs.** ffmpeg logging an
  error per frame filled the pipe and hung publishing for nine hours at 0 %
  CPU. The layer's chat drains it; do the same for any tool subprocess, and
  add a no-progress watchdog.
- **ffmpeg exits 0 without writing an image** (a seek past the last frame, an
  fps filter on a sub-second clip): check the output file, fall back.
- **Tokens renewed only "on the next call" lapse on an unused edge.** The
  layer's keeper renews at start and twice a day and shows failures
  (`rotate_error`). Do not remove it.
- **Restart the edge together with a page change**: a cached template with a
  new app.js breaks the page ("connections gone").
- **`core/` fixes belong upstream**: the localhost-only guard (DNS rebinding)
  was first made in a tool's core/ and would have been lost on update; the
  layer now installs it itself, and python-tool-template got a PR.
- **An edge looks like its cloud, not like the edge it was copied from.**
  Maker-5's edge took digitalhome-pro-edge's green and IBM Plex and its
  cloud kept the template's slate and sky blue: one product, two looks.
  Redefine the core tokens in the tool's `static/style.css` with the
  cloud's `packages/site/src/styles/tokens.css` values (light and dark, the
  same font), and match the icon, `manifest.webmanifest` and the
  `theme-color` meta. Both start in the device's theme until the person
  chooses (core.js on the edge, the pre-paint script in the cloud's
  `gatsby-ssr.tsx`). The brand pairs with the cloud's: `<Product> edge`
  beside the cloud's domain.
- **`TENANT_NOUN` and `SPACE_NOUN` in settings.py are the cloud's words.**
  Change them together with the cloud's `packages/i18n`, and the edge's own
  page texts with them (Maker-5: organisation and workspace; the edge's
  side list says "Workspaces"). Routes, MCP tool names and their
  parameters keep their old names, so clients keep working.
- On a ROS 2 workstation, run tests with `./test.sh` (it unsets PYTHONPATH),
  never bare pytest.

## Opening an edge to the network

In a checkout, `./run.sh` is this computer only and `./run-lan.sh` (Windows
`run-lan.cmd`) is this computer and its network; both replace an instance
already on the port. The layer owns `run-lan.*`; the base owns `run.*`.
The installers write two start commands, both through `edge/start.py`:
`<tool>-start` (this computer only) and `<tool>-start-lan` (this computer and
its network, `--host 0.0.0.0`). Each stops an edge already running on its
port, so switching is running the other one; a restart from the page keeps
the mode. `<PREFIX>_EDGE_LAN=1` at install starts the LAN one. It needs a
base with python-tool-template #8 (the computer's own names on 0.0.0.0).

From another computer:
- **The page, the knowledge and syncing** work as on this computer.
- **The chat needs its key.** This computer's chat panel shows it under
  *Other computers*, with links that carry it in the fragment
  (`#chat-key=…`, never sent to a server). Given once, the browser keeps a
  cookie derived from the key for 30 days; *New key* signs every other
  computer out. The key is in `<data>/chat-key` (0600) and never printed to
  the log. `settings.CHAT_ON_NETWORK = False` keeps the chat here only.
  Claude has the same tools as here: this edge's MCP tools, no shell, files
  or web, and changes wait for a click.
- **Stays here:** adding, choosing or forgetting a connection
  (`routes.HERE_ONLY`), confirming a proposal that does one of those, the
  key itself, and the MCP server's proposal routes (`CHAT_HERE_ONLY`).
  Shutdown, restart and update are refused by the core.

The network is plain HTTP: the cookie crosses it in the clear, which is
fine at home and wrong on a shared network. A new route that runs Claude
goes under `/api/chat`; one that touches a token goes into `HERE_ONLY`.

## Releasing to the cloud

`scripts/publish-to-cloud.sh ../the-cloud-repo` builds the wheel, fills the
installers with its SHA-256, writes `backend/edge-release/` there; commit and
push the cloud repo. Raise the cloud's `MIN_EDGE_VERSION` only afterwards.

## Testing the layer itself

In template-dlab5-edge: `./test.sh` makes a human, iot and robot edge from the
base and the working tree, runs each tool's tests, starts it, checks the
guard, and round-trips an update. `BASE_REF=HEAD` takes the base at a
commit, for a base change that is not tagged yet. Copier refuses a dirty
working tree here (`pathspec … did not match`): commit first, even as a wip.
