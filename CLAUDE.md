# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Principles

Behavioral guidelines to reduce common mistakes. They bias toward caution over speed; for trivial tasks, use judgment.

### Think before coding

Don't assume. Don't hide confusion. Surface tradeoffs.

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### Simplicity first

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### Surgical changes

Touch only what you must. Clean up only your own mess.

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that _your_ changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

### Goal-driven execution

Define success criteria. Loop until verified.

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

These guidelines are working if: fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and
clarifying questions come before implementation rather than after mistakes.

## No Python, no tests, no coverage gate

`git ls-files` returns **24 files**: one `.proto`, three generated files under `docs/`, five Markdown docs,
the `Makefile`, `Dockerfile.utils`, `install_nvm.sh`, `LICENSE`, three config files, two workflows, the
release tooling under `scripts/` (two bash scripts and two stdlib-only Python scripts: the credential-hygiene
check and `test_release_driver.py`, the driver's tests) and `doc_rendering/` (a stdlib-only reflow script, its
tests and a README). There is no `pyproject.toml`, no `uv.lock`, no
`package.json` and no API code, so the fleet-wide loguru/pytest conventions have nothing to apply to here and
the honest answer to "what is the coverage?" is **not applicable**: the only tests are the release driver's,
run by `python3 scripts/test_release_driver.py`, and the reflow script's (`python3 -m pytest doc_rendering`).
Do not invent a coverage gate, and do not go looking for a `uv run --frozen …` equivalent.

The one convergence check that does exist is `git diff --exit-code docs/` after `make build_docs` (below).

**A file, service, message or enum description is one paragraph per source line.** protoc-gen-doc renders them
with `{{p .Description}}`, which starts a new paragraph at every newline, so a description wrapped at 120
characters is published broken mid-sentence (field, enum-value and method comments are inserted raw and wrap
freely). `make doc_rendering_check` enforces it (the `Generate API Documentation` workflow and `make release` run
it), `make doc_rendering_fix` reflows; rules and the `&#10;` convention inside `<pre>`: `doc_rendering/README.md`.

## Git Commits

- **Never include Claude as author or co-author** in commit messages, PR descriptions, or any other text. Do not add
  `Co-Authored-By: Claude…` trailers, "Generated with Claude Code" footers, or any similar attribution.
- The user's own git author identity (already configured in git) is the only identity that should appear on commits.
- This rule overrides the default Claude Code commit-template guidance.
- **Never prepend the JIRA ticket ID** (e.g. `[OND211-2386]`) to the commit subject yourself. The `giticket` pre-commit
  hook reads the ticket from the branch name (`(feature|bugfix|support|hotfix)/<TICKET>-…`) and prepends `[<ticket>]`
  (with a trailing space) automatically. Writing the prefix manually produces a duplicate like
  `[OND211-2386] [OND211-2386] feat: …`. Write the subject as plain Conventional Commits (`feat: …`, `fix(scope): …`,
  `docs(types): …`) and let the hook add the prefix on commit.

## General Principles

- Follow existing patterns before introducing new abstractions.
- Keep changes minimal and consistent with surrounding code.
- Validate inputs early with descriptive, context-rich error messages.
- Use context managers for files, sockets, and thread pools.
- Prefer region comments for grouping methods in files that already use them.
- End edited Markdown and YAML files with a trailing newline.

## Client-release orchestration (`release_all_clients`)

- All eleven clients (`CLIENTS`: python nodejs typescript angular js cpp csharp go java php rust) go through
  `scripts/release_client.sh`, ported from ondewo-sip-api; `README.md` § "Automatic Release Process - Clients"
  has the state tables. `python3 scripts/test_release_driver.py` pins them against fake clients.
- **No T2S client implements `release_preflight` / `release_verify` yet**, so every one is a LEGACY client:
  released through its own `ondewo_release` exactly as before, verified by the tag on origin plus the
  published GitHub release (`CLIENT_GITHUB_API_PREFIX`). Do not make the driver require the contract until
  the client repos carry it, or every T2S client becomes unreleasable. A client with ONE of the two targets fails.
