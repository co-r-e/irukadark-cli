---
name: irukadark-desktop
description: Build and change 3D scenes (.irukadark3d files) and Timeline video projects in IrukaDark Desktop, render them and look at the result. Use when the user asks to make or edit a 3D scene, render a 3D image or video, or edit a Timeline project (cut clips, add subtitles or a mosaic) in IrukaDark.
---

# IrukaDark Desktop

IrukaDark Desktop on this computer does the work. This skill was written for irukadark 0.2.0.
Its tools come through the `irukadark` MCP server (`irukadark mcp`); if the tools are not there, ask the user
to add it (Claude Code: `claude mcp add irukadark -- irukadark mcp`). Without MCP, use the shell:

- `irukadark desktop context` shows what the user has open in IrukaDark Desktop.
- `irukadark --help` lists the command groups IrukaDark Desktop adds (3D scenes, Timeline projects);
  `irukadark <group> --help` lists their commands and `irukadark <group> <command> --help` their flags.
- `irukadark desktop call <tool> --<argument> <value>` calls any tool by its name, also with an older
  IrukaDark Desktop (`irukadark desktop tools` lists them).

1. Start with what the user has open (`desktop_context`), so "this scene" or "the current frame" can be resolved.
2. Read before you change: reading a scene or a project returns its revision. Pass it as `ifRevision` when you
   apply ops. If the user changed it meanwhile, nothing is applied and you get what changed: read again.
   Timeline projects live in IrukaDark Desktop, not in the working folder.
3. The ops and their shape come from the ops reference tools (without op: the list; with op: their JSON Schema).
   How to build scenes (coordinates, modeling, rigging, animation, rendering): the 3D guide tool.
4. Look at the result by rendering it (it returns a small preview image).
5. Every change is kept in the history first: the history tools list it and the revert tools go back.
   Do not ask the user to press Undo for you.
6. Long jobs (videos, exports) return a job ID: follow it with `job_status`. The shell commands wait for the
   job instead and print its result. With `--json`, the result is in `data`, the job in `meta.job`, and
   a failure's code in `error.code` (for example `NOT_SIGNED_IN`, `REVISION_CONFLICT`).

Files you read and write must be inside the working folder. Run from a project folder: IrukaDark Desktop refuses
the home folder and the top of a disk as the working folder (`FOLDER_TOO_BROAD`), and nothing is read or changed.
