# Models

BeatWeave distributes ONNX converted derivatives of the
[CPJKU Beat This!](https://github.com/CPJKU/beat_this) model weights. The upstream
[license statement](https://github.com/CPJKU/beat_this/blob/b95c8ab0c58c2d9fcfd40508ae8dffbc05ac4f5c/README.md#license)
identifies its code and published model weights as MIT licensed, and notes that
training data may have separate terms. Inference runs locally with ONNX Runtime;
applications supply the model bytes and the library never downloads them.

The ONNX files are distributed separately from the source. Download
[`BeatWeave-models-0.10.0.zip`](https://github.com/adrielGGmotion/BeatWeave/releases/download/v0.10.0/BeatWeave-models-0.10.0.zip),
extract it from the repository root, then check the files:

```sh
unzip /path/to/BeatWeave-models-0.10.0.zip
curl -L -o learned-beats/models/beat-this-final0-int8.onnx \
  https://github.com/adrielGGmotion/BeatWeave/releases/download/model-final0-int8/beat-this-final0-int8.onnx
python3 tools/check-models.py
```

That archive holds `small0` and `final0`. `final0-int8` is a separate download.

| File in `learned-beats/models/` | Size | SHA-256 |
| --- | ---: | --- |
| `beat-this-small0.onnx` | 9,470,458 bytes | `b6d54bca156b039593b6d9d48fd3ab3e5d09be06bbbe2706f0376c9f103d5191` |
| `beat-this-final0.onnx` | 82,113,665 bytes | `c8293b7b787e73b40ad5e899624dbe08763268031543ef7ebcab53f8e78da66f` |
| `beat-this-final0-int8.onnx` | 22,742,176 bytes | `6ac6b5f0321abfcac4a62d73253d95c883894409c36aef145d5eb7fd31a4bb9f` |

The backend recognizes each variant by its checksum. `small0` is smaller;
`final0` has different accuracy and memory costs, and `final0-int8` is `final0`
quantized to int8, whose accuracy has not been measured. No variant guarantees
correct bars. See [measured accuracy](accuracy.md) before choosing a default.

Package one model as an Android asset or load it from a local desktop file.
Weights are not embedded in the library AAR or JAR. Release maintainers can run
`./gradlew modelDistribution` after installing all three files to produce a verified
model ZIP with licenses and provenance in `dist/`. Distribute it alongside the
matching public source release; see [Publishing](publishing.md).

Preserve the model ID, library
version, and recording/decoding identity in analysis cache keys. Reanalyze when
any of these change.

## Export provenance

The checked-in `*provenance.json` files record upstream
revision, checkpoint hashes, export versions, and numerical comparisons. Their
references to `validation/` point into the separate 0.10.0 evidence archive.

Both exports retain the model's full 1,500-frame context. Attention is evaluated
in query tiles to reduce intermediate allocations. Model parity checks establish
agreement with upstream inference, not correctness of musical interpretation.

The scripts in `learned-beats/tools/` retain the export and comparison tooling.
`export_final0.py` checks the pinned checkpoint, upstream source, dependencies,
and output hash. Follow `final0-provenance.json` for its exact environment. The
small0 export and tiling scripts describe the earlier export pipeline; its
recorded Torch and ONNX versions differ between stages. Use the supplied,
checksum-verified ONNX files unless you are working on model export itself.

Model and frontend notices are in [learned-beats/licenses](../learned-beats/licenses).