- It **fails loudly** on a genuine client-release error: `ondewo_release` runs under `set -o pipefail` into
  `tee`, and **marker files** (`.already_released_marker-`, `.incomplete_marker-`, `.unknown_marker-<client>`,
  written only when `release_all_clients` sets `CLIENT_STATUS_MARKERS=yes`) tell SKIP / INCOMPLETE / UNKNOWN
  apart from FAILED, because make flattens recipe exit codes to 2. Do not regress either.
- **Bounded parallelism:** `release_all_clients_after_preflight` feeds `CLIENTS` to `xargs -P $(RELEASE_JOBS) -I{} $(MAKE) release_client_job RELEASE_JOB_CLIENT={}` (`RELEASE_JOBS?=2`; `release_all_clients` checks it is a positive integer before the devops-accounts clone, and the release target checks again: `xargs -P 0` would mean unbounded; `RELEASE_JOBS=1` is sequential in `CLIENTS` order). `release_client_job` runs one `release_client` into `release_run_<client>.log`, writes `.client_status-<client>` and prints `START:`/`DONE:` lines; it **always exits 0**, because an exit code of 255 makes xargs stop starting the remaining clients. `scripts/release_client.sh` starts the client make without `MAKEFLAGS` and without every command-line variable, and no `ondewo-t2s-client-*` Makefile uses `RELEASE_JOBS` or `RELEASE_JOB_CLIENT` (checked: none of the 11). `TestBoundedParallelism` in `scripts/test_release_driver.py` measures the maximum concurrency with a stub per client release: 1/2/11 at `RELEASE_JOBS=1/2/11`.
- Every token-bearing recipe line is `@`-prefixed so make never echoes a secret — `docker run -e <TOKEN>`, `echo $(TOKEN) | gh auth`, `twine … -p${PYPI_PASSWORD}`, and the credential sub-make `make release $(info)` (which expands the token at runtime and is easy to miss).

## Pre-commit (language-agnostic hook set)

Only language-agnostic hooks — **markdownlint-cli2, pre-commit-hooks hygiene, conventional-pre-commit,
giticket** — no ruff/mypy/uv, because there is no Python. `docs/` is excluded via the top-level `exclude:`
so no hook rewrites generated output.

Run it as **`uvx pre-commit run --all-files`** (there is no `pre-commit` on `PATH`, and unlike the two
client-python repos nothing here is `language: system`, so `uvx` is sufficient — no `uv run --frozen`
needed). It exits 0 on a clean tree.

**Hook order is load-bearing: `conventional-pre-commit` MUST be declared before `giticket`.** Both are
`commit-msg`-stage hooks and pre-commit runs them in declaration order. giticket rewrites the subject to
`[OND232-835] feat: …`, which conventional-pre-commit rejects (it has no ticket-prefix option), so with the
order reversed _every_ commit on a `feature|bugfix|support|hotfix/OND###-####-…` branch fails. Measured on a
throwaway repo with this repo's config:

- giticket first → `giticket Passed` → `Conventional Commit Failed`, `[Bad commit message] >> [OND232-835]
  feat: a valid conventional subject`, nothing committed.
- conventional first → `Conventional Commit Passed` → `giticket Passed` → committed as
  `[OND232-835] feat: a valid conventional subject`.

It was invisible before only because recent work happened on `master`, where giticket's regex does not match.

Hook revs, each resolved with `git ls-remote --tags --refs … | sort -V`. Do not "upgrade" the last three —
they are already at their ceiling:

| hook | rev | note |
| --- | --- | --- |
| `DavidAnson/markdownlint-cli2` | `v0.23.2` | newest stable; upgraded from `v0.23.0` and it reformatted nothing here |
| `pre-commit/pre-commit-hooks` | `v6.0.0` | already newest |
| `compilerla/conventional-pre-commit` | `v4.4.0` | already newest **stable**; anything sorting later is a `-preN` pre-release of an already-released version — reject it |
| `milin/giticket` | `'1.92'` | already newest; `1.92`, `v1.92` and `master` are all commit `29a1ece`. **Keep the quotes** — unquoted `1.92` is a YAML float |

- **markdownlint `MD053` is disabled** in `.markdownlint-cli2.yaml` and must stay disabled: its auto-fix
  deletes `[comment]: <>` reference-definition markers that the release tooling greps for.
