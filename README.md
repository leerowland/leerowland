## Samuel Edwards

MSc Data Science & AI (Distinction), Queen Mary University of London. I work on computer vision running on constrained hardware, where the model is only part of the problem and getting it to run reliably on the device is the rest. Most of my work keeps image processing on-device, for latency and privacy. Looking for roles in computer vision, machine learning or physical AI.

---

## Current work

**[Motion Detection Camera](https://github.com/leerowland/motion-cam)**

An on-device motion detecting camera on a Raspberry Pi Zero 2 W. Frame differencing on a low resolution YUV stream triggers H.264 recording from a second stream, with exposure and white balance locked after startup so the camera's own auto adjustments do not register as motion. No footage or frame data leaves the device.

Detection logic is isolated from the camera code so it can be tested without hardware, with pytest coverage, GitHub Actions CI and a linter running on every push. Containerised and verified on both a Pi Zero 2 W and a Pi 5 with different camera optics.

---

## Earlier projects

**[H-ILS, Hand Instrument Landing System](https://github.com/leerowland/hand-ils-haptic-navigation)**

MSc project. A handheld device which helps blind and visually impaired people locate and reach objects around them, using vibration rather than audio to convey where an object is. An OAK-D Lite camera runs a YOLO model on its onboard Myriad X VPU to detect target objects, and a Raspberry Pi translates those detections into directional haptic feedback through a custom PCB using DRV2605L drivers and a TCA9548A I2C multiplexer, hand soldered.

Inference runs on the camera itself rather than the Pi, keeping latency low enough for continuous guidance. Evaluation with blindfolded participants surfaced two limitations. Vibration bled between motors mounted on the same grip, making directions harder to distinguish than they should have been, and the stereo depth sensing proved unreliable at the edge of frame and slow enough on edge hardware to become a usability bottleneck.

**[European Cities Classification](https://github.com/leerowland/european-cities-classification)**

Group project. Three models with identical architecture on a five city street scene classification task, testing whether colour matters and whether a network pretrained on audio spectrograms transfers to images. The audio-pretrained EfficientAT reached 57% against a 20% baseline, and Grad-CAM showed why. It attended to horizontal banding and texture where the visual model attended to edges and structural geometry, matching what each was pretrained to find. Data was split at GPS sequence level and filtered for ego-vehicle content, panoramic distortion and lens glare, so the models could not learn capture artefacts instead of cities.

**[Texas Bridge Condition Regression](https://github.com/leerowland/texas-bridge-condition-regression)**

Linear regression on around 34,000 Texas Department of Transportation records, predicting bridge condition from age, traffic volume, truck proportion, material and design. Age dominated, traffic volume and truck proportion turned out negligible. Written as a report for a corrosion specialist rather than a technical reader, so it explains the assumptions behind every transformation and what each metric actually means.

**[Amazon Review Sentiment Analysis](https://github.com/leerowland/amazon-review-sentiment-analysis)**

Sentiment analysis with spaCy and TextBlob, with a written evaluation of where lexicon-based models fail, including stop-word handling and lack of context, rather than only reporting scores.

---

## Published models and datasets

**[Hand-ILS YOLO model](https://huggingface.co/LeeRowland1996/hand-ils-yolo26n-rvc2)**

YOLOv26n detector trained by transfer learning for the H-ILS device, converted through ONNX to RVC2 for inference on a Myriad X VPU. Published with the training data and with a separate stress-test set captured through the device's own optics.

**[Folded Cane Dataset](https://huggingface.co/datasets/LeeRowland1996/folded_cane_dataset)**

450 labelled images released under CC BY 4.0. Built because no open training data existed for folded canes, which is a core object class for assistive-living detection and one a blind user is likely to need to locate.

---

## Technical background

Python, PyTorch, scikit-learn, OpenCV, numpy, pandas

Raspberry Pi, Hailo, embedded Linux, systemd, OAK-D and DepthAI, PCB design and soldering, I2C

Git, pytest, GitHub Actions, Docker

Most of this work has involved building against hardware and SDK documentation that is sparse or newer than any write-up of it.

---

[LinkedIn](https://www.linkedin.com/in/samuellredwards/)
