# Moo Protein Tracker workflow

## Shared Mac workflow

- GitHub repositories under `aryanbaki/*` are the source of truth. Work in `~/Code/Moo-Protein-Tracker` and use `~/Code` as Gemini's only Connected Folder. Keep clones and worktrees out of Documents and Downloads. If you need a temporary worktree, create it under `/tmp/` and remove it after verifying that its work is preserved.
- New recordings and screenshots arrive in `My Drive/_Inbox/`. On this Mac, My Drive is at `$HOME/Library/CloudStorage/GoogleDrive-aryanbaki2@gmail.com/My Drive`. Quote paths and preserve the exact filename. macOS may put U+202F, a narrow no-break space, before AM or PM. Never access or modify `My Drive/Aryan Baki Photos/`, including Family and Friends.
- To inspect a recording, create a unique private working directory inside `/tmp/watch_rec/` and run the commands there. Set `recording` to the exact source path. Use FFmpeg to extract a 16 kHz mono WAV and sampled JPEG frames. Never read audio directly from the MOV. Use the shared Whisper model in `~/Code`, with the local Whisper model as a fallback.

  ```sh
  model="$HOME/Code/Hoot-Focus-Timer/tools/whisper/ggml-small.en-q5_1.bin"
  if [ ! -r "$model" ]; then
    model="$HOME/.local/share/whisper/ggml-small.en-q5_1.bin"
  fi

  /opt/homebrew/bin/ffmpeg -nostdin -i "$recording" -vn -ar 16000 -ac 1 -c:a pcm_s16le audio.wav
  /opt/homebrew/bin/ffmpeg -nostdin -i "$recording" -vf 'fps=1/5' frame-%06d.jpg
  /opt/homebrew/bin/whisper-cli -ng -m "$model" -f audio.wav -osrt
  ```

  Always use CPU mode with `-ng`. Inspect key frames visually, sample more often around transitions as needed, and combine the frames and SRT into timestamped notes.
- After inspecting Inbox media for Moo Protein Tracker, move recordings into `My Drive/Apps/Moo Protein Tracker/Recordings/` and screenshots into `My Drive/Apps/Moo Protein Tracker/Screenshots/`. Use `My Drive/Apps/Moo Protein Tracker/Assets/` for other app media. Give moved files date-prefixed descriptive names such as `2026-11-21-setup-walkthrough.mov`. Confirm the app if attribution is unclear, preserve both files if a name is already in use, and follow any active approval gate before moving existing media.
- Never commit MOV, MP4, or BIN files to GitHub. For a cloud agent, make a roughly 1–2 MB handoff packet containing `SPEC.md`, `transcript.srt`, and selected small JPEG key frames. Link the specification to the visual evidence with timestamps.