- **markdownlint RELEASE.md reformatting is content-safe**: it only strips trailing whitespace and adds blank
  lines around headings — the `## Release … <VERSION>` headings and `*****` separators that `ondewo_release`
  greps for remain intact. (Confirmed: every entry from 3.0.0 to 6.6.0 still slices to its `*****`
  terminator.)
- **giticket crashes, rather than failing cleanly, on an unborn `HEAD`** (`git rev-parse --abbrev-ref HEAD`
  exits 128 → a `CalledProcessError` traceback). This only bites when probing the hooks in a fresh
  `git init` scratch repo: make an initial `--no-verify` commit first.

## Release Makefile — the three things that silently corrupt a release

1. **`CURRENT_RELEASE_NOTES` terminates on `/^\*{5}/`, never on `/\*\*/`.** The old pattern matched the first
   inline markdown **bold** span inside the entry and truncated the GitHub release body there, and
   `gh release create -n "$(CURRENT_RELEASE_NOTES)"` reports no error for a short body. Proven: append a
   bullet after 6.6.0's `* **Try run of the CI/CD release flow.**` line and the old pattern drops it while
   the new one keeps it through the `*****` separator.
2. **`scripts/release_client.sh` inserts the generated boilerplate only when the client does not already document the
   version.** Without that guard, a client whose `RELEASE.md` was curated by hand gets a second
   `## Release ONDEWO T2S <Name> Client <VERSION>` heading, which buries the curated entry (the notes slice
   takes the first match) and trips the client's own markdownlint MD024/MD025 — neither auto-fixes, so the
   client's pre-commit aborts the release.
   The guard's regex ends `[ \t]*$`, **not** the bare `$` that `ondewo-nlu-api` uses. This is
   defensive: the boilerplate used to emit the heading with a trailing space, and a bare `$$` cannot match
   such a heading, so the guard fails open on any entry still carrying one. Measured on `origin/master`,
   no T2S client RELEASE.md currently has one — but `ondewo-nlu-client-nodejs` and `-typescript` still do.
   `GENERIC_RELEASE_NOTES` no longer emits the space, and `[ \t]*` matches the new headings equally,
   so the tolerant tail costs nothing and stays.
3. **`GENERIC_RELEASE_SECTION` / `GENERIC_RELEASE_EXTRA`** drive the client release-note heading, so a
   breaking API bump does not publish eleven client majors under "Improvements":
   `make release_all_clients GENERIC_RELEASE_SECTION='Breaking Changes' GENERIC_RELEASE_EXTRA='* …\n'`.

Verify any change to these with `make TEST` (prints the sliced notes, masks the token) and
`python3 scripts/test_release_driver.py`, which runs the real Makefile and scripts against fake client
repositories. `make -n release_all_clients` prints only the `RELEASE_JOBS` check and the wrapper line and clones nothing.

## Proto-compiler: no submodule here, and no pin to bump

There is no `.gitmodules` and no `ONDEWO_PROTO_COMPILER_GIT_BRANCH` variable in this repo — those live in the
eleven client repos. What this repo does is _push_ a version into them: `scripts/release_client.sh` rewrites the cloned
client's `ONDEWO_PROTO_COMPILER_GIT_BRANCH=tags/${ONDEWO_PROTO_COMPILER_VERSION}`, where
`ONDEWO_PROTO_COMPILER_VERSION` is pinned EXACTLY in the `Makefile` (5.17.0 since API 6.7.0). It used to be
`curl https://api.github.com/repos/ondewo/ondewo-proto-compiler/tags | … | head -1`, i.e. whatever tag GitHub's
unauthenticated listing returned first, so a new compiler tag silently moved every client mid-release. Move the
pin deliberately.

Bumping the compiler is therefore a **client-repo** change (move the submodule gitlink to the tag's peeled
commit + set that Makefile variable) and it never regenerates stubs on its own. Do not write "regenerated
with proto-compiler X" into a `RELEASE.md` entry unless `make build` actually ran in that client.

## Makefile targets that were removed, and why they are not coming back

