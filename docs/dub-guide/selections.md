# Selections (dub.selections.json)

!!! note "Work-in-Progress Documentation"

    The content on this page is not yet fully finished.

    Tracking issue: <https://github.com/dlang/dub-docs/issues/60>

## Local dependency overrides

When a dependency is substituted locally (for example via `selections-path` or `recipe-path`), Dub logs a notice:

```text
local dependency override: <name> requested <spec> -> <path> (via <source>)
```

`dub describe` also reports these substitutions in its JSON output under `localOverrides` (with the overridden package name, requested version/spec, resolved local path, and override source).
