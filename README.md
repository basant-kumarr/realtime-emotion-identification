# Real-time facial-expression recognition: an early experiment

> **Status: experimental and documentation only.** This repository holds no code, trained model, data or evaluation results. It records an early learning exercise and its limits.

## What was explored

An early notebook sketched a real-time pipeline in Python:

1. Detect faces in webcam frames with an OpenCV Haar cascade.
2. Pass each face crop to a pre-trained facial-expression classifier (Keras) and draw the predicted label on the frame.

The notebook used a placeholder model path, so no trained model or accuracy figures came out of it. Ideas such as gender classification and height estimation were considered but **not implemented**.

## Limitations: please read

- A facial-expression classifier predicts a **label for how a face looks**, not what a person feels. It is not a reliable measure of anyone's emotional state.
- Accuracy varies with lighting, camera angle, occlusion and who is in the training data, and can differ across demographic groups.
- Inferring gender or other personal characteristics from faces is unreliable and raises serious fairness and privacy concerns. It is not part of this work and should not be presented as fact about any individual.
- Any use involving real people would need a legal and ethical assessment under GDPR and the EU AI Act, which restricts emotion-recognition systems. This exercise was never deployed and is not suitable for decisions about people.

## Tools

Python · OpenCV · TensorFlow/Keras · Jupyter

## Author

**Basant Kumar** · [Portfolio](https://basant-kumar.netlify.app/) · [GitHub](https://github.com/basant-kumarr) · [LinkedIn](https://www.linkedin.com/in/basantsingh-/)
