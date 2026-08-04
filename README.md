# Beatform models

Pinned, hash-verified mirrors of the ML models Beatform's **local automatic
lyrics** feature (FEAT-004) downloads on first use. Mirroring freezes the
exact vetted bytes (upstream repos can mutate); the app verifies the SHA-256
of every download against a manifest compiled into the binary before the
file is ever used.

Nothing here is trained or modified by Beatform — these are unmodified
upstream artifacts, listed with their provenance and licenses.

## Release `v1`

| File | Bytes | SHA-256 | Upstream | License |
| --- | --- | --- | --- | --- |
| `UVR-MDX-NET-Voc_FT.onnx` | 66,762,490 | `534b2070fcc7df514b13ef660dc8cbb328679c2374d04354a5c42bb14ecce111` | [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) model, distributed via UVR's official model host [TRvlvr/model_repo](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models) | MIT per the UVR project README ("please honor the MIT license by providing credit to UVR and its developers") — Beatform credits UVR in-app and in THIRD_PARTY_LICENSES.md |
| `ggml-small.bin` | 487,601,967 | `1be3a9b2063867b937e64e2ec7483364a79917e157fa98c5d94b5c1fffea987b` | OpenAI Whisper small, ggml conversion from [ggerganov/whisper.cpp on Hugging Face](https://huggingface.co/ggerganov/whisper.cpp) | MIT (OpenAI Whisper weights + whisper.cpp conversions) |
| `ggml-medium.bin` | 1,533,763,059 | `6c14d5adee5f86394037b4e4e8b59f1673b6cee10e3cf0b11bbdbee79c156208` | OpenAI Whisper medium, same source | MIT |

SHA-256 values equal the upstream Hugging Face LFS `oid sha256` /
release-asset hashes recorded in Beatform's FEAT-004 license matrix at vetting
time (2026-08-04) and were re-verified after upload.

## Notes

- Models download into Beatform's app-data directory only when the user
  explicitly enables the lyrics feature and picks a tier; disk and time costs
  are disclosed in-app first.
- The whisper.cpp *binaries* are not distributed here — Beatform's build
  fetches the pinned official `ggml-org/whisper.cpp` release zip at build
  time (see `scripts/fetch-whisper.mjs` in the app repo).
- Planned for a future tag: a first-party ONNX export of
  `facebook/wav2vec2-base-960h` (Apache-2.0) for word-level alignment
  (FEAT-004 phase 3).
