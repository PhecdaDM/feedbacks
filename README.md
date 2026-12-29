# Image Video MLX — Feedback

Public feedback, bug reports, feature requests and performance reports for **Image Video MLX**.

## Share a performance report

1. In the app, open **Advanced → Performance & Feedback…** (also available from the Models panel).
2. Click **Copy for GitHub Issue**. The app copies a Markdown report containing your machine specs,
   app version, selected settings, generation timings and memory use.
3. Click **New issue** here and choose **Performance report** (or **Bug report**).
4. Paste the report into the issue and submit.

You can also click **Save JSON…** in the same window and attach the saved `.json` file to an issue.

**Nothing is uploaded automatically.** Performance logs stay on your Mac until you choose to copy or
save them and post them yourself.

## Privacy

Performance reports contain only:

- Machine model, chip, unified memory, CPU performance/efficiency core counts
- macOS version, app version and build
- Generation kind, status, model / settings flags, resolution, steps / frames, model repo names
- Timings (total, load, generate, stage 1/2, per-step) and memory (peak MLX, max RSS, worker metrics)

They do **not** contain prompt text (only prompt character count), file names or paths, input/reference
media, output media, account identifiers, usernames, hostnames, or serial numbers.

Please don't paste prompts, personal file paths, images/videos, or other personal information into an
issue unless you intentionally want to share it. General feedback and feature ideas are welcome too —
use the **Feature request** template.
