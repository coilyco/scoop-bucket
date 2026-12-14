# scoop-bucket

The Scoop bucket for every `coilyco` CLI on Windows. Sibling to the
[Homebrew tap](https://github.com/coilyco/homebrew-tap), which serves the same
tools on macOS and Linux.

## Install

```powershell
scoop bucket add coilyco-flight-deck https://github.com/coilyco/scoop-bucket
```

Then install whichever tools you want:

```powershell
scoop install coilyco-flight-deck/umbra
scoop install coilyco-flight-deck/agent-compose
scoop install coilyco-flight-deck/aos
```

Upgrade with `scoop update <name>`, or `scoop update *` for everything.

## What is in the bucket

- [`umbra`](bucket/umbra.json) - generates a standalone guarded CLI from
  KDL policy plus a committed lock. From
  [umbra](https://github.com/coilyco/umbra). Installed as
  `specgen` before the driver took its framework's name.
- [`agent-compose`](bucket/agent-compose.json) - composes the role, doctrine,
  and skill context an agent harness loads. From
  [treehouse-servers](https://github.com/coilyco/treehouse-servers).
- [`aos`](bucket/aos.json) - the agent runtime composition root. From
  [agentic-os](https://github.com/coilyco/agentic-os).

Every manifest pulls a prebuilt `*-windows-<arch>.exe` from a GitHub release
and verifies it against the `SHA256SUMS` published with that release.

## How a version bump lands here

Each upstream renders its own manifest and publishes it as a release asset, then
its release CI pushes that file into `bucket/`. That push is the normal path, and
the commits reading `chore(<tool>): bump manifest to vX.Y.Z [skip ci]` are it.

[`.github/workflows/autoupdate.yml`](.github/workflows/autoupdate.yml) is the
backstop for when that push stops. It runs
[`scripts/update-manifests.mjs`](scripts/update-manifests.mjs) hourly, which
follows the `checkver` feeds in
[`scripts/autoupdate-sources.json`](scripts/autoupdate-sources.json), fetches the
manifest **upstream itself published** at the newest complete release, checks it
against that release's `SHA256SUMS`, and commits its bytes unchanged. The bucket
receives upstream's manifest rather than re-deriving one, so the renderer stays
in the repo that owns the shape. See [docs/autoupdate.md](docs/autoupdate.md).

An upstream repo that wants a manifest here owes three things from its own
`release.yml`: attach the built assets plus a `SHA256SUMS` covering them, attach
the rendered `<tool>.json` manifest, and tag consistently so one regex selects
that train and no other.

## See also

- [AGENTS.md](AGENTS.md) - agent-facing operating rules.
- [docs/FEATURES.md](docs/FEATURES.md) - inventory of what ships today.
- [.ward/ward.yaml](.ward/ward.yaml) - catalog metadata only.
