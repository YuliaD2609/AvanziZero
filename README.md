# AvanziZero

<div align="center">
  <img src="flutter_app/assets/images/logo.png" alt="AvanziZero Logo" width="160" height="160" onerror="this.style.display='none'"/>
  <h3>Offline-First Shared Pantry &amp; On-Device AI Food Waste Reduction Platform</h3>

  [![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
  [![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.0-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
  [![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Functions-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
  [![TensorFlow Lite](https://img.shields.io/badge/TFLite-DistilBERT%20NER-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)
  [![Python](https://img.shields.io/badge/Python-ML%20Pipeline-3776AB?logo=python&logoColor=white)](https://www.python.org/)
</div>

---

## Overview

**AvanziZero** is a cross-platform mobile application built with Flutter to solve household food waste, duplicate grocery purchases, and shared pantry coordination for roommates, off-site university students, and families.

Rather than acting as a passive checklist, AvanziZero combines **real-time multi-user synchronization** with **on-device machine learning and statistical forecasting**: it parses paper grocery receipts locally via OCR and Named Entity Recognition (NER), tracks batch-level expiration dates, predicts restocking needs from consumption history, and matches expiring ingredients against an embedded SQLite recipe catalog.

---

## Engineering Highlights

- **On-Device Hybrid NLP Pipeline (`AIScannerService`)**: Combines Google ML Kit text recognition with a quantized (INT8) multilingual DistilBERT token-classification model (`tflite_flutter`) and a custom Dart `WordPieceTokenizer` (`O`, `B-PROD`, `I-PROD`, `B-QTY` tags). Automatically falls back to a deterministic dictionary and string-similarity parser (`LocalReceiptParser`) when the TFLite binary is not bundled.
- **Offline-First Data Architecture**: Configures Cloud Firestore with unlimited local persistence (`CACHE_SIZE_UNLIMITED`) alongside an embedded SQLite recipe catalog (`sqflite`), ensuring core inventory and recipe lookups remain responsive without network connectivity.
- **Privacy-Preserving Local Intelligence (`SmartPantryAI`)**: Computes restocking predictions on-device using exponential time-decay consumption scoring, purchase-interval analysis, household size weighting, and explicit user feedback—eliminating external inference latency and unnecessary data exposure.
- **End-to-End ML Workflow (`ml_pipeline/`)**: Includes synthetic noisy Italian receipt generation, PyTorch fine-tuning (`distilbert-base-multilingual-cased`), TensorFlow conversion, INT8 TFLite quantization, and standalone inference verification.

---

## Core Features

- **Real-Time Shared Pantry & Household Groups**: Multi-household workspaces (`groups`) with Firebase Authentication, join-request approval workflows, admin controls, and live Firestore synchronization across roommates or family members.
- **AI Receipt Scanning (OCR + NER)**: Captures grocery receipts from camera/gallery, extracts product names and quantities on-device, categorizes items automatically, and streamlines pantry intake.
- **Predictive Smart Shopping List**: Suggests items approaching depletion or expiration based on historical household consumption patterns and tracks shared shopping lists.
- **Zero-Waste Recipe Matching**: Queries a local SQLite catalog (`recipes_catalog.db`) to surface recipes that maximize usage of in-stock and soon-to-expire ingredients, with optional background catalog updates via Firebase Storage.
- **Expiration Tracking & Local Reminders**: Tracks per-batch expiration dates, highlights urgency levels, and schedules daily local notifications (`flutter_local_notifications` + timezone support).
- **Nearby Supermarket Discovery**: Uses device geolocation and the OpenStreetMap Overpass API to locate supermarkets within a 5 km radius.

---

## Architecture & Repository Structure

```mermaid
flowchart LR
    UI["Flutter App (Offline-First UI)"] --> Auth["Firebase Auth"]
    UI --> FS["Cloud Firestore (Real-Time + Local Cache)"]
    UI --> OCR["ML Kit OCR + WordPiece Tokenizer"]
    OCR --> TFL["TFLite DistilBERT NER"]
    OCR -. "Fallback" .-> Parser["LocalReceiptParser"]
    UI --> Predict["SmartPantryAI (Time-Decay Forecasting)"]
    UI --> SQLite["SQLite Recipe Catalog"]
    UI --> OSM["OpenStreetMap Overpass API"]
    ML["ml_pipeline/ (PyTorch -> TF -> INT8 TFLite)"] -. "Exports model" .-> TFL
    PyDB["scripts/build_recipe_db.py"] -. "Generates" .-> SQLite
```

```text
AvanziZero/
├── flutter_app/                 # Cross-platform Flutter client (Android, iOS, Web, Desktop)
│   ├── lib/
│   │   ├── models/              # AppState, ItemModel, UserModel
│   │   ├── screens/             # Auth, Home, Pantry, Shopping, Recipes, Admin, Group Setup
│   │   ├── services/            # Firebase, Auth, Notifications, Supermarkets, Recipe Harvesting
│   │   │   └── ia/              # AIScannerService, WordPieceTokenizer, LocalReceiptParser,
│   │   │                        # SmartPantryAI, LocalPredictiveModel, RecipeMatcherService
│   │   ├── theme/               # Material 3 theming & palette
│   │   └── widgets/             # Reusable UI components & scanner/map modals
│   ├── assets/
│   │   ├── ai_models/           # WordPiece vocab.txt (and optional TFLite model)
│   │   ├── db/                  # Pre-built SQLite recipe catalog (recipes_catalog.db)
│   │   └── images/              # Application branding assets
│   └── test/                    # Flutter widget tests
├── ml_pipeline/                 # Receipt NER dataset generation, PyTorch training & TFLite export
├── scripts/                     # Utility scripts (SQLite recipe database builder)
├── functions/                   # Firebase Cloud Functions (Node.js 18 scaffold)
├── documentazione/              # UX research, contextual inquiry, RAD, and survey analysis
├── firebase.json                # Root Firebase configuration (Firestore & Functions)
├── firestore.rules              # Cloud Firestore security rules
└── firestore.indexes.json       # Cloud Firestore composite indexes
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile Client** | Flutter (SDK 3.x), Dart (`>=3.0.0 <4.0.0`), Material 3 |
| **On-Device AI & OCR** | Google ML Kit Text Recognition, TensorFlow Lite (`tflite_flutter`), custom `WordPieceTokenizer`, `string_similarity` |
| **Local Storage & Notifications** | `sqflite` / `sqflite_common_ffi`, `shared_preferences`, `flutter_local_notifications`, `timezone` |
| **Backend & Cloud** | Firebase Authentication, Cloud Firestore (offline persistence enabled), Firebase Storage, Firebase Cloud Functions (Node.js 18) |
| **Location & External Data** | `geolocator`, OpenStreetMap Overpass API |
| **ML Training Pipeline** | Python, PyTorch, Hugging Face `transformers`, TensorFlow / TFLite (INT8 quantization), NumPy, scikit-learn |

---

## Getting Started

### Prerequisites

- **[Flutter SDK](https://docs.flutter.dev/get-started/install)** (3.x, Dart `>=3.0.0 <4.0.0`)
- **Platform Toolchain**: Android Studio / Android SDK (for Android emulator/device) or Xcode (for iOS/macOS)
- **Optional**:
  - **Python 3.10+** (only if retraining the TFLite NER model or regenerating `recipes_catalog.db`)
  - **Node.js 18** & **Firebase CLI** (only if running Firebase emulators or deploying Cloud Functions)

### 1. Run the Flutter Application

1. **Clone the repository and enter the Flutter project directory:**
   ```bash
   git clone https://github.com/YuliaD2609/AvanziZero.git
   cd AvanziZero/flutter_app
   ```

2. **Create the `.env` file from the template:**
   > **Note:** `flutter_app/pubspec.yaml` declares `.env` as a bundled asset, and `.env` is excluded from Git. Create it before building or running the app.

   ```bash
   # macOS / Linux
   cp .env.example .env
   ```
   ```powershell
   # Windows PowerShell
   Copy-Item .env.example .env
   ```
   If needed, update `GEMINI_API_KEY` inside `flutter_app/.env`.

3. **Install Dart dependencies:**
   ```bash
   flutter pub get
   ```

4. **Launch the app on a connected device or emulator:**
   ```bash
   flutter run
   ```

5. **Run static analysis and tests:**
   ```bash
   flutter analyze
   flutter test
   ```

> **Firebase Configuration:** The repository includes `flutter_app/lib/firebase_options.dart` and `flutter_app/android/app/google-services.json`. If you connect the project to your own Firebase instance, run `flutterfire configure` inside `flutter_app/` and deploy `firestore.rules` and `firestore.indexes.json` from the repository root.

---

### 2. (Optional) Train & Bundle the On-Device TFLite NER Model

Large binary model artifacts (`*.tflite`, `*.safetensors`, `receipt_dataset.json`) are excluded from version control. Without the `.tflite` file, `AIScannerService` automatically uses the built-in `LocalReceiptParser` fallback.

To train and bundle the DistilBERT INT8 TFLite model locally:

```bash
cd ml_pipeline
pip install -r requirements.txt

# 1. Generate synthetic Italian receipt NER dataset (receipt_dataset.json)
python generate_dataset.py

# 2. Fine-tune distilbert-base-multilingual-cased and export INT8 TFLite
python train.py

# 3. Verify TFLite inference on sample receipt lines
python test_tflite.py
```

Then copy the generated `ml_pipeline/ai_models/receipt_ner_distilbert.tflite` into `flutter_app/assets/ai_models/receipt_ner_distilbert.tflite` before running `flutter run`.

---

### 3. (Optional) Rebuild the Local Recipe Database

A pre-built SQLite catalog is already included at `flutter_app/assets/db/recipes_catalog.db`. To regenerate it from source:

```bash
python scripts/build_recipe_db.py
```

---

### 4. (Optional) Firebase Cloud Functions & Emulators

To run the Node.js 18 Cloud Functions scaffold locally with the Firebase Emulator Suite:

```bash
cd functions
npm install
npm run serve
```

---

## Project Documentation

Additional software engineering and UX research artifacts are available in [`documentazione/`](documentazione/):
- **Requirements Analysis Document**: `documentazione/RAD.pdf`
- **Contextual Inquiry**: `documentazione/contextual_inquiry.pdf`
- **Business/Value Canvas**: `documentazione/Canvas.png`
- **User Survey Data & Analysis**: `documentazione/Form/analyze.py`