`install_python_requirements` (and with it the `flake8` and `mypy` targets, plus the `.flake8` / `mypy.ini` /
`requirements*.txt` entries in `.gitignore`) is gone. It `wget`-ed four files from
`ondewo-t2s-client-python/master` — `requirements.txt`, `requirements-dev.txt`, `.flake8`, `mypy.ini` — and
**all four now 404** because that repo moved to `uv` + `pyproject.toml`. `wget -q -O <file>` on a 404 leaves
an empty file and exits non-zero, so it took `setup_developer_environment_locally` down with it. The
prerequisite had to be dropped in the same edit as the target: deleting one without the other turns a recipe
failure into a make _parse_ failure and kills `install_precommit_hooks` too.

## GitHub Actions — the documentation workflow is a required gate

`.github/workflows/generate-doc-and-deploy.yaml` ("Generate API Documentation") is the only CI this repository has,
and it is a **required gate, not advisory**: it runs on every push and every pull request against `master` (plus
manual `workflow_dispatch`), and its last step writes generated documentation back into `master`. Treat a red run as
a blocked merge.

**The workflow declares one `run:` block**, `make doc_rendering_check`; the other three steps are `uses:`, so
"run the CI commands locally" means that check plus building and running the Docker action yourself (see below),
not copying shell out of the YAML.

**The file is `.yaml`, not `.yml`** — a `.github/workflows/*.yml` glob matches nothing here and reads as "this repo
has no CI".

The single job (`generate-doc-and-deploy`, `ubuntu-latest`) declares exactly four steps:

1. **`Checkout 🛎️`** — `actions/checkout@v5` with `submodules: true`. There is no `.gitmodules`, so the submodule
   flag is a no-op today; do not read it as evidence that a submodule exists.
2. **`Check that the published proto descriptions render as paragraphs`** — `make doc_rendering_check` (see
   "A file, service, message or enum description is one paragraph per source line" above).
3. **`Generate documentation from ONDEWO proto files 🔧`** — `ondewo/ondewo-protoc-gen-doc-action@master`, a Docker
   action built `FROM pseudomuto/protoc-gen-doc`. Once per output format it runs
   `protoc -I. -Igoogleapis --doc_opt=/resources/templates/<format>.tmpl,index.<format> --doc_out=docs` over
   `$(find ondewo -name '*.proto' | sort)`.
4. **`Deploy 🚀`** — `JamesIves/github-pages-deploy-action@v4` with `branch: master`, `folder: docs`,
   `target-folder: docs`, guarded by `if: ${{ !env.ACT }}` so a local `act` run skips it.

### Reproducing it locally

`make build_docs` **is** step 3 — same action repository, same image, same arguments — so use it rather than
approximating:

```bash
make build_docs               # clone + docker build + docker run, exactly as CI does
git diff --exit-code docs/    # THE gate: regenerated docs must match what is committed
make clean_docs_builder
```

To prove the gate against a _clean_ tree — so an uncommitted edit cannot fake a green run — generate from a
`git archive` export instead. This is the form last run here; step 3 exited 0 and all three files came back
byte-identical:

```bash
git clone --depth 1 https://github.com/ondewo/ondewo-protoc-gen-doc-action.git /tmp/gendoc-action
docker build -t local/ondewo-protoc-gen-doc-action:t2s /tmp/gendoc-action
WS=/tmp/gendoc-ws && rm -rf "$WS" && mkdir -p "$WS"
git archive HEAD | tar -x -C "$WS" && rm -rf "$WS/docs"
docker run --rm -v "$WS":/github/workspace -w /github/workspace --user "$(id -u):$(id -g)" \
  local/ondewo-protoc-gen-doc-action:t2s html,md index    # must exit 0; do NOT pipe into `tail`, it eats the code
diff -q docs/index.html "$WS/docs/index.html" && diff -q docs/index.md "$WS/docs/index.md" \
  && diff -q docs/style.css "$WS/docs/style.css"
```

Rebuild the image every time. The action is referenced `@master` and its own base image is untagged
(`FROM pseudomuto/protoc-gen-doc`), so a stale local image is the one way this check goes green while CI does
not.

Three fidelity rules, each of which silently changes the result if broken:

- **Build the image from `ondewo/ondewo-protoc-gen-doc-action@master`; never substitute a locally installed `protoc`
  plus `protoc-gen-doc`.** The output is rendered by that repository's `resources/templates/{html,md}.tmpl`, so a
  stock protoc-gen-doc emits different Markdown and HTML and the `git diff` above degenerates into noise that hides
  a genuinely stale `docs/`.
