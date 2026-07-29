# Vision Price Net — Model download & placement

This repository references a large model checkpoint at models/best_model.pth which is required for inference.

Download options

1) Raw repo file (immediate):
   curl -L -o models/best_model.pth "https://raw.githubusercontent.com/Himan-stack/vision-price-net/main/models/best_model.pth"

2) (Preferred) Release asset: once the Release asset is uploaded, use this pattern:
   curl -L -o models/best_model.pth "<RELEASE_ASSET_URL>"

Verify checksum (recommended)

  sha256sum models/best_model.pth
  # Expected: <SHA256_PLACEHOLDER>

Run locally

  python -m venv venv
  source venv/bin/activate
  pip install -r requirements.txt
  python app.py

Notes

- The repository currently contains the checkpoint in the models/ folder; we are not removing it. The DOWNLOAD.md provides a Release-friendly option for a cleaner visitor experience.
- If you prefer to host model files via Git LFS, enable LFS locally and push the file to LFS after adding .gitattributes.
