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
add-on under _Get Extensions_ and install.

## Contents

| Extension   | ID                  | Version |
| ----------- | ------------------- | ------- |
| Blender MCP | `blender_mcp_addon` | 2.0.1   |

The package is regenerated with `blender --command extension server-generate`;
`index.json` is the repository listing Blender reads.

## MCP server

The add-on is the in-Blender half; the **blender-mcp** MCP server is the other half
that bridges Blender to an MCP client (e.g. Claude). It is a Python package, not a
Blender extension, so it is hosted under `server/` for download but is not listed in
`index.json`. Install it from the hosted wheel:

```sh
uv tool install https://sinew-mocap.github.io/blender-extensions/server/chibifire_blender_mcp-2.0.1-py3-none-any.whl
# or: pipx install <same URL>
```

Both provide a `blender-mcp` command (Python ≥ 3.10).
