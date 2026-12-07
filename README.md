# Hand to Body

Lab 5: Machine Learning + Biomimicry.

- Live: https://lab5teachablemachineposepuppet-handtopos-9d2670-67-159-79-159.sslip.io/
- Code and model: https://github.com/yczyczyc/Lab5_TeachableMachine_PosePuppet

A hand gesture in front of the webcam drives a whole-body figure: a simplified drawing-style skeleton (skull, ribcage, pelvis, long bones) on a 3D rig, shown in slow rotation with a blue line of action through it. Drag the figure to turn it.

| Hand gesture | Model class | Figure |
|---|---|---|
| open palm | `open` | extended, reaching outward |
| fist | `fist` | curled, compressed |
| DESCRIBE YOUR LEFT GESTURE | `toLeft_of_screen` | bends to the left of the screen |
| DESCRIBE YOUR RIGHT GESTURE | `toRight_of_screen` | bends to the right of the screen |
| no hand | `none` | standing or resting |

The figure blends between poses using the model's confidence, so a half-closed hand gives a half-curled body.

Each pose has ten variations (a to j). When a gesture returns, the figure takes a different variation at random. On the page, tap a pose to switch to it and tap again for its next variation, or slide along its row to scrub through a to j. Keys 1 to 5, a to j and the arrow keys do the same.

## What this is, and the biology behind it

This project is primarily a pose-reference tool for drawing; its relation to biology is an analogy and not a simulation. A hand gesture selects a category of body gesture, and the figure presents variations that can be rotated and studied.

The biological reference is limited to the feedback pattern of proprioception, in which an action is taken, its result is observed and the next action is corrected. The project does not simulate proprioception or any other biological process.

What is and is not trained:

- Trained for this project: an image classifier with five hand-shape classes, which selects the category of pose.
- Pretrained and not trained here: the hand-landmark model that locates 21 points on the hand.
- Not learned: the direction, openness and position of the hand are obtained from those points by geometric calculation, and the fifty poses were authored manually.

## Models

Two models read each camera frame, both in the browser:

- **Gesture classifier (trained for this project).** Teachable Machine image project, five classes, exported for TensorFlow.js. It decides which pose the figure takes.
  Hosted model URL: https://teachablemachine.withgoogle.com/models/jds_jsyeC/
- **Hand landmarks (pretrained, third party).** Google MediaPipe Hand Landmarker gives 21 points on the hand. It does not choose the pose. It supplies which way the hand points (the side of a bend), how far it is open or closed (how fully the figure commits), where it is in the frame (the figure turns), and how fast it moves (a quick shake picks another variation).

If hand tracking cannot load, the page carries on with the classifier alone. No video is recorded or uploaded.

## Run it

1. Open this folder in VS Code (File → Open Folder) and trust the workspace.
2. Right-click `index.html` and choose **Open with Live Server**, or click **Go Live**.
3. Click **Start camera** and allow camera access.

Without Live Server: in a terminal in this folder run `python3 -m http.server 5500`, then open `http://localhost:5500`.

The camera only works on `localhost` or an `https://` address. Without a camera, the pose rows beside the figure (or keys 1 to 5, a to j and the arrows) step through every pose.

To use a different model, paste its link into `MODEL_URL` near the top of the script in `index.html`, or into the link box on the page.

Optional: add `refs/open.jpg`, `refs/fist.jpg`, `refs/left.jpg`, `refs/right.jpg`, `refs/none.jpg` to show a reference photograph beside the figure.

## Files

- `index.html`: the whole site (markup, styles and script; no build step)
- `model/`: the exported Teachable Machine model files (`model.json`, `metadata.json`, `weights.bin`); the site loads the hosted copy
- `cybernetic-loop.pdf` and `cybernetic-loop.excalidraw`: the cybernetic loop diagram and its editable source
- `PROJECT_NOTE.pdf` and `PROJECT_NOTE.md`: project note
- `sketchbook/pose-sheet.png`: all fifty poses

## Contribution, acknowledgement and credits

- My contribution: I chose the concept, recorded and curated the gesture examples, and trained and retrained the model in Teachable Machine. The visual styling is my own, taken from a style file I designed. I directed each revision of the interaction, the figure, the pose set and the written documentation, and corrected and accepted the results.
- AI assistance: under that direction, Claude (Anthropic) wrote most of the website code, the pose set and the loop diagram, applied my style to the page and the diagram, and drafted the written documentation.
- Teachable Machine and TensorFlow.js by Google.
- MediaPipe Tasks Vision 0.10.21 and the Hand Landmarker model by Google, loaded from their public hosts. Library licensed Apache-2.0; the model is subject to its provider's terms.
- Training images (keep this line only if any of these images are still in the trained model): Magaud Alexandre and D. Eloi, "Hand gestures raw images", Zenodo, 2019, https://zenodo.org/record/3271625, CC BY 4.0.
