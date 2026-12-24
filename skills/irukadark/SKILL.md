---
name: irukadark
description: Generate images, videos, music and voice, and read and change the user's IrukaDark documents (canvases, screenplays, ad scripts with their storyboards, Timeline video projects and 3D scenes), with the user's IrukaDark account and credits. Use when the user asks to create or edit an image, a video clip, a music track or a voice-over, to write or change a screenplay or storyboard, to change a canvas, a Timeline project or a 3D scene in IrukaDark, or mentions IrukaDark.
---

# IrukaDark

The `irukadark` command generates images, videos, music and voice with the user's IrukaDark account, and
reads and changes the user's documents: canvases, screenplays, ad scripts with their storyboards, Timeline
video projects and 3D scenes. Generations use the user's credits. This skill was written for irukadark 0.4.0.

## Before you start

- If `irukadark --version` is older than the version this skill was written for, run `irukadark update`
  first: the skill may use commands or flags that version does not have. If it prints how to update instead
  (installed with npm), run that command.
- Check that you are signed in: `irukadark auth status`. If it ends with exit code 4, ask the user to run
  `irukadark auth login` (it opens a browser; you cannot do it for them).
- `irukadark auth status` also shows the organization irukadark works in. `irukadark auth orgs` lists the
  user's organizations; add `--org <org_id>` to a command to use another one for that command.
- Add `--json` to any command to get machine-readable output on stdout (`{ "ok": true, "data": ... }`).
  Progress goes to stderr. Put flags after the command name; only `--json`, `--help`, `--version` and
  `--org` can come before it. `irukadark <command> --help` shows a command's flags.

## Choose a model

1. `irukadark models list` lists the models by group (`--kind image|video|music|voice` narrows it).
2. `irukadark models get <model_id>` shows what the model is good at, its parameters and allowed values,
   which files it accepts, and its rules. Read it before you generate with a model you have not used.
3. Voice models: `irukadark voices list --model <model_id>` lists voices (`--search <words>` searches).

## Check the price first

Videos can be expensive. Before generating a video (or many images), run `irukadark quote` with the same
arguments as `generate` and tell the user the price in credits. `irukadark credits` shows the balance.
`--max-credits <n>` makes `generate` refuse to start if it would use more; the user may also have set a
limit with the `IRUKADARK_MAX_CREDITS` environment variable.

## Generate

```sh
irukadark generate <model_id> "<prompt>" [parameters] [files] [--count N] [--wait] [--out-dir <dir>]
```

- Parameters come from the model: `--aspect-ratio 16:9`, `--resolution 720p`, `--duration-seconds 8`,
  `--audio-on false`. A parameter the CLI does not know yet can be sent with `--param name=value`.
- Files: `--start-image` and `--end-image` are frames; `--image`, `--video` and `--audio` are references.
  Repeat a flag for several files: `--image a.png --image b.png`. A flag takes a local path, a file ID, or an
  asset ID. Attach files from one group only (frames, references or audio).
- Name a file with `--image cat=./cat.png` and refer to it in the prompt as `@cat`. Unnamed files are
  `@image_1`, `@video_1`, `@audio_1` in the order you attach them. `@name` also finds the user's assets
  (`irukadark assets list`, `--official` for the official ones).
- `~name` in the prompt adds a direction (a saved style text): `irukadark directions list`. `--direction <id>` also adds one.
- Voice: `--voice <voice_id>` and `--style "<how to read it>"`.
- Storyboard: `--storyboard-shot <document_id>:<shot_id>` (image models) adds the images as takes of that shot.
- If the CLI stops before sending (for example `--resolution must be 480p or 720p when reference images are attached`),
  fix the arguments as the message says. Nothing was charged.

## Waiting for long generations

`generate` prints the run ID as soon as the run is accepted. `--wait` keeps reading the run for up to
10 minutes and then saves the files to `--out-dir` (default: the current folder). Existing files are never
overwritten.

Shell tools often stop a command before 10 minutes. If the command is stopped, the generation keeps running
on the server: run `irukadark runs wait <run_id> --out-dir <dir>` to wait again and save the files. Without
`--wait`, check later with `irukadark runs get <run_id>`.

- Claude Code stops a command after 2 minutes by default. Set the Bash tool's timeout up to 10 minutes for
  `--wait`, or run the command in the background and read its output when it finishes.
