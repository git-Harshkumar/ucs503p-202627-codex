# Install guide

## Chrome extension

1. Open `chrome://extensions` in Chrome, Edge or Brave.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the `code/extension`
   folder.
4. Create a Gemini API key in
   [Google AI Studio](https://aistudio.google.com/apikey),
   click the RecallAI icon, paste the key and choose
   **Verify & Save**. The key is stored in the browser.

The extension works on its own: transcript capture and
note generation need only the browser and the Gemini key.
After generating notes, the extension tries to sync them
to a Flask backend on the same computer (`127.0.0.1:5000`,
then `localhost:5000`) and carries on if none answers. It
does not contact any remote server by default. An earlier
version tried a built-in AWS address first; that default
was removed on 28 November 2026 (the team's AWS server was
reported stopped). To use a remote backend, enter its
address under **Configure** in the extension popup. A saved
copy of the old built-in address is ignored.

## Earlier web prototype and optional backend (Flask)

``` shell
cd code
pip install -r requirements.txt
python app.py
```

Open <http://localhost:5000>. The `/api/*` routes need a
`GEMINI_API_KEY`: set it as an environment variable, in
a local `.env` file (never commit it), or through the
dashboard. The platform is meant for local use. It has no
login, so do not expose it publicly.

## Offline pipeline scripts

The scripts in `code/pipeline` and `code/generators` use
extra tools that `requirements.txt` does not list:
OpenAI Whisper, OpenCV, scikit-image, Tesseract and
ffmpeg. Install them separately before running
`transcribe_whisper.py`, `key_frame.py` or
`test_ocr.py`. `test_ocr.py` has a Windows Tesseract path
hard-coded in it; edit it for your machine.

## AWS deployment (optional)

See `code/terraform/README.md`. Terraform creates an EC2
host. Check the AWS costs of your region and account
before applying.
