# Nepali Speech-to-Text Test Project

This project is an experimental set of Jupyter notebooks for capturing audio on Windows and converting spoken speech into text. The primary test target is Nepali speech, but the audio utility notebook also demonstrates transcription with the general-purpose Faster-Whisper model.

The project is a notebook-based prototype, not a production STT service. It does not include a web API, database, or deployed real-time application.

## System architecture

```mermaid
flowchart LR
    A[Microphone / WASAPI device] --> B[Sounddevice audio stream]
    B --> C{Capture mode}

    C -->|Live capture| D[Fixed audio blocks]
    D --> E[RMS energy VAD]
    E -->|Speech utterance| F[Queue]
    F --> G[Resampling and mono conversion]
    G --> H[Audio normalization]
    H --> I[Whisper Nepali model]
    I --> J[Nepali text]
    J --> K[Live transcript file]

    C -->|Recorded clip| L[WAV capture]
    L --> M[FFmpeg MP3/WAV conversion]
    M --> N[16 kHz mono PCM]
    N --> O[Whisper model]
    O --> P[Timestamped or plain transcript]
```

## Processing pipeline

### 1. Audio capture

The notebooks use `sounddevice` to access Windows audio devices. In the tested environment:

- Microphone: device ID `9`
- Speaker/output: device ID `8`
- Capture format: 48 kHz, stereo or mono float32 audio
- Block size: 512 or 1024 samples, depending on the notebook

Device IDs can differ between computers. List available devices with `sounddevice.query_devices()` before changing `MIC_ID` or `SPEAKER_ID`.

### 2. Segmentation and voice activity detection

The live notebook in `Auto_audio_translate_test.ipynb` performs lightweight voice activity detection using RMS audio energy:

- Speech is detected above an RMS threshold.
- Silence is held for a configurable hangover period to avoid splitting words.
- Segments are limited by minimum and maximum utterance durations.
- Candidate utterances are placed on a thread-safe queue.
- Raw session audio can also be saved as `session_raw.wav`.

This is a signal-energy VAD, not a separate machine-learning VAD.

### 3. Audio preprocessing

Before ASR inference, captured audio is:

1. Converted from stereo to mono when necessary.
2. Resampled to 16 kHz.
3. Converted to float32 PCM.
4. Peak-normalized.

This preprocessing is required because Whisper processors and models expect 16 kHz waveform input.

### 4. ASR model and decoding

The project implements two ASR approaches:

| Notebook | Model | Execution | Primary use |
|---|---|---|---|
| `Auto_audio_translate_test.ipynb` | `Dragneel/whisper-small-nepali` | Hugging Face Transformers | Live microphone transcription |
| `Nepali_Text_Transcribe.ipynb` | `Dragneel/whisper-small-nepali` | Hugging Face Transformers | Recorded `mic_capture.mp3` transcription |
| `Audio_tests_with_python.ipynb` | OpenAI Whisper `small` through Faster-Whisper | CPU with INT8 quantization | General recording and playback tests |

For the Nepali model, the decoder is explicitly constrained to:

- Language: Nepali (`ne`)
- Task: transcription
- No timestamps

The live pipeline uses CUDA with float16 when available and falls back to CPU with float32.

## Notebook responsibilities

### `Auto_audio_translate_test.ipynb`

The main real-time Nepali test. It:

- Captures microphone audio.
- Segments speech by RMS and silence thresholds.
- Runs transcription in a separate worker thread.
- Writes timestamped output to `live_transcript_ne.txt`.
- Saves the complete raw recording to `session_raw.wav`.

### `Nepali_Text_Transcribe.ipynb`

A file-based Nepali transcription workflow. It:

- Records a microphone clip.
- Writes `mic_capture.wav` and `mic_capture.mp3`.
- Decodes the MP3 through FFmpeg.
- Transcribes fixed 30-second chunks.
- Writes the complete result to `transcript_ne.txt`.

### `Audio_tests_with_python.ipynb`

A utility notebook for:

- Enumerating audio devices.
- Capturing microphone audio.
- Monitoring RMS levels.
- Saving and playing WAV/MP3 files.
- Comparing general Faster-Whisper transcription against the Nepali-optimized model workflow.
- Writing timestamped English/general Whisper results to `transcript.txt`.

## Project data flow

```text
Microphone
  -> sounddevice callback
  -> NumPy PCM blocks
  -> RMS segmentation or WAV/MP3 recording
  -> FFmpeg conversion / 16 kHz mono normalization
  -> Whisper processor
  -> Whisper model
  -> decoded text
  -> notebook console and transcript file
```

## Generated artifacts

| File | Purpose |
|---|---|
| `mic_capture.wav` | Raw or resampled microphone recording |
| `mic_capture.mp3` | Compressed microphone recording |
| `session_raw.wav` | Full live capture session |
| `transcript.txt` | General Faster-Whisper timestamped transcript |
| `transcript_ne.txt` | File-based Nepali transcript |
| `live_transcript_ne.txt` | Timestamped live Nepali transcript |

The `.wav`, `.mp3`, and `.txt` output files are ignored by Git through `.gitignore`.

## Setup

Install the notebooks' dependencies in a Python environment:

```powershell
python -m pip install sounddevice soundfile torch transformers
python -m pip install imageio-ffmpeg faster-whisper av
python -m pip install jupyter
```

Use the main notebook from Jupyter or VS Code:

```powershell
python -m jupyter notebook
```

On Windows, confirm that the selected microphone is available and permissioned. Running `sd.query_devices()` in the audio utilities notebook will show the exact device IDs for the current machine.

## Design characteristics

- **Near-real-time:** live audio is segmented and sent to a background transcription thread.
- **Thread-separated:** capture callbacks and model inference run independently.
- **CPU/CUDA-aware:** the Nepali Transformers pipeline selects CUDA when available.
- **Model-downloaded:** Whisper model weights are loaded from Hugging Face, so the initial run may require internet access and cache storage.
- **Hardware-dependent:** device IDs and Windows audio drivers require local configuration.
- **Best-effort segmentation:** RMS-only VAD can capture noise or split weak speech.
- **Prototype logging:** results are appended or written directly to text files rather than stored in a structured backend.
