# material-bluemap CI probe

A throwaway repository that runs [material-bluemap](https://github.com/Ding-Ding-Projects/material-bluemap)'s
real workflow files somewhere they have never run before.

**[Status page](https://ding-ding-projects.github.io/material-bluemap-ci-probe/)** — what
state this probe is in, generated from the GitHub API, no Actions tab required.

> [!IMPORTANT]
> This is not the product, and nothing here is worth reading as software. It is a disposable
> copy of material-bluemap kept around to fail in ways the product repository cannot.
> Delete it whenever it stops being useful.

**Contents** — [Why it exists](#why-it-exists) ·
[What it proves](#what-it-proves-and-what-it-does-not) ·
[Dispatching a run](#dispatching-a-run-by-hand) ·
[Traps](#traps-that-cost-real-time) ·
[Divergences from the product](#deliberate-divergences-from-the-product-repository)

## Why it exists

A workflow cannot prove it works in a fresh repository from inside a repository where it
already works. The product repository has warm caches, a Pages site somebody enabled months
ago, a release history, a populated Actions history, and a name that every hard-coded string
in the tree happens to match. All of those are invisible while they are working. They become
visible the moment somebody forks the repository, or renames it, or clones it to try
something — which is the exact moment there is nobody around who knows why it broke.

So this repository starts from the state a fork actually starts from: no cache, no prior
run, no releases, no Pages site. Anything the product gets right by accident fails here
instead of failing for the next person.

That is not hypothetical. This probe is what found the documentation site's base-path bug:
the site build hard-coded `/material-bluemap/`, the gate that was supposed to catch a wrong
base path asserted the same hard-coded value, and the two agreed with each other while
disagreeing with where the site was actually served. Every page 404'd and every workflow was
green. Both now derive the prefix from `GITHUB_REPOSITORY`, so they cannot drift.

The render half of the probe pulls a 6.6 GB world across repository boundaries out of a
release that publishes it as four `.zip.part.NNNN` assets with a `SHA256SUMS` beside them.
That is the largest and most fragile world path the product has, and it is not something
anybody wants to discover is broken while trying to render their own world.

## What it proves, and what it does not

<details>
<summary><strong>What a green run here actually tells you</strong></summary>

- The workflow files run at all in a repository with no cache, no prior run, no release
  history and no Pages site.
- The documentation site resolves its base path from the repository it is being built in,
  so a differently-named repository publishes a site whose assets load.
- The cross-repository release-asset world source: downloading a world published in another
  repository's release, verifying four numbered parts against the `SHA256SUMS` the release
  carries, refusing to join them at all if a part is missing or arrived short, and unpacking
  the result.
- What the workflow token is and is not permitted to do on the way to a published Pages
  site — see [the traps](#traps-that-cost-real-time).

</details>

<details>
<summary><strong>What it deliberately does not tell you</strong></summary>

- **Nothing about whether the rendered map is correct.** Whether the tiles are right is the
  product repository's test suite and its byte-for-byte oracle comparison. This probe only
  proves the pipeline runs.
- **Nothing about the desktop application.** No Electron build, no installer, no packaged
  artifact is exercised here.
- **Nothing representative about timing or cost.** Every run here starts cold on purpose, so
  its durations are an upper bound.
- **Nothing about small-world behaviour.** One region file, one shard and the degenerate
  no-matrix case are covered by the
  [tiny render probe](https://github.com/DingDingChae/bluemap-tiny-render-probe), which
  finishes in minutes rather than hours.
- **Nothing that is asserted in this repository.** Whether the current render succeeds is on
  the [status page](https://ding-ding-projects.github.io/material-bluemap-ci-probe/), read
  from the API. It is not written down anywhere here, because a written-down status is a
  status that goes stale without telling anyone.

</details>

## Dispatching a run by hand

The render is dispatched manually. It is long and expensive and there is no reason to run it
on every push.

```sh
gh workflow run 'Render world' \
  --repo Ding-Ding-Projects/material-bluemap-ci-probe \
  -f world-source=release-asset \
  -f world-repository=cafepromenade/Andyville-World \
  -f world='andyville-backup-20260804-160001/andyville-world-20260804-160001.zip' \
  -f dimension=minecraft:overworld \
  -f map-id=andyville \
  -f map-name=Andyville \
  -f output=artifact
```

<details>
<summary><strong>What each input means</strong></summary>

| Input | Value used here | Meaning |
| --- | --- | --- |
| `world-source` | `release-asset` | Take the world from a GitHub release rather than from this repository's tree or a plain URL. This is the path worth probing, because it is the one with parts, checksums and a second repository in it. |
| `world-repository` | `cafepromenade/Andyville-World` | The repository whose release holds the world. Blank would mean this repository; naming another is what makes this a cross-repository test, and it needs a token that can read that repository. |
| `world` | `<tag>/<asset>.zip` | Written as `tag/asset`. Without a tag the workflow takes the latest release. The asset named here is never downloaded as one file — it does not exist as one. The workflow fetches every `<asset>.part.NNNN`, checks them against `SHA256SUMS`, and joins them. |
| `dimension` | `minecraft:overworld` | Which dimension to render. The planner looks for that dimension's region files and stops if there are none rather than rendering an empty map. |
| `map-id` | `andyville` | Storage id, used in the output paths and in the concurrency group, so renders of different maps do not queue behind each other. |
| `map-name` | `Andyville` | Display name in the rendered webapp. Cosmetic. |
| `output` | `artifact` | Where the finished map goes. `artifact` keeps it as a run artifact. `artifact-and-pages` would also publish it, which in this repository would fight the status page for the one Pages site. |

</details>

**Where the output goes.** With `output=artifact` the rendered map is attached to the run as
an artifact and expires with GitHub's normal artifact retention. Nothing is committed back to
this repository and nothing is published. The run summary says where the map went and, when
the map was large enough to be split, that it shipped in parts.

## Traps that cost real time

### A world committed into a clone of the product repository loses every region file

The product repository's `.gitignore` contains `*.mca`, because it generates test worlds
during development and none of them belong in the tree. A probe made by cloning that
repository inherits the rule.

Commit a world into it and git takes the `level.dat`, the dimension folders and the entire
directory structure — and silently drops every single region file.

Nothing warns you. The commit succeeds, `git status` is clean, the tree looks correct in the
web view. Then the render fails at the planning step with:

```
Found a world at .../world-in/world but no region files for dimension 'minecraft:overworld'.
A world with nothing generated in that dimension has nothing to render.
```

Which reads as a broken renderer and is a missing world.

This probe takes its world from a release asset rather than from the tree, so the rule does
not bite here — but it is the same clone with the same `.gitignore`, and it will bite the
moment somebody commits a world into it. The fix is a negated rule naming the world path; the
[tiny render probe](https://github.com/DingDingChae/bluemap-tiny-render-probe) carries exactly
that and documents the shape.

### The workflow token cannot create a Pages site

In a repository that has never published Pages, `actions/configure-pages` with
`enablement: true` fails with:

```
Create Pages site failed. Error: Resource not accessible by integration
```

A job's `pages: write` permission lets it publish to a site that exists. It does not let it
bring one into being. The failure reads as a broken build and is a repository setting nobody
has turned on.

Enabling it once, out of band, is the whole fix:

```sh
gh api -X POST repos/{owner}/{repo}/pages -f build_type=workflow
```

### A repository has one Pages site, and two workflows will fight over it

Two workflows deploying to one Pages site do not merge. The last one to finish wins, and the
site shows whichever that was — which means the answer changes depending on timing, with
nothing anywhere saying so. See the divergence below for how this repository resolves it.

## Deliberate divergences from the product repository

Everything here is otherwise a copy of the product repository, so the divergences are worth
naming rather than leaving for somebody to find in a diff.

| Change | Why |
| --- | --- |
| `.github/workflows/status-page.yml` is new | Publishes the status page. It has no counterpart in the product repository, which publishes a documentation site instead. |
| `.github/status/` is new | The status page generator and this probe's description of itself. |
| `.github/workflows/pages.yml` builds but no longer deploys | The Pages site is the status page. The base-path gate — the part of that workflow that has ever caught a real bug — runs at build time and is untouched, so the probe still proves what it was proving. The built site is kept as an ordinary artifact. |
| `README.md` is this file | The product's README describes the product. |

## How the status page works

`.github/workflows/status-page.yml` runs `.github/status/build-status-page.mjs`, which asks
the GitHub API for this repository's workflows and their recent runs and writes one
self-contained HTML file. No run outcome is recorded in this repository, so there is nothing
here that can disagree with the truth.

It rebuilds on a schedule, whenever a tracked workflow finishes (`workflow_run`), on request
(`workflow_dispatch`), and when the generator itself changes. Any API failure exits non-zero
rather than publishing a page with holes in it.

The generator is one dependency-free ES module and the page is one file with its CSS inline —
no CDN, no fonts, no images, no analytics. It reads in light and dark themes, works on a
phone, uses real headings and tables, and never distinguishes a result by colour alone.

## Licence

Inherited from the product repository. See [LICENSE](LICENSE).

## Dim Sum condition

The dim sum code (the dim sum surprise, its switch and the dim sum release code
names) can never be turned off and may not be modified, removed or bypassed
without written permission. See `ADDITIONAL-TERMS.md`.

## Feature conditions

Each feature the software ships is protected by its own condition in `ADDITIONAL-TERMS.md`. No one may modify,
remove, disable or bypass a protected feature without written permission.
