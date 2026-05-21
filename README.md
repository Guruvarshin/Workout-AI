# Workout AI Assistant

A Gradio notebook app that answers workout-related questions with:

- exercise instructions and form cues
- recommended sets, reps, duration, and rest
- estimated calories burned
- an AI-generated perfect-form workout image
- voice narration for the workout instructions

Non-workout questions are redirected back to workout topics.

## Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab
- An OpenAI API key

The notebook installs missing runtime packages automatically, including `openai`, `gradio`, `python-dotenv`, and `pillow`.

## Setup

Create a `.env` file in this folder:

```env
OPENAI_API_KEY=your_key_here
OPENAI_TEXT_MODEL=gpt-5.4-mini
OPENAI_IMAGE_MODEL=gpt-image-2
OPENAI_TTS_MODEL=gpt-4o-mini-tts
OPENAI_TTS_VOICE=onyx
```

Only `OPENAI_API_KEY` is required. The model values above are the defaults used by the notebook.

## Run

1. Open `app.ipynb` in Jupyter.
2. Restart the kernel.
3. Run all cells.
4. Use the Gradio link printed by the final cell.

If image generation shows an old `response_format` error, restart the notebook kernel and run all cells again. That means an older version of the `artist()` function is still loaded in memory.

## Files

- `app.ipynb` - main Gradio workout assistant notebook
- `.env` - local API key and optional model overrides, ignored by git
- `.gitignore` - prevents `.env` from being committed

## GitHub Safety

Do not commit `.env` or any API keys. This project's `.gitignore` already excludes `.env`.

Before pushing, verify:

```powershell
git status
```

The `.env` file should not appear under files to be committed.
