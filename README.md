# Sama3ly: English pronunciation feedback

A graduation project that scores English pronunciation word by word. A client records a sentence, a Flask service transcribes it, aligns it to the expected text and returns a per-word pronunciation score.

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

## Running it

```bash
pip install -r requirements.txt
python app.py
```

The service listens on `0.0.0.0:8000`. The first run downloads HuBERT and Whisper from Hugging Face. Input is OGG audio at 44.1 kHz, which is what the client records; torchaudio needs ffmpeg or libsndfile to decode it.

`app.py` reads and writes `file.ogg` in the working directory, so run it from `GP-model-main/` and do not send two requests at once.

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
| `*.txt`, `*.csv` at the root | Vocabulary and phrase banks used for scripted reading |

## Known limitations

- No tests, and no evaluation results: the repository contains no WER, accuracy or latency benchmark.
- Development server only (`debug=True`), a single hardcoded temporary file, and CORS open to all origins.
- The Flutter client source (`pubspec.yaml`, `lib/`) is not committed, so the app cannot be built from this repository as it stands.

## Borrowed code and what the team built

These are two separate statements. Read them together.

**Derived from [ai-pronunciation-trainer](https://github.com/Thiagohgl/ai-pronunciation-trainer), which is licensed AGPL-3.0.** The class structure in `ModelInterfaces.py`, `AIModels.py` and `RuleBasedModels.py`, and the word comparison and scoring code in `WordMatching.py`, `WordMetrics.py` and `pronunciationTrainer.py`, come from that project. We took its approach and the way it is written, and changed parts of it. `WordMetrics.py` also keeps that project's credit to a GitLab snippet for the edit-distance implementation.

**Built by this team.** The Flask API and its two endpoints (`app.py`), the HuBERT wiring used for scripted reading, the Whisper path for free speech, the audio intake and the 44.1 kHz to 16 kHz resampling, the three accuracy thresholds behind the word categories, the vocabulary and phrase banks used for the reading exercises, and the Flutter client.

## Licence

This repository is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**, because it contains code derived from ai-pronunciation-trainer, which is AGPL-3.0. The derived files stay under AGPL-3.0, and a work that combines them with other code is distributed under the same licence. The full licence text is in `LICENSE` at the root; it is the same licence the upstream project uses.

This repository is a modified version of ai-pronunciation-trainer. Changes were made in 2025 and 2026: the service layer, the Whisper free-speech path, the audio handling and the client are new work, and the scoring pipeline was adapted.

Copyright (C) 2025-2026 the Sama3ly graduation project team.
