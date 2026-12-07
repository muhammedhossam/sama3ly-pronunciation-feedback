# Sama3ly: English pronunciation feedback

A graduation project that scores English pronunciation word by word. A Flutter app records a sentence, a Flask service transcribes it, aligns it to the expected text and returns a per-word pronunciation score.

## What it does

Two modes:

- **Scripted reading** (`POST /upload`): the client sends the sentence the learner was meant to read, plus the recorded audio. The service returns the transcript, the word pairs, their IPA, an overall accuracy and a category per word.
- **Free speech** (`POST /freeSpeech`): the client sends audio only. Whisper transcribes it, and that transcript becomes the reference text for the same scoring.

## How it works

1. Audio arrives base64 encoded in JSON, is written to `file.ogg`, loaded with torchaudio and resampled from 44.1 kHz to 16 kHz.
2. **Recognition:** HuBERT (`facebook/hubert-large-ls960-ft`, CTC) transcribes the recording. Logits are argmaxed and decoded through the Wav2Vec2 processor.
3. **Free speech only:** Whisper (`turbo`, English) transcribes the recording, and that text is used as the reference.
4. **Alignment:** the recognised words are matched to the expected words by solving an edit-distance matrix as a CP-SAT assignment problem (OR-Tools).
5. **Scoring:** both sides are converted to IPA with `eng_to_ipa`. Per word, the Levenshtein distance between the IPA strings gives a percentage. The overall score is total phoneme mismatches over total phonemes.
6. **Categories:** each word maps to the nearest of three thresholds (80, 75, 55) and is returned as a category index.

## API

```
POST /upload
{"file_name": "take.ogg", "real_text": "the sentence to read", "bytes": "<base64 ogg>"}

POST /freeSpeech
{"bytes": "<base64 ogg>"}
```

Both return the same object:

```
{
  "recording_transcript": "...",
  "real_and_transcribed_words": [["word", "heard"], ...],
  "recording_ipa": "...",
  "real_and_transcribed_words_ipa": [["ipa", "ipa"], ...],
  "pronunciation_accuracy": 87,
  "pronunciation_categories": ["0", "1", ...]
}
```

## Running the model service

```bash
pip install -r requirements.txt
python app.py
```

The service listens on `0.0.0.0:8000`. The first run downloads HuBERT and Whisper from Hugging Face. Input is OGG audio at 44.1 kHz, which is what the client records; torchaudio needs ffmpeg or libsndfile to decode it.

`app.py` reads and writes `file.ogg` in the working directory, so run it from `GP-model-main/` and do not send two requests at once.

## The Flutter app

`sam3ly/` is the client: a Flutter app that records the learner, sends the audio to the service and shows the score word by word.

What is in it:

- Accounts and history on Firebase (Auth, Firestore, Storage), with email, Google sign in, OTP and password reset screens.
- Four difficulty levels (Beginner, Intermediate, Fluent, Native) and topic practice, driven by the CSV and text banks in `sam3ly/assets/Data/`.
- A scripted reading screen that scores one sentence at a time, a free-speech screen, an assessment and level-up flow, progress views and a profile screen.
- Recording through `flutter_sound` and `speech_to_text`, playback through `audioplayers`.

`untitled folder/` is an earlier working copy of the same `lib/` tree, kept as it was found, with five screenshots from development. It is not part of the build; `sam3ly/` is the app.

### Running the app

```bash
cd sam3ly
flutter pub get
flutter run
```

The app expects the Flask service on port 8000 of the machine running it. The host is picked in `sam3ly/lib/Helpers/IP_manager.dart`: `10.0.2.2` for an Android emulator (which maps to the host), `127.0.0.1` for desktop, and a hardcoded LAN address for a physical phone, which you have to set to your own machine's IP. Start the service first, then run the app on the same network.

Two things are not in the repository because they are machine and team specific: `android/local.properties`, `android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist`. Firebase itself is configured in `sam3ly/lib/firebase_options.dart`, which is committed. The app also activates Firebase App Check in `main.dart`, with a placeholder web site key.

## Repository layout

| Path | What it is |
| --- | --- |
| `GP-model-main/app.py` | Flask API, the two endpoints, resampling |
| `GP-model-main/models.py` | Model loading: HuBERT for speech, silero for text to speech |
| `GP-model-main/AIModels.py`, `ModelInterfaces.py` | ASR and TTS interfaces and their implementations |
| `GP-model-main/pronunciationTrainer.py` | Scoring pipeline: transcript, matching, accuracy, categories |
| `GP-model-main/WordMatching.py` | Word alignment with OR-Tools CP-SAT |
| `GP-model-main/WordMetrics.py` | Edit distance helpers |
| `GP-model-main/RuleBasedModels.py` | Text to IPA |
| `sam3ly/lib/` | Flutter app source: screens, widgets, helpers, providers |
| `sam3ly/assets/` | Word, sentence and paragraph banks and images the app loads |
| `sam3ly/pubspec.yaml` | App dependencies and the asset folders it declares |
| `sam3ly/android/`, `ios/`, `web/`, `linux/`, `macos/`, `windows/` | Flutter platform runners |
| `untitled folder/` | Earlier working copy of the app's `lib/` and development screenshots |
| `*.txt`, `*.csv` at the root | Vocabulary and phrase banks used for scripted reading |

## Known limitations

- No tests, and no evaluation results: the repository contains no WER, accuracy or latency benchmark.
- Development server only (`debug=True`), a single hardcoded temporary file, and CORS open to all origins.
- The free-speech call in `sam3ly/lib/Helpers/Model_Api.dart` points at an expired ngrok tunnel, so it has to be repointed at your own service before that screen works.
- Text to speech keys are hardcoded in `sam3ly/lib/screens/Assessment.dart`, `LevelUp.dart` and `Real_Practice.dart`, and in the commented-out widget `untitled folder/lib/Widgets/PracticeTopic.dart`. They belong in configuration, and they should be rotated.
- Release builds are signed with the debug key (`signingConfig = signingConfigs.debug`), so the app is not ready to publish as it stands.

## Borrowed code and what the team built

These are two separate statements. Read them together.

**Derived from [ai-pronunciation-trainer](https://github.com/Thiagohgl/ai-pronunciation-trainer), which is licensed AGPL-3.0.** The class structure in `ModelInterfaces.py`, `AIModels.py` and `RuleBasedModels.py`, and the word comparison and scoring code in `WordMatching.py`, `WordMetrics.py` and `pronunciationTrainer.py`, come from that project. We took its approach and the way it is written, and changed parts of it. `WordMetrics.py` also keeps that project's credit to a GitLab snippet for the edit-distance implementation.

**Built by this team.** The Flask API and its two endpoints (`app.py`), the HuBERT wiring used for scripted reading, the Whisper path for free speech, the audio intake and the 44.1 kHz to 16 kHz resampling, the three accuracy thresholds behind the word categories, the vocabulary and phrase banks used for the reading exercises, and the Flutter client in `sam3ly/`.

## Licence

This repository is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**, because it contains code derived from ai-pronunciation-trainer, which is AGPL-3.0. The derived files stay under AGPL-3.0, and a work that combines them with other code is distributed under the same licence. The full licence text is in `LICENSE` at the root; it is the same licence the upstream project uses.

This repository is a modified version of ai-pronunciation-trainer. Changes were made in 2025 and 2026: the service layer, the Whisper free-speech path, the audio handling and the client are new work, and the scoring pipeline was adapted.

Copyright (C) 2025-2026 the Sama3ly graduation project team.
