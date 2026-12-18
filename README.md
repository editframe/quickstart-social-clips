# Social clips from a long recording

Turn a long talk into captioned 9:16 clips: transcription, cuts, faces, moments chosen by Gemini and a render template.

[Walkthrough](GUIDE.md) · [Interactive guide](https://editframe.com/docs/guides/pipelines/social-clips)

## Quick start

Use Node.js 24 and npm. You need an Editframe organization with [Pipelines and LLM steps enabled](https://editframe.com/factory#contact). Hosted processing can incur charges.

```bash
git clone https://github.com/editframe/quickstart-social-clips.git
cd quickstart-social-clips
```

Set `EDITFRAME_TOKEN` in your terminal to the organization’s API key from the [Developers dashboard](https://editframe.com/resource/developers). Keep it out of browser code and Git.

Run the [sample footage](examples/social-clips/sources.json) through [pipeline.json](examples/social-clips/pipeline.json). The source list includes credits and usage terms.

```bash
node examples/scripts/run-example.mjs social-clips
```

Open `summary.json` in the printed directory. Each recording has its own `outputs/` folder and any downloaded renders in `media/`.

To use your own recording, start with [social-clips.json](social-clips.json) and [adapt the prompt and template](GUIDE.md#make-a-draft-without-an-account).

## Adapt with a coding agent

> Read GUIDE.md and the [Editframe pipeline skill](https://github.com/editframe/skills/tree/main/editframe-pipelines). Adapt this example to my inputs. Show me how to verify the result. Ask before uploading media or starting a paid run.
