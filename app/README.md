# Files for the app

- `catalog.json`: what the app can download, with the size and SHA-256 of every file.
- `en/`: the stories in English. `base.json` holds the first three cards. Each month is its own file, such as `2027-01.json`, and lists the pictures it needs.
- `es/`, `ru/`: the same files in other languages. `base.json` also holds the interface words. A month without a translation here is translated by the phone.
- `pictures/`: one JPEG for each picture. A new picture gets a new name.
- `voices/`: one voice for each language that has one.

The newest 60 months stay here. Older months leave the catalog, and kept stories stay on the phone.

The voice model is not in this folder because of its size. It is in the release [`voice-v1`](https://github.com/Agisight/money-stories/releases/tag/voice-v1).

## Voice

The model is [Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad, in the 8-bit ONNX form from [onnx-community](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX). The model and the voices are under the Apache License 2.0, see `LICENSE-kokoro.txt`. The model file is unchanged, only renamed. The voices are unchanged.

`say` in each story holds the sound numbers that the model reads, line by line.
