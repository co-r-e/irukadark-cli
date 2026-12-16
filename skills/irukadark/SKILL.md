---
name: irukadark
description: Generate images, videos, music and voice, write screenplays, ad scripts and storyboards, and build 3D scenes and edit Timeline video projects in IrukaDark Desktop, with the user's IrukaDark account and credits. Use when the user asks to create or edit an image, a video clip, a music track or a voice-over, to write or change a screenplay or storyboard, to make, edit or render a 3D scene (.irukadark3d), or to edit a Timeline project (cut clips, add subtitles or a mosaic) in IrukaDark, or mentions IrukaDark.
---

# IrukaDark

The `irukadark` command generates images, videos, music and voice with the user's IrukaDark account, and
reads and changes the user's screenplays, ad scripts and storyboards. Generations use the user's credits.
For 3D scenes and Timeline video projects, IrukaDark Desktop on this computer does the work: see the last
section. This skill was written for irukadark 0.3.1.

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
- Storyboard: `--storyboard-shot <screenplay_id>:<shot_id>` (image models) adds the images as takes of that shot.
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

## Screenplays and storyboards

- `irukadark screenplays list`, `screenplays new <name>` (`--kind ad_script` for an ad script) and
  `screenplays import <file>` (.fountain, .fdx, .txt).
- Read: `irukadark screenplays get <id>` shows the acts, the scenes (with their `sceneId`), the cuts of an ad
  script and the `revision`. `--scene-id <id>` shows the text of one scene.
- Change: `irukadark screenplays apply <id> --if-revision <revision> --ops '<json>'`. `irukadark screenplays ops`
  lists the ops; `screenplays ops <op>` shows the JSON Schema of one. Give the revision you read: if the user
  changed the screenplay meanwhile, nothing is applied and the command fails with `REVISION_CONFLICT`. Read it
  again and apply your change to the new revision. Do not overwrite the user's changes.
- Every apply keeps a `before_apply` draft first. `irukadark screenplays history <id>` lists the drafts and
  `irukadark screenplays revert <id> --point <draft_id> --if-revision <revision>` goes back.
- Export: `irukadark screenplays export <id> --format fountain|fdx|txt|csv --output <file>`.
- Storyboards: `irukadark storyboard get <id> --json` returns the rows with their revisions and a
  `schemaVersion`; `irukadark storyboard schema` describes the rows. Send changed rows with
  `irukadark storyboard apply <id> --changes '<json>'` (with the `schemaVersion` and the revisions you read).
- `screenplays delete` moves a screenplay to the trash for 30 days; `screenplays restore <id>` brings it back.

## Exit codes

0 success · 1 failure · 2 canceled · 3 not enough credits · 4 sign-in required · 5 still running after the wait.
On 3, tell the user to add credits. On 4, ask the user to run `irukadark auth login`.
With `--json`, `error.code` tells failures apart (`REVISION_CONFLICT`, `MAX_CREDITS_EXCEEDED`, ...).
Failed outputs do not use credits.

## Save a style for later

`irukadark directions add <name> --text "<style text>" [--sample image.png]` saves a direction the user can
reuse as `~name`. `irukadark assets add <path> --name <name>` saves a file as an asset (`@name`).
`assets update`, `assets delete`, `directions update` and `directions delete` change or remove them.

## 3D scenes and Timeline (IrukaDark Desktop)

IrukaDark Desktop on this computer builds 3D scenes (`.irukadark3d` files) and edits Timeline video projects.
Its tools come through the `irukadark` MCP server (`irukadark mcp`); if the tools are not there, ask the user
to add it (Claude Code: `claude mcp add --scope user irukadark -- irukadark mcp`). Without MCP, use the shell:

- `irukadark desktop context` shows what the user has open in IrukaDark Desktop.
- `irukadark --help` lists the command groups IrukaDark Desktop adds (3D scenes, Timeline projects);
  `irukadark <group> --help` lists their commands and `irukadark <group> <command> --help` their flags.

1. Start with what the user has open (`desktop_context`), so "this scene" or "the current frame" can be resolved.
2. Read before you change: reading a scene or a project returns its revision. Pass it as `ifRevision` when you
   apply ops. If the user changed it meanwhile, nothing is applied and you get what changed: read again.
   Timeline projects live in IrukaDark Desktop, not in the working folder.
3. The ops and their shape come from the ops reference tools (without op: the list; with op: their JSON Schema).
   How to build scenes (coordinates, modeling, rigging, animation, rendering, model files, shape keys, sculpting,
   painting, the human template, hair, nodes and materials, retopology, auto-rig, physics): the 3D guide tool.
4. Look at the result by rendering it (it returns a small preview image).
5. Every change is kept in the history first: the history tools list it and the revert tools go back.
   Do not ask the user to press Undo for you.
6. Long jobs (videos, Timeline exports, sculpting, painting, baking, remeshing) return a job ID: follow it with
   `job_status`. The shell commands wait for the job instead and print its result. Jobs keep running in IrukaDark
   Desktop when the conversation or command that started them ends: `job_status` without a job ID (or
   `irukadark desktop job-status`) lists the running and recent jobs, and `job_cancel` (`irukadark desktop
   job-cancel <job_id>`) stops one. With `--json`, the result is in `data`, the job in `meta.job`, and
   a failure's code in `error.code` (for example `NOT_SIGNED_IN`, `REVISION_CONFLICT`, `INVALID_ARGUMENTS`,
   `DESKTOP_NOT_RUNNING`).

Files you read and write must be inside the working folder. Run from a project folder: IrukaDark Desktop refuses
the home folder and the top of a disk as the working folder (`FOLDER_TOO_BROAD`), and nothing is read or changed.