- **Pass exactly `html,md index`.** The workflow supplies no `with:` block, so `action.yaml`'s defaults
  (`formats: html,md`, `filename: index`) are what CI actually uses.
- **Keep `--user "$(id -u):$(id -g)"` on the `docker run`.** CI runs the container as root and then throws the runner
  away; locally, dropping it leaves root-owned files in your `docs/` that you cannot subsequently rewrite.

### Sharp edges found while actually running this

- **The gate is convergence, not exit status.** Step 3 exits `0` whatever the proto contains — what a reviewer
  catches is `docs/` disagreeing with `ondewo/t2s/text-to-speech.proto`. Always finish with
  `git diff --exit-code docs/`.
- **A stale `docs/` makes CI commit to `master`.** Step 4 pushes the regenerated folder back as
  `Deploying to master from @ ondewo/ondewo-t2s-api@<sha> 🚀`. Those commits are **authored as the human who pushed**,
  not as a bot, so searching history for a bot account will not find them. Regenerate and commit `docs/` in the same
  commit as any `.proto` change, and CI is left with nothing to write.
- **`googleapis: warning: directory does not exist.`, printed once per format, is expected and benign.** The action's
  entrypoint hardcodes `-Igoogleapis` and this repository has no such directory; the proto imports only
  `google/protobuf/empty.proto` and `google/protobuf/struct.proto`, which ship inside protoc. Adding a
  `google/api/*` import would turn that warning into a hard failure with no include path available to satisfy it.
- **`make build_docs` clones into `.tmp-protoc-gen-doc-action/` and leaves it behind.** It is now listed in
  `.gitignore` (it was not, and a `git add -A` in between would have committed the whole clone), but still
  finish with `make clean_docs_builder`, which also drops the `ondewo-protoc-gen-doc:local` image.
- **The action is pinned to a moving ref (`@master`).** Generated documentation can therefore change with no commit
  in this repository at all, so an unexplained `docs/` diff may be an upstream template change rather than your edit.
- **The pre-commit hooks are not part of this workflow.** Nothing in CI runs markdownlint, giticket or
  conventional-pre-commit; a red `uvx pre-commit run --all-files` is therefore invisible to GitHub and has to
  be caught locally.

## Releasing: preflight and the traps that have actually bitten

Written after a release program across every ONDEWO client in one session. Each item below
cost real time or a broken artefact; every statement is derived from THIS repo's Makefile.

### Before you touch the version, check the released tag is in `master`

Releases here are cut from a `release/<version>` branch and are **not always merged back**, so
`master` can be missing work that is already published — and because a later version number
sorts above the unmerged one, a consumer upgrading silently loses it. The ondewo-nlu-client-python
7.1.0 release was exactly this: it shipped from a `master` that had never seen 7.0.5's
offline-token hand-off, so PyPI's newest release was a regression against its predecessor.

```bash
latest=$(git tag --sort=-v:refname | head -1)
git merge-base --is-ancestor "$latest" master && echo "in master" || echo "NOT in master -- merge first"
```

A fast-forward (`git merge --ff-only <tag>`) is the common case. A true merge needs care: resolve
metadata toward `master` and keep BOTH release-note sections, newest first — a reader upgrading
from the older line still needs the older entry.

### The release notes are sliced by an EXACTLY-CASED heading

`CURRENT_RELEASE_NOTES` slices `RELEASE.md` with a perl range. In THIS repo the opening
pattern is, verbatim:

```text
Release ONDEWO T2S API ${ONDEWO_T2S_API_VERSION}
```

So the heading of a new entry must read exactly `## Release ONDEWO T2S API <version>`. **This wording is
not consistent across the ONDEWO repos** — some say `... <Name> Client`, some `... Client
<Name>` with the words reversed, the API repos say `... API` with no `Client` at all, and the
casing varies (`Js`, `Nodejs`, `Typescript`, `Survey`). Do not carry a heading over from a
sibling repo. Copy the PREVIOUS entry in this file and change only the version, or read the
pattern above out of the Makefile.

A heading that does not match yields an **empty slice**, and the GitHub release is then
created with empty notes or fails outright. Verify before releasing:

