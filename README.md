# sinew-mocap Blender extensions

A [Blender extensions repository](https://docs.blender.org/manual/en/latest/extensions/index.html)
served as a static site. Add it to Blender to install and update the listed
add-ons from inside the app.

## Add the repository

Blender 4.2+ → **Edit ▸ Preferences ▸ Get Extensions ▸ Repositories ▸ ⊕ ▸ Add Remote Repository**, then paste:

```
https://sinew-mocap.github.io/blender-extensions/index.json
```

Enable **Check for Updates on Start**, click **Refresh**, then search for the
add-on under *Get Extensions* and install.

## Contents

| Extension | ID | Version |
|---|---|---|
| Blender MCP | `blender_mcp_addon` | 2.0.0 |

The package is regenerated with `blender --command extension server-generate`;
`index.json` is the repository listing Blender reads.
