# Nomos Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for [**Nomos**](https://github.com/mgantlett/nomos) (`Apache-2.0`) - the deterministic Go execution substrate and 42-gate AST verification layer between coding agents and Git.

## Install on Windows (`x86_64` & `ARM64`)

```powershell
scoop bucket add mgantlett https://github.com/mgantlett/scoop-bucket
scoop install nomos
```

## Update

```powershell
scoop update nomos
```

Every release manifest in `bucket/nomos.json` is automatically verified against the canonical `checksums.txt` SHA-256 digests published on [GitHub Releases](https://github.com/mgantlett/nomos/releases).
