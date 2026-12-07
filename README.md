# Ubermag website

## Building locally

```bash
pixi run build
```

`build` runs `make prepare` and `make html`. Preview the result by opening
`build/html/index.html` in a browser. The prepare tasks use `git` and `rsync`
from the system.

If the package repositories are checked out next to this repository, use the
local sources instead of cloning the `latest` branches:

```bash
pixi run build-local
```

## Preview

Point a browser to `build/html/index.html`.
