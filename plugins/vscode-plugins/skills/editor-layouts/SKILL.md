---
name: editor-layouts
description: Knowledge about the save-editor-layout VS Code extension. Use when working with editor layouts, the .editor-layouts.json file, a session's layouts in the panel (`zoo-cli`/`sazoo-cli session-layouts`), or bookmark management in VS Code.
---

# Editor Layouts

Reference: https://github.com/eighttrigrams/vscode-plugins/tree/main/save-editor-layout

The save-editor-layout VS Code extension saves and restores editor layouts. It persists data to `.editor-layouts.json` in the workspace root.

## Where a layout goes: your session's layouts first

Besides the workspace's `.editor-layouts.json`, the panel (zoo, sazoo) keeps
**layouts per session**: each conversation has its own list, shown in the right
lane under SESSION · LAYOUTS (beside OVERVIEW). The hub keeps the file and names
it after the session; nobody names it. A compaction keeps them, a fork takes a copy.

A layout an agent makes goes there by default. Only when the human names
another place does it go there instead, through its own command — never by
editing those shared files by hand:

- "a host level layout", "a basedir layout": the workspace's `.editor-layouts.json`,
  HOST · LAYOUTS — `host-layouts`
- "into the task's layouts" (sazoo): the task's `.editor-layouts.<name>.json` — `task-layouts`
- "an orb layout", "an orb level layout", in an orb: the orb's
  `~/lifecheq/.editor-layouts.json`, ORB · LAYOUTS — `orb-layouts`

```bash
zoo-cli session-layouts            # read them back: the JSON list
zoo-cli session-layouts --put -    # one layout (or a list) from stdin, put in by name
zoo-cli host-layouts --put -       # the same into the host's; task-layouts, orb-layouts alike
zoo-cli session-layouts --path     # on the host: the session's file; edit it like any file
zoo-cli session-layouts --set -    # the session's whole list rewritten, from stdin
```

`--put` replaces the layout of the same name or adds it, and leaves every other
layout in the file as it was; into the shared files it also makes absolute paths
relative to the workspace, which is what VSCode needs.

(`sazoo-cli` on the Lifecheq side.) Same format as below. In a session's layouts
`filePath` may also be absolute, as the agent sees the file (simplest);
otherwise it is relative to the context's workspace root, the directory its
`.editor-layouts.json` is in (`/workspace` in a box).

## JSON Data Structure

The `.editor-layouts.json` file contains an array of layout objects:

```json
[
  {
    "name": "string",
    "timestamp": 0,
    "editors": [
      {
        "path": "relative/to/workspace",
        "name": "filename.ext"
      }
    ],
    "bookmarks": [
      {
        "filePath": "relative/to/workspace",
        "line": 1,
        "timestamp": 0,
        "description": "optional"
      }
    ],
    "description": "optional"
  }
]
```

### Fields

- **name**: Display name of the layout
- **timestamp**: Unix timestamp of when the layout was saved
- **editors**: Array of open editor tabs
  - **path**: File path relative to the workspace root
  - **name**: Basename of the file
- **bookmarks**: Array of bookmarked locations
  - **filePath**: File path relative to the workspace root
  - **line**: 1-indexed line number (internally converted to 0-indexed when loaded)
  - **timestamp**: Unix timestamp of when the bookmark was created
  - **description**: Optional description of the bookmark
- **description**: Optional description of the layout

The extension tracks dirty state by comparing current editor tabs and bookmarks against persisted data, showing visual indicators when changes differ from the saved state. Missing files are tracked separately and can be removed individually from a layout.