- Codex also stops long commands. Start the run without `--wait`, note the run ID, then run
  `irukadark runs wait <run_id> --out-dir <dir>` as a separate command. If it ends with exit code 5 (still
  running), run the same command again.

## Documents

A document is a canvas, a screenplay, an ad script (with its storyboard), a Timeline video project, a 3D
scene or an image edit. The kinds are `canvas`, `screenplay`, `ad_script`, `timeline`, `3d` and `image_edit`.
Documents are kept in the user's IrukaDark account: the user sees your changes in IrukaDark as you make them.
An image edit is started by the user in IrukaDark: you can read it, rename it, choose its version and change its layers.

- Find: `irukadark documents list --kind <kind>`. Create: `irukadark documents new <kind> --name "<name>"`.
- Read before you change: `irukadark documents get <id> --json` returns the content and the `revision`.
  A screenplay or an ad script returns its structure (acts, scenes, cuts, storyboard); `--scene-id <id>` returns
  the text of one scene. A Timeline project can be narrowed with `--track-id`, `--compound-id`, `--from`
  and `--to` (seconds). A 3D scene can be narrowed with `--parent-id`, `--object-type` and
  `--object-name`; `--measure <a> --measure <b>` adds the distance between two objects. 3D lengths are in
  meters, angles in radians, Z is up and the floor is Z=0.
- Learn the actions of the kind: `irukadark documents actions <kind>` lists them, and
  `documents actions <kind> --name <action>` shows the JSON Schema of one. Some Timeline and 3D actions take a
  list of low-level ops: `irukadark documents ops timeline|3d` lists them (`--name <op>` for one).
- Change: `irukadark documents apply <id> --actions '<json>'` (a JSON array of 1 to 200 actions; `@file` reads
  a file and `-` reads standard input). The actions are applied in order, all or none. The result has the new
  `revision`, the IDs of what was created, and a `changeId`.
- When it fails, nothing was saved. `REJECTED` names the action that was refused and why: fix it and send all
  the actions again. `CONFLICT` means the document changed while the actions ran: read it again, then apply
  your change to what is there now. Do not overwrite the user's changes.
- Take a change back: `irukadark documents undo <id> <change_id>`. It returns the change that redoes it.
  Do not ask the user to press Undo for you.
- Versions: `irukadark documents versions <id>` lists the kept versions, and `documents versions <id> <version_id>`
  reads one, with the same flags as `documents get`. `documents save-version <id> "<name>" --revision <revision>`
  keeps the revision you read under a name, `documents rename-version <id> <version_id> "<name>"` renames one, and
  `documents delete-version <id> <version_id>` deletes one for good.
  Going back to a version is done by the user in IrukaDark.
- Files: `irukadark documents files <id>` lists the files of a document, and
  `documents add-file <id> <path|file_id|asset_id>` adds one (a local file is uploaded first). Actions refer to
  a file by the ID this returns.
- Storyboard takes: `irukadark documents takes <id>` lists the generated images of the shots. With
  `documents apply`, the action `take.select` chooses the one a shot shows and `take.remove` removes one
  (both take a `takeId`).
- `documents delete <id>` moves a document to the trash, where it stays for 30 days.
  `documents list --kind <kind> --trashed` lists the trash; `documents restore <id>` brings one back.

The CLI does not import or export screenplay files (.fountain, .fdx), does not import 3D model files and does
not render. Ask the user to do these in IrukaDark.

## Exit codes

0 success · 1 failure · 2 canceled · 3 not enough credits · 4 sign-in required · 5 still running after the wait.
On 3, tell the user to add credits. On 4, ask the user to run `irukadark auth login`.
With `--json`, `error.code` tells failures apart (`REJECTED`, `CONFLICT`, `MAX_CREDITS_EXCEEDED`, ...).
Failed outputs do not use credits.

## Save a style for later

`irukadark directions add <name> --text "<style text>" [--sample image.png]` saves a direction the user can
reuse as `~name`. `irukadark assets add <path> --name <name>` saves a file as an asset (`@name`).
`assets update`, `assets delete`, `directions update` and `directions delete` change or remove them.

## Without a shell

Agents that cannot run commands can use the same account through the remote MCP server: https://mcp.irukadark.com/mcp
