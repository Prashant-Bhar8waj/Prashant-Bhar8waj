<p align="center"><img src="assets/banner_moving.svg" alt="Prashant Bhardwaj, computer vision for industrial inspection" width="100%"></p>

I work on computer vision for industrial inspection. I did my M.Sc. in Visual Computing at Saarland
University, and since June 2023 I have worked at K|Lens GmbH on camera-based inspection systems.

My master's thesis, LUMINA, classifies defects from five camera views of the same part with one
transformer. Gates in the model learn how much to trust each view. The thesis was graded 1.0, and the
manuscript is under submission.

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
| [stereo-sgm](https://github.com/Prashant-Bhar8waj/stereo-sgm) | I wrote semi-global matching in NumPy and took it from calibration all the way to the pose a gripper needs to pick a box face | It keeps more pixels than OpenCV's SGBM on four Middlebury scenes, with an error rate within 2 points of it. It is about 15 times slower |
| [edge-defect-detector](https://github.com/Prashant-Bhar8waj/edge_defect_detector) | I trained YOLO11n on PCB defects, quantised it to 8 bits and run it from C++ | 8-bit only works if the nodes that decode the boxes stay in float. Then it is twice as fast on a Xeon, but slower on an M4 Pro |
| [vlm_defect_inspection](https://github.com/Prashant-Bhar8waj/vlm_defect_inspection) | I tested Florence-2, Grounding DINO and Qwen3-VL against a small detector on the same defects | Without training, none of them finds the defects. Fine-tuned, Florence-2 reaches F1 0.95 against 0.94 for YOLO11n, but takes 16 times as long per image |
| [inspection_agent](https://github.com/Prashant-Bhar8waj/inspection_agent) | A local Qwen3 model answers questions about boards by calling inspection tools over MCP | With the rules in the prompt, the 4B model gets 52 of 60 right. When code applies the rules, it gets 59 |
| [camera_calibration](https://github.com/Prashant-Bhar8waj/camera_calibration) | I wrote Zhang's method and the refinement by hand and tested them on pictures rendered through a camera whose true numbers I know | It gives the same numbers as OpenCV. Boards held straight on fit just as well as tilted ones, but the focal length comes out about 2% off instead of 0.035% |
| [stereo-rig-depth](https://github.com/Prashant-Bhar8waj/stereo-rig-depth) | Two cameras, from calibration to depth in millimetres, and what happens when one of them turns a little | A turn of 0.05 degrees moves depth at 1 m by 9 mm, and the usual row check does not see it. Three pictures of the board bring the error back under 0.1 mm |
| [Light_Field_Camera](https://github.com/Prashant-Bhar8waj/Light_Field_Camera) | Views, refocusing, depth and decoding a raw microlens image, on a Lytro photo and on a scene I rendered | On the rendered scene, depth from the slopes in epipolar images has 0.8% bad pixels. The microlens grid comes out of a white image to within 0.00005 px |

Earlier work: [PlantBot](https://github.com/Prashant-Bhar8waj/PlantBot), a plant-care robot built in
a team ([video](https://www.youtube.com/watch?v=hGKTMSq7f1w)), and
[The Residual](https://github.com/Prashant-Bhar8waj/The_Residual), the static blog where I write about
what I learn.

### Things that went wrong

Not everything worked the first time. A few examples:

- My calibration code once returned a focal length of 8800 px for a camera that has 800. One check on the starting values was too loose, and one run out of thirty slipped through it.
- My inspection agent got 32 of 60 requests right in its first full run. The model had the right answers. My own parser threw them away because a closing tag was missing. After the fix it got 59.
- The same model, asked for a verdict without help, made up its own rule: "any defect with a score above 0.9 counts as a critical defect". Nobody had told it that.
- I quantised a detector to 8 bits to make it faster. On a Xeon server it became twice as fast. On my MacBook it became slower.
- My handwritten t is so short that I had to stretch it by 18% for the headings on my website.

### What I use

Python, PyTorch, OpenCV, NumPy and C++ for most things. ONNX Runtime for small models, Hugging Face
transformers for language and vision-language models, the MCP Python SDK for tools. Linux, Docker
and GPU machines for training.

### Contact

[LinkedIn](https://www.linkedin.com/in/prashant-bhar8waj/) · [Portfolio](https://prashant-bhar8waj.github.io/portfolio/)
