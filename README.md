# Plant Disease Detector

A React Native mobile app that identifies plant diseases from leaf photos using an on-device TFLite model. Works fully offline — no internet connection required.

## Features

- **Camera & gallery** — take a photo or pick one from your library
- **On-device inference** — runs a TFLite model locally, no data leaves your phone
- **38 plant/disease classes** — covers common crops and diseases from the PlantVillage dataset
- **Top-3 predictions** — ranked by confidence with a visual bar for each
- **Entropy indicator** — shows how certain the model is about its diagnosis
- **30% confidence threshold** — low-confidence results are filtered out

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Expo SDK 55 / React Native 0.83 |
| ML runtime | `react-native-fast-tflite` 2.0 |
| Image processing | `expo-image-manipulator`, `jpeg-js` |
| Build & distribution | EAS Build |

## Getting Started

### Prerequisites

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- For iOS: Xcode + an Apple Developer account
- For Android: Android Studio or a physical device

### Install dependencies

```bash
npm install
```

### Run in development

```bash
# Start the dev server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios
```

> The app uses a custom native module (`react-native-fast-tflite`), so it requires a development build — it will not run in Expo Go.

### Build with EAS

```bash
# Development APK (Android)
eas build --profile development --platform android

# Preview build (internal distribution)
eas build --profile preview --platform all

# Production build
eas build --profile production --platform all
```

## Model

The TFLite model (`assets/model/plant_disease_model.tflite`) is a PyTorch model converted to TFLite. It expects:

- Input: `Float32[1, 3, 224, 224]` — channels-first (NCHW), ImageNet-normalized
- Output: `Float32[1, 38]` — raw logits for 38 classes

Class names are stored in `assets/model/classes.json` and follow the format `Plant___Disease` (e.g. `Tomato___Early_blight`).

## Permissions

| Permission | Reason |
|---|---|
| Camera | Photograph plant leaves |
| Photo Library | Select existing leaf photos |

## Disclaimer

Diagnoses are for guidance only. Consult an agricultural expert before making treatment decisions.
