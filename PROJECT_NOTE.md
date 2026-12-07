# Hand to Body: project note

Lab 5: Machine Learning + Biomimicry

Live: https://lab5teachablemachineposepuppet-handtopos-9d2670-67-159-79-159.sslip.io/  
Code and model: https://github.com/yczyczyc/Lab5_TeachableMachine_PosePuppet

## Description and biological reference

This project is primarily a pose-reference tool for drawing; its relation to biology is an analogy and not a simulation. A hand gesture selects a category of body gesture, and the figure presents one of ten variations that can be rotated and studied. One component was trained for this project: an image classifier that assigns the hand to one of five classes (open, fist, left, right, none) and thereby selects the category of pose. A second model, Google's hand-landmark tracker, is pretrained and was not trained here. It locates 21 points on the hand, and geometric calculation on those points yields the direction in which the hand points, its degree of openness and its position in the frame. The fifty poses were authored manually; they are neither learned nor detected. The biological reference is limited to the feedback pattern of proprioception, in which an action is taken, its result is observed and the next action is corrected.

## Machine learning and interaction

**Classifier.** I recorded and curated hand-image examples, trained the classifier on the Teachable Machine website and exported it for TensorFlow.js. Its class labels are `open`, `fist`, `toLeft_of_screen`, `toRight_of_screen` and `none`. Example counts: open (FILL IN), fist (FILL IN), left (FILL IN), right (FILL IN), none (FILL IN). The classifier remains fixed during use.

**Landmark signals.** The landmark measurements do not select the pose. They determine left versus right when the hand clearly points sideways, scale how fully the figure commits to the pose, turn the figure according to the hand's position, and request another variation after a quick shake. If the landmark model cannot load, the classifier operates alone.

**Response on screen.** The figure blends between poses in proportion to the classifier's confidence and springs into each new pose. Each gesture has one row in the interface: its name button fills with the classifier's confidence, and its letters a to j select the variation. The figure can also be stepped through by hand, so the tool remains usable without a camera.

## Process and revisions

- The first plan was a drawing-to-photograph retrieval tool. It was reduced to a hand-gesture interaction that could be finished and tested within the lab.
- The first classifier confused the left and right classes, because the two gestures are mirror images of each other. I re-recorded those classes with my own webcam samples and then added the landmark model so that direction is measured from the hand and not inferred from the image.
- The figure went through three versions: gesture curves with simple masses, a wireframe mannequin, and the current simplified skeleton.
- The pose set grew from five poses to thirty and then fifty, and was pushed toward larger, more dramatic shapes.
- The confidence display and the pose controls were merged into one panel after the first layout suggested that the letters were a percentage scale.

## Limits

- The classifier was trained mostly on one person's hand in one setting. Lighting, background, camera angle and other hands will change its accuracy, and no independent accuracy test has been run.
- The landmark thresholds for openness and direction are estimates and have not been tuned across users.
- The figure is geometric: a faceted skull, mitten hands and no weight shift beyond what each pose specifies.
- Checks so far are the author's own live use plus scripted screenshots and simulated input. They show that the software behaves as designed, not that recognition is reliable for other people.
- Webcam frames are processed locally in the browser. Nothing is recorded or uploaded; only the exported model is distributed.

## Contribution, acknowledgement and sources

- My contribution: I chose the concept, recorded and curated the gesture examples, and trained and retrained the model in Teachable Machine. The visual styling is my own, taken from a style file I designed. I directed each revision of the interaction, the figure, the pose set and the written documentation, and corrected and accepted the results.
- AI assistance: under that direction, Claude (Anthropic) wrote most of the website code, the pose set and the loop diagram, applied my style to the page and the diagram, and drafted the written documentation.
- Teachable Machine and TensorFlow.js (Google).
- MediaPipe Tasks Vision 0.10.21 and the Hand Landmarker model (Google), Apache-2.0 library; the model is subject to its provider's terms.
- Training images, IF ANY REMAIN IN THE FINAL MODEL: Magaud Alexandre and D. Eloi, "Hand gestures raw images", Zenodo, 2019, https://zenodo.org/record/3271625, CC BY 4.0. Delete this line otherwise.
- Visual reference for the figure style: a stylized skeleton pose sheet found on Xiaohongshu, used as a direction for simplified masses. ADD THE ARTIST OR LINK IF KNOWN, or delete this line.
