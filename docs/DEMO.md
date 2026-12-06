# Demo — 30-second recording script

Goal: in 30 seconds, a first-time visitor understands Arrow in one watch — hold, ask, arrow points.

The images in `README.md` (`assets/demo/01-ask.png`, `02-arrow-points.png`, `03-graphics.png`) are **simulated mockups**. Replace them with frames from a real recording using this script, then delete this note from the README.

## Before you record

- [ ] Clean desktop, one monitor if possible. Close personal chats / email.
- [ ] Open **Notepad** with a short document — this is the demo app.
- [ ] Set `ARROW_OVERLAY_IN_CAPTURE=1` — otherwise the overlay is hidden from captures on Windows 10 2004+ (`WDA_EXCLUDEFROMCAPTURE`).
  ```powershell
  $env:ARROW_OVERLAY_IN_CAPTURE=1
  ```
- [ ] Record at 1920×1080, 30 fps. OBS Studio (free) → Display Capture, or Windows `Win+Alt+R`.
- [ ] Test once first: hold `Ctrl+Alt+Space`, ask “Paano ko isi-save ’tong file?”, check the arrow actually lands on Save.

## The 30 seconds

| Time | What to do | What the viewer sees / hears |
| --- | --- | --- |
| 0:00–0:05 | Notepad open. Say: “Naligaw ka na ba sa isang app?” | Clean Notepad, cursor idle. |
| 0:05–0:12 | Hold `Ctrl+Alt+Space`. Ask: “Paano ko isi-save ’tong file?” Release. | Listening pill, waveform, then Arrow speaks. |
| 0:12–0:20 | Wait. Don’t touch the mouse. | Arrow flies to **Save**, label bubble beside it. Click Save yourself — teach mode, Arrow never clicks. |
| 0:20–0:27 | Ask: “Draw the full jet in 3D and explain the engines.” | Graphics card pops up, labelled 3D jet, you can rotate it. |
| 0:27–0:30 | End card: “Arrow Assistant — It points, you click. Free tier, Windows 10/11.” | Title + GitHub link on screen. |

Keep it to one take if you can — a small hesitation is fine, it proves it’s real.

## After recording

1. Trim to ≤ 30s, export as MP4 (H.264) and as a GIF for the README if you want an inline loop.
2. Upload the MP4 to the GitHub Release as `demo-30s.mp4`, or to YouTube (unlisted is fine) and link it.
3. Take 3 stills at ~0:08, ~0:15, and ~0:23 — save them over:
   - `assets/demo/01-ask.png`
   - `assets/demo/02-arrow-points.png`
   - `assets/demo/03-graphics.png`
4. In `README.md`, remove the “simulated mockups” note and replace the demo table link with the video:
   ```markdown
   [![Watch the 30-second demo](assets/demo/02-arrow-points.png)](https://youtu.be/<id>)
   ```
5. Keep the file sizes small: PNGs ≤ 500 KB each if you can (use `pngquant` / Squoosh), GIF ≤ 5 MB.

## If the arrow doesn’t show in the recording

- Check `ARROW_OVERLAY_IN_CAPTURE=1` was set **before** starting Arrow.
- Check `Documents/Arrow Memory/arrow.log`: `teach points: parsed=...` — `parsed=0` means the model emitted no usable `[POINT:...]` tag. Ask for a specific visible word/menu and retry.
- Check monitor/DPI: the app captures the monitor containing your mouse pointer.
