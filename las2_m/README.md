# LAS2-M

Stereo matching network Lite Any Stereo V2, size M (Jing et al. 2026,
[arXiv:2606.24457](https://arxiv.org/abs/2606.24457)), converted to ONNX.

- Code: [TomTomTommi/LiteAnyStereo](https://github.com/TomTomTommi/LiteAnyStereo), commit
  8c97bd4c4da3712c2ac60003a23201dfdb5935f4, MIT licence ([LICENSE](LICENSE)).
- Weights: `LAS2_M.pth` of [tomtomtommi/LiteAnyStereoV2](https://huggingface.co/tomtomtommi/LiteAnyStereoV2)
  (MIT), SHA-256 c41b61efce9b36e6b8b38b580421cd20cc9e84a47f0f45361767281938f69696.

## Release `las2-m-1`

`las2_m.onnx`, SHA-256 9777ef7aaf5578546607a79316c505112af0f855ea23e17cfbdf227017703688.

Exported with PyTorch 2.14.1 (TorchScript exporter, opset 17), traced at 896×384; height and
width are variable and must be multiples of 32. The unfold operations of the repository are
replaced by equivalent convolutions and slices, as in its `export_onnx.py`.

- Inputs `left`, `right`: the rectified images, 1×3×H×W float, RGB values from 0 to 255.
- Output `disparity`: disparity of the left image in pixels, 1×1×H×W float, up to 192.
