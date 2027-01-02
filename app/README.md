# Files for the app

- `catalog.json`: what the app can download, with the size and SHA-256 of every file.
- `en/`: the stories in English. `base.json` holds the first three cards. Each month is its own file, such as `2027-01.json`, and lists the pictures it needs.
- `es/`, `ru/`: the same files in other languages. `base.json` also holds the interface words. A month without a translation here is translated by the phone.
- `pictures/`: one JPEG for each picture. A new picture gets a new name.
- `voices/`: one voice for each language that has one.

The newest 60 months stay here. Older months leave the catalog, and kept stories stay on the phone.

The voice model is not in this folder because of its size. It is in the release [`voice-v2`](https://github.com/Agisight/money-stories/releases/tag/voice-v2).

## Voice

The phone turns the text into speech by itself. Every voice here is made by AI, not by a person.

The model is [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone Inc. It is under the BigScience Open RAIL-M license, see `LICENSE-supertonic.txt`. Anyone who uses the model must keep to the use restrictions in Attachment A of that license.

Changes to the original files:

- `duration.onnx`, `encoder.onnx`, `estimator.onnx` and `vocoder.onnx` are the 8-bit version from [sherpa-onnx](https://huggingface.co/csukuangfj2/sherpa-onnx-supertonic-3-tts-int8-2026-05-11), only renamed.
- `letters.bin` and `voices/F1.bin` hold the same numbers as `unicode_indexer.json` and `voice_styles/F1.json`, in a shorter form.

`read` in a story holds names and numbers that the voice reads in another spelling.
