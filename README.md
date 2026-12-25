# Heya models

Model files that [Heya Server](https://github.com/HeyaMedia/HeyaServer) downloads when music analysis is on. The files are attached to the [releases](https://github.com/HeyaMedia/HeyaModels/releases) of this repository.

## CLAP2 small

Heya uses it to find songs by a description, such as "calm piano".

| File | Size | SHA-256 |
| --- | --- | --- |
| `clap2-small-audio.onnx` | 85 MB | `61d445347d5d299ff52f958276f54aad0f7cb285093e3ff1d72e79511a79ad0c` |
| `clap2-small-text.onnx` | 124 MB | `2b164ff667ed3d95c3d9e2497b168a671692977f269618686bef5233e79be193` |

The original is [laion/clap2-small-audioxl-s1B](https://huggingface.co/laion/clap2-small-audioxl-s1B) by LAION, revision `c36ea6e8f98edc0e2ae847c6cf534f72655337d0`, under the Apache License 2.0.

**Changes to the original:** the model was split into an audio and a text part, exported to ONNX, and converted to half precision. The audio part takes one full window of 10 seconds. The weights were not trained further.

In a comparison over 200 songs, the vectors of these files had a cosine similarity of at least 0.9975 to those of the original.

To make the files yourself, see [`clap2-small/export.py`](clap2-small/export.py). The server gets the tokenizer from the original repository.

## License

The files of CLAP2 small and the script here are under the [Apache License 2.0](LICENSE). This project is not affiliated with LAION.
