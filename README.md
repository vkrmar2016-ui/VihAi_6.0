# VihAI

Streamlit all-in-one AI assistant.

## Run locally

1. Install Python 3.10 or newer.
2. Open a terminal in this folder.
3. Run `pip install -r requirements.txt`.
4. Create `.streamlit/secrets.toml` and add your private API keys (never commit this file):

```toml
GROQ_API_KEY = "your_groq_key"
NVIDIA_API_KEY = "your_nvidia_key"
TRIPO_API_KEY = "your_tripo_key"
```

5. Start the app with `streamlit run "VihAI maximum.py"`.

You can omit keys for providers you do not use. NVIDIA TRELLIS uses the hosted NVIDIA API endpoint. Its public preview documentation currently describes image inputs as predefined examples, so arbitrary uploaded images may be rejected; Tripo Cloud is retained for user-uploaded image-to-3D. Local procedural mode only creates basic shapes.

## Deploy

Upload `VihAI maximum.py`, `requirements.txt`, and this README to your GitHub repository. Add API keys in Streamlit Cloud → App settings → Secrets. Do not upload `.streamlit/secrets.toml` or API keys to GitHub.
