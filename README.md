# BoardLens Enhanced Recognition

Optional BoardLens recognition downloads. Each release includes LICENSE.txt
for the [BoardRec chess checkpoint](https://github.com/tsoj/Chess_diagram_to_FEN),
release 1.0, revision 3d751125357ebd47b91f6a8168e0b8d513fe7aae, optimized for
Core ML and ONNX. Keep the MIT notice with all copies.

For offline installation select **Install from File…** in Enhanced Recognition.
Windows uses onnx-int8w.onnx. On macOS create a directory ending in .mlpackage
with Manifest.json at its root, model.mlmodel in Data/com.apple.CoreML/ and
weight.bin in Data/com.apple.CoreML/weights/ (strip each mac- prefix).
