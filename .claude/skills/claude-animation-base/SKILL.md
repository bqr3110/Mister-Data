---
name: claude-animation-base
description: Make a hand-painted cartoon video (p5.js + p5.brush, brush strokes, watercolour, boiling linework) with the Clawd character or a new character, using the Claude Animation Base starter kit (github.com/JohnHeibel/ClaudeAnimationBase). Use when the user asks for a hand-drawn / hand-painted animated cartoon, a character animation, or mentions Claude Animation Base or Clawd.
---

# Claude Animation Base

The kit lives in its own repository. Do not copy it into the current project.

1. **Get the kit.** If `~/ClaudeAnimationBase` does not exist:
   `git clone --depth 1 https://github.com/JohnHeibel/ClaudeAnimationBase.git ~/ClaudeAnimationBase && cd ~/ClaudeAnimationBase && npm install`
   Otherwise `git -C ~/ClaudeAnimationBase pull --ff-only`.
2. **Read `~/ClaudeAnimationBase/ANIMATION_GUIDE.md` in full** and follow it: storyboard first, build shot by shot in `src/scenes/`, check contact sheets, then render.
3. **Render:** `node render.mjs --clip --out=out/video.mp4` from the kit folder. Needs Node, Chrome/Chromium and ffmpeg.
   - Linux without GPU (cloud containers): add `--soft-gl`, and pass `--chrome=/opt/pw-browsers/chromium` if Chrome is not found. Watercolour fills are slow without a GPU: offer to replace them with flat fills for drafts.
4. Copy the final MP4 to where the user can open it (the project's working directory or the scratchpad) and send it.
