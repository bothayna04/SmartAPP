<p align="center"><img src="assets/banner.svg" alt="SmartAPP — Real-time Object Recognition" width="100%"></p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-925B78?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Android Studio" src="https://img.shields.io/badge/Android%20Studio-4E766B?style=for-the-badge&logo=androidstudio&logoColor=white">
  <img alt="Computer Vision" src="https://img.shields.io/badge/Computer%20Vision-745A8F?style=for-the-badge">
</p>

# SmartAPP

An academic Android computer vision project focused on recognizing objects from a live camera feed using a custom image dataset and a model trained with Google Teachable Machine.

## Project workflow

1. Collect and organize images into object classes.
2. Train an image classification model with Google Teachable Machine.
3. Integrate the trained model and camera-based recognition into an Android application.
4. Display the predicted object label to the user.

```mermaid
flowchart LR
  D[Custom image dataset] --> T[Teachable Machine training]
  T --> M[Trained classifier]
  C[Camera input] --> A[Android application]
  M --> A
  A --> R[Predicted object label]
```

This diagram describes the academic project workflow, not the current implementation of this repository. The approach is image classification; no bounding-box localization or measured accuracy is claimed.

## Technologies

| Area | Tools |
|---|---|
| Mobile development | Java, Android Studio, Android SDK, Gradle |
| Computer vision | Google Teachable Machine, supervised image classification |
| User interaction | Camera-based input and predicted object label |

## Repository contents

This public snapshot currently contains the initial Android project scaffold: Gradle configuration, `MainActivity.java`, an XML layout and sample tests. The custom dataset, trained model, and completed camera/classification integration are not included. Restore those original project files before attempting recognition.

## Open the project

1. Clone this repository.
2. Open the project folder with Android Studio and sync Gradle.
3. Use a compatible Android SDK (the current Gradle configuration targets API 36, minimum API 24).

The existing scaffold can be inspected independently. No successful build or end-to-end model inference has been verified for this snapshot.

## Portfolio

Academic computer vision project, ENSA El Jadida.  
[Bothayna Akhdar-Idrissi](https://github.com/bothayna04) · [LinkedIn](https://www.linkedin.com/in/bothayna-akhdar-idrissi-55992328a/)
