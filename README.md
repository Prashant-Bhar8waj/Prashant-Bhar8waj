<p align="center"><img src="assets/banner_notes.svg" alt="Prashant Bhardwaj, computer vision for industrial inspection" width="100%"></p>

I work on computer vision for industrial inspection. I did my M.Sc. in Visual Computing at Saarland
University, and since June 2023 I have worked at K|Lens GmbH on camera-based inspection systems.

My master's thesis, LUMINA, classifies defects from five camera views of the same part with one
transformer. Gates in the model learn how much to trust each view. The thesis was graded 1.0, and the
manuscript is under submission.

<p align="center"><img src="assets/five_views.gif" alt="Five cameras around a knot, each seeing a different part of it" width="100%"></p>
<p align="center"><sub>Five cameras, one part, each seeing a different piece of it. That is the problem my thesis works on.</sub></p>

### Recent projects

All of them use public data. For each one I give the results as numbers and say what it does not cover.

<p align="center">
  <img src="https://raw.githubusercontent.com/Prashant-Bhar8waj/stereo-sgm/main/docs/figures/cloud_storage.gif" alt="Point cloud from stereo matching with a pick frame" height="230">
  <img src="https://raw.githubusercontent.com/Prashant-Bhar8waj/edge_defect_detector/main/docs/figures/detections.gif" alt="PCB defect detections from the 3 MB model" height="230">
</p>
<p align="center"><sub>Left: depth from my stereo matcher and the pose a gripper would use. Right: defects found by the 3 MB int8 detector.</sub></p>

<p align="center">
  <img src="assets/lightfield_parallax.gif" alt="Moving the view around inside the lens opening of a light field camera" width="49%">
  <img src="assets/lightfield_refocus.gif" alt="Choosing the focus after the shot" width="49%">
</p>
<p align="center"><sub>One exposure from a Lytro Illum light field camera. Left: the view moves around inside the lens opening. Right: the focus is chosen after the shot. Photo from the Stanford Lytro Light Field Archive (Sunder Raj, Lowney, Shah and Wetzstein, 2016).</sub></p>

| Project | What it does | What came out |
|---|---|---|
| [stereo-sgm](https://github.com/Prashant-Bhar8waj/stereo-sgm) | Semi-global matching in NumPy, from calibration to a gripper pose on a flat box face | Keeps more pixels than OpenCV SGBM on four Middlebury scenes, with an error rate within 2 points of it, and runs about 15 times slower |
| [edge-defect-detector](https://github.com/Prashant-Bhar8waj/edge_defect_detector) | YOLO11n for PCB defects, exported to ONNX, quantised to 8 bits, run from C++ | 8-bit only works with the box-decoding nodes left in float; it is twice as fast on a Xeon and slower on an M4 Pro |
| [vlm_defect_inspection](https://github.com/Prashant-Bhar8waj/vlm_defect_inspection) | Florence-2, Grounding DINO and Qwen3-VL against a small detector on the same defects | Without training no model finds the defects; fine-tuned Florence-2 reaches F1 0.95 against 0.94 for YOLO11n, at 16 times the time per image |
| [inspection_agent](https://github.com/Prashant-Bhar8waj/inspection_agent) | A local Qwen3 model answers questions about boards by calling inspection tools over MCP | With the rules in the prompt the 4B model gets 52 of 60 right; with the rules applied in code, 59 |
| [camera_calibration](https://github.com/Prashant-Bhar8waj/camera_calibration) | Zhang's method and the refinement written by hand, tested on pictures rendered through a known camera | Same numbers as OpenCV. Boards held straight on fit just as well as tilted ones, but put the focal length about 2% off instead of 0.035% |
| [stereo-rig-depth](https://github.com/Prashant-Bhar8waj/stereo-rig-depth) | Two cameras from calibration to millimetres, and what happens when one of them turns a little | A turn of 0.05 degrees moves depth at 1 m by 9 mm and does not show in the row check. Three pictures of the board bring the error back under 0.1 mm |
| [Light_Field_Camera](https://github.com/Prashant-Bhar8waj/Light_Field_Camera) | Views, refocusing, depth and decoding of a raw microlens image, on a Lytro photo and a rendered scene | Depth from the slopes in epipolar images has 0.8% bad pixels on the rendered scene. The microlens grid comes out of a white image to 0.00005 px |

Earlier work: [PlantBot](https://github.com/Prashant-Bhar8waj/PlantBot), a plant-care robot built in
a team ([video](https://www.youtube.com/watch?v=hGKTMSq7f1w)), and
[The Residual](https://github.com/Prashant-Bhar8waj/The_Residual), the static blog where I write about
what I learn.

### What I use

Python, PyTorch, OpenCV, NumPy and C++ for most things. ONNX Runtime for small models, Hugging Face
transformers for language and vision-language models, the MCP Python SDK for tools. Linux, Docker
and GPU machines for training.

### Contact

[LinkedIn](https://www.linkedin.com/in/prashant-bhar8waj/) · [Portfolio](https://prashant-bhar8waj.github.io/portfolio/)
