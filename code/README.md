# code

Source for RecallAI.

| Path | What it is |
|---|---|
| `extension/` | The Chrome extension. This is the final product. See `extension/README.md`. |
| `app.py`, `templates/` | The earlier Flask web prototype. It is also the optional backend the extension can sync to at `http://localhost:5000`. |
| `pipeline/`, `generators/` | Offline scripts: Whisper transcription, frame extraction, OCR, note generation, translation, PDF and summary video. They are separate from the extension. |
| `data/`, `notes/` | Sample transcript, frame and note data used by the prototype and scripts. |
| `terraform/` | Terraform files for an AWS host of the optional backend. The AWS server is not running. |
| `requirements.txt` | Python packages for the Flask prototype and scripts. |

## Course template leftovers

`Makefile`, `src/`, `inc/` and `run_main.o` are the C++ sample (`Bvr::Math`) that came with the course template. RecallAI does not use them.

## Run the prototype locally

```
pip install -r requirements.txt
python app.py
```

The extension does not need this server to generate notes.
