# Safetensors Index Map

Simple static viewer for `model.safetensors.index.json`.

The page runs entirely in the browser: it loads the JSON file from the same
directory, builds a shard/layer/module summary, and renders a small dashboard
with filters.

## Local preview

```bash
python3 -m http.server 8097
```

Then open `http://127.0.0.1:8097/`.

## GitHub Pages

Keep these files in the published root:

```text
index.html
model.safetensors.index.json
```

Enable Pages from the repository settings using the main branch root.
