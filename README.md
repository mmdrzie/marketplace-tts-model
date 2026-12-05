# marketplace-tts-model

Release-asset store for the **Cilla Mini (fa) phonon-tts** checkpoint used by
the `marketplace` app (`nextjs-frontend`). The weights file is ~107 MB, above
GitHub's 100 MB per-file limit, so it is published as a release asset instead of
being committed.

## Assets (`v1`)

| Asset | Destination in `public/model` | Size |
|---|---|---|
| `model.safetensors` | `model.safetensors` | 106.56 MB |
| `tokenizer.json` | `tokenizer.json` | 0.71 MB |
| `config.json` | `config.json` | 2 KB |
| `parisa.safetensors` | `voices/parisa.safetensors` | 130 KB |
| `voice1.safetensors` | `voices/voice1.safetensors` | 108 KB |
| `voice2.safetensors` | `voices/voice2.safetensors` | 116 KB |

## Fetch

From the app repository:

```bash
cd nextjs-frontend
npm run model:fetch          # downloads missing files, verifies size + sha256
npm run model:fetch:force    # re-downloads everything
node scripts/fetch-tts-model.mjs --validate   # offline integrity check
```

`TTS_MODEL_BASE_URL` can point at a mirror or a local directory with the same
file names.

Base URL:
`https://github.com/mmdrzie/marketplace-tts-model/releases/download/v1`