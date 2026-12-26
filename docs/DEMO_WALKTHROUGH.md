# Demo walkthrough

This guide reproduces the bundled sample from the public skill ZIP. The sample lasts 12 seconds and has no sound. Its presenter and captions are fictional. You do not need personal footage or another project folder.

## Before you start

Install Python 3.10 or newer, Node.js 22.19 or newer, and FFmpeg. Download the [v1.0.0 skill ZIP](https://github.com/aliibtisam1001/reel-editor-skill/releases/download/v1.0.0/reel-editor-skill-1.0.0.zip) and extract it.

In the commands below, replace `<skill_dir>` with the path to the extracted skill folder. Replace `<work_dir>` with the path to a new folder for generated files. Keep each path in quotes when it contains spaces. On Windows, use `py -3` instead of `python` when the `python` command is not available.

## Set up and check the tools

```bash
python "<skill_dir>/scripts/reel.py" setup --skill-dir "<skill_dir>" --work-dir "<work_dir>"
python "<skill_dir>/scripts/reel.py" doctor --skill-dir "<skill_dir>" --work-dir "<work_dir>"
```

Setup prepares the pinned HyperFrames tooling in the work folder. Doctor checks the required tools and paths. Resolve anything doctor reports as missing before you continue.

## Create the sample project

```bash
python "<skill_dir>/scripts/reel.py" sample --skill-dir "<skill_dir>" --work-dir "<work_dir>"
```

This copies the fictional sample project into `<work_dir>/hf_app`. The copied project is the composition that the next commands check and render.

## Verify the sample

```bash
python "<skill_dir>/scripts/reel.py" verify --work-dir "<work_dir>"
```

Verify checks lint, runtime, layout, motion, and contrast. It also writes a check report and captures snapshots. Open the contact sheet in `<work_dir>/hf_app/snapshots/` and inspect every frame. Look for clipped captions, overlapping text, empty frames, and a presenter who sits outside the frame. If you change the composition, run verify again and inspect the new contact sheet.

## Render the sample

```bash
python "<skill_dir>/scripts/reel.py" render --work-dir "<work_dir>" --output sample.mp4
```

Open `sample.mp4` from the folder where you ran the command. Check the start, middle, and end. The picture should be vertical, the captions should stay readable, and the zooms and animations should play without blank frames. Silence is expected because the bundled sample has no spoken audio.

## Expected files

1. `<work_dir>/hf_app/` contains the copied sample project.
2. `<work_dir>/hf_app/snapshots/` contains the snapshots and contact sheet from verify.
3. `sample.mp4` appears in the folder where you ran the render command.

Keep generated videos, recordings, and snapshots out of Git.

## Limits of this demo

This sample does not prove that a real speech edit will work. A real edit needs inspection of the actual media or a timed transcript, plus compositions authored for that speech. This guide makes no claim about render speed or hardware. Report timing or hardware details only when you measured them yourself.

Share only material you have permission to share. Redact secrets, private paths, private transcripts, and personal media from any report. See the [contributing guide](../CONTRIBUTING.md) before you open a pull request.
