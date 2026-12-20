## Hi, I'm Prashant

I work on computer vision for industrial inspection. I did my M.Sc. in Visual Computing at Saarland
University, and since June 2023 I have been a working student (20 hours a week) at K|Lens GmbH, where
I work on camera-based inspection systems.

My master's thesis, LUMINA, classifies defects from five camera views of the same part with one
transformer. Gates in the model learn how much to trust each view. The thesis was graded 1.0, and the
manuscript is under submission.

### Recent projects

Each one uses public data, says what came out with numbers, and lists what it does not cover.

| Project | What it does | What came out |
|---|---|---|
| [stereo-sgm](https://github.com/Prashant-Bhar8waj/stereo-sgm) | Semi-global matching in NumPy, from calibration to a gripper pose on a flat box face | Keeps more pixels than OpenCV SGBM on four Middlebury scenes, with an error rate within 2 points of it, and runs about 15 times slower |
| [edge-defect-detector](https://github.com/Prashant-Bhar8waj/edge_defect_detector) | YOLO11n for PCB defects, exported to ONNX, quantised to 8 bits, run from C++ | 8-bit only works with the box-decoding nodes left in float; it is twice as fast on a Xeon and slower on an M4 Pro |
| vlm-defect-inspection (repository soon) | Florence-2, Grounding DINO and Qwen3-VL against a small detector on the same defects | Without training no model finds the defects; fine-tuned Florence-2 reaches F1 0.95 against 0.94 for YOLO11n, at 16 times the time per image |
| inspection-agent (repository soon) | A local Qwen3 model answers questions about boards by calling inspection tools over MCP | With the rules in the prompt the 4B model gets 52 of 60 right; with the rules applied in code, 59 |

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