```bash
grep -c '^## Release ONDEWO T2S API ' RELEASE.md     # must be >= 1 for your new version
```

### Where the release notes live

This repo does NOT regenerate the root `RELEASE.md` from `src/`, so the root file is the one
the release reads. Keep `src/RELEASE.md` in step by hand if it exists.

### Publish order decides how a partial failure is recovered

`make release` in this repo runs:

The **npm publish happens LAST**. So a failure before it means nothing shipped, but the
branch, tag and GitHub release may already exist — and `spc` will then refuse a re-run. Recover
by running only the remaining step, not the whole target.

### Verify against the registry, with the REAL package name

This package publishes as **`<see package.json name>`**, which is not always the repository name — the JS client
publishes as `@ondewo/ondewo-nlu-client-js` (doubled `ondewo`), so a lookup by repo name returns
a 404 that reads like a failed release. Check the name in the manifest first, then:

```bash
npm view <see package.json name> versions --json
```

**An npm publish can be STAGED but not yet served.** Immediately after a publish the registry may
answer 404 for the new version while refusing a re-publish with
`409 Cannot publish over previously staged version`. That is not a failure and the version is
not burned — wait and re-check before bumping to a new number.

### The release prints credentials — read the log BEFORE you scrub it

`make ondewo_release` clones `ondewo-devops-accounts` and passes the registry and GitHub tokens on
the make command line, so they are echoed into the console and into any transcript capturing it.
This is a known and accepted property of the shared release path: do **not** re-plumb the recipe.
Redirect the run to a file, read it through a filter, and shred the file afterwards — and read it
**before** shredding, or a genuine failure is lost with the secrets:

```bash
umask 077; make ondewo_release > /tmp/rel.log 2>&1; echo "RC=$?"
grep -avE 'TOKEN|PASSWORD|USERNAME|_authToken' /tmp/rel.log | tail -20   # read FIRST
shred -u /tmp/rel.log; rm -rf ondewo-devops-accounts                     # then scrub
```

### Run the release from `master`, and check with `git branch --show-current`

A release ends by checking out `release/<version>`, and **nothing checks you out back**. Start the
next release from that leftover checkout and `git commit` + `git push` land on the OLD release
branch: the new `release/<version>` is cut from it, the tag points into it, and `master` never sees
the release at all. Measured on ondewo-csi-client-typescript 5.5.1 -- npm had it, the tag had it,
and `origin/master` was still at 5.5.0. Recovery was a fast-forward (`git merge --ff-only
release/5.5.1`), which worked only because nothing else had moved; a diverged `master` needs a real
merge.

```bash
git branch --show-current            # must print master BEFORE `make ondewo_release`
```

### The release `git add` list is an ALLOW-LIST, so anything outside it ships but is never committed

`make build` writes files the release target then stages from a fixed list of paths. Anything the
build touches that is not on that list reaches the registry and is **absent from the tag of that
same version** -- two different things under one name, with nothing anywhere reporting it.

Both directions have bitten: a hand-written directory the build copies into the package, and a
tracked file the build regenerates. Whatever `make build` writes, either stage it or prove the
release does not need it.

The general check costs nothing:

```bash
git status --porcelain    # MUST be empty after a release; anything left is published-but-uncommitted
```

### Write the RELEASE.md section BEFORE releasing, or the release body is silently empty

`CURRENT_RELEASE_NOTES` slices RELEASE.md between the heading naming this exact version and the next
`*****` separator. No heading means an EMPTY slice, `gh release create -n ""` succeeds, and you get a
release with no notes and no error anywhere. ondewo-nlu-client-js and -typescript 7.1.1 shipped that
way and had to be repaired after the fact.

```bash
cat RELEASE.md | perl -ne 'print if /<the exact heading> <version>/../^\*{5}/' | wc -l   # must be > 0
```

### Verify the three artefacts separately -- they fail independently

GitHub's release API returned 500 twice in one session, leaving the registry and the tag correct and
**no release object at all** (nlu-client-js and -angular 7.1.1); `gh release create` after the fact
repairs it without touching the artefact.

```bash
git tag --list <version> ; gh release view <version> --json body --jq '.body|length'
```
