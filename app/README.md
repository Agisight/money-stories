# Files for the app

- `catalog.json`: what the app can download, with the size and SHA-256 of every file.
- `en/`, `es/`: one folder for each language. `base.json` holds the interface words and the first three cards. Each month of stories is its own file, such as `2027-01.json`.
- `voices/`: one voice for each language.

The voice model is not in this folder because of its size. It is in the release [`voice-v1`](https://github.com/Agisight/money-stories/releases/tag/voice-v1).

## Voice

The model is [Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad, in the 8-bit ONNX form from [onnx-community](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX). The model and the voices are under the Apache License 2.0, see `LICENSE-kokoro.txt`. The model file is unchanged, only renamed. The voices are unchanged.

`say` in each story holds the sound numbers that the model reads, line by line.
