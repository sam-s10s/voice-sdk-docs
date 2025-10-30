# 🎙️ Speechmatics Voice SDK Architecture

> **Real-time conversational speech-to-text with turn detection, speaker diarization, and adaptive boundaries**

[![Python](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![Real-time](https://img.shields.io/badge/ingenuity-stellar-brightgreen.svg)](END_OF_UTTERANCE.md#fixed)

### Voice SDK vs RT SDK

**Voice SDK** (`speechmatics-voice`) is purpose-built for **conversational AI**, while **RT SDK** (`speechmatics-rt`) is a general-purpose **transcription client**.

| Feature                 | Voice SDK                              | RT SDK                                  |
| ----------------------- | -------------------------------------- | --------------------------------------- |
| **Use Case**            | Conversational AI, voice assistants    | General transcription, batch processing |
| **Turn Detection**      | ✅ ML-based with predictions           | ❌ Manual control only                  |
| **Adaptive Boundaries** | ✅ ADAPTIVE/SMART_TURN modes           | ❌ Fixed timing                         |
| **Segment Processing**  | ✅ Fragment accumulation & annotations | ❌ Raw transcripts                      |
| **Speaker Focus**       | ✅ Active/passive speaker filtering    | ❌ Basic diarization                    |
| **Partial Updates**     | ✅ Progressive segments with metadata  | ✅ Partial transcripts                  |
| **Configuration**       | Preset-based for common scenarios      | Flexible TranscriptionConfig            |

**When to use Voice SDK:** Building conversational systems that need to know **when to respond** (voice assistants, meeting bots, interview tools).

**When to use RT SDK:** Transcribing audio files, multi-channel processing, or when you need direct control over transcription flow.

---

## 📖 What is the Voice SDK?

The Speechmatics Voice SDK transforms raw audio streams into structured conversational transcription with:

- **🔊 Real-time STT**: Low-latency speech-to-text transcription
- **👥 Speaker Diarization**: Automatic speaker identification and attribution
- **💬 Turn Detection**: ML-powered conversation boundary detection
- **📊 Partial + Final Results**: Progressive transcription updates
- **🎯 Smart Segmentation**: Context-aware utterance and sentence boundaries
- **⚙️ Adaptive Configuration**: Modes for commands, dictation, and conversation

<details>
<summary><b>🎯 Core Architecture</b></summary>

```mermaid
flowchart TD
    A[Audio Input] --> B[STT Engine]
    B --> C[Fragment Accumulation]
    C --> D[Segment Creation]
    D --> E{Emit Mode}
    E -->|Partial| F[AddPartialSegment]
    E -->|Final| G[AddSegment]

    B --> H[Voice Activity<br/>Detection]
    H --> I[SpeakerStarted/<br/>SpeakerEnded]

    D --> J[End of Utterance<br/>Detection]
    J --> K[End of Turn<br/>Detection]
    K --> L[EndOfTurn]

    B --> M[Speaker<br/>Diarization]
    M --> N[Speaker Attribution]
    N --> D

    F --> O[Client Application]
    G --> O
    I --> O
    L --> O

    style B fill:#e1f5ff
    style C fill:#fff4e1
    style D fill:#e8f5e9
    style M fill:#fce4ec
```

</details>

---

## 🗺️ Documentation Map

| Document                                          | Description                       | Use When...                          |
| ------------------------------------------------- | --------------------------------- | ------------------------------------ |
| **[⚙️ CONFIG.md](CONFIG.md)**                     | Full configuration options        | Tuning SDK behavior                  |
| **[📋 MESSAGES.md](MESSAGES.md)**                 | Complete server message reference | Building client handlers             |
| **[📝 SEGMENTS.md](SEGMENTS.md)**                 | Fragment accumulation & emission  | Understanding transcription flow     |
| **[🔚 END_OF_UTTERANCE.md](END_OF_UTTERANCE.md)** | STT utterance finalization        | Configuring transcription boundaries |
| **[💬 END_OF_TURN.md](END_OF_TURN.md)**           | Turn detection & prediction       | Building conversational systems      |
| **[👥 SPEAKERS.md](SPEAKERS.md)**                 | Diarization & speaker management  | Multi-speaker scenarios              |

---

## 🚀 Quick Start

```python
from speechmatics.voice import (
    VoiceAgentClient,
    VoiceAgentConfig,
    VoiceAgentConfigPreset,
    AgentServerMessageType
)

# Use preset for common scenarios
config = VoiceAgentConfigPreset.CONVERSATION_ADAPTIVE()

# Or customize any preset
config = VoiceAgentConfigPreset.CONVERSATION_ADAPTIVE(
    overlay=VoiceAgentConfig(
        speaker_sensitivity=0.7
    )
)

client = VoiceAgentClient(api_key="YOUR_API_KEY", config=config)

# Handle real-time transcription
@client.on(AgentServerMessageType.ADD_PARTIAL_SEGMENT)
def on_partial(message):
    for segment in message['segments']:
        print(f"[Partial] {segment['speaker_id']}: {segment['text']}")

@client.on(AgentServerMessageType.ADD_SEGMENT)
def on_final(message):
    for segment in message['segments']:
        print(f"[Final] {segment['speaker_id']}: {segment['text']}")

@client.on(AgentServerMessageType.END_OF_TURN)
def on_turn_end(message):
    print(f"Turn {message['turn_id']} complete")

# Stream audio
async with client:
    await client.send_audio(audio_stream)
```

---

## 🧩 Key Concepts

<table>
<tr>
<td width="50%">

### 📦 **Fragments & Segments**

Raw STT results accumulate as **fragments** (individual words), which are grouped into **segments** by speaker and finalization state.

**[→ Learn more](SEGMENTS.md)**

</td>
<td width="50%">

### 🔚 **Utterance vs Turn**

- **Utterance**: STT engine concept — when to finalize transcription
- **Turn**: Voice SDK concept — conversational boundary

**[→ Learn more](END_OF_UTTERANCE.md) | [→ Learn more](END_OF_TURN.md)**

</td>
</tr>
<tr>
<td>

### 👤 **Speaker Diarization**

Automatic "who spoke when" with:

- Speaker IDs (`S1`, `S2`, ...)
- Cross-session recognition
- Focus filtering

**[→ Learn more](SPEAKERS.md)**

</td>
<td>

### 🎯 **Detection Modes**

| Mode           | Latency | Accuracy | Use Case     |
| -------------- | ------- | -------- | ------------ |
| **FIXED**      | Low     | Medium   | Commands     |
| **ADAPTIVE**   | Medium  | High     | Conversation |
| **SMART_TURN** | High    | Highest  | Voice AI     |

**[→ Learn more](END_OF_UTTERANCE.md#detection-modes)**

</td>
</tr>
</table>

---

## 📊 Message Flow

**Complete transcription lifecycle:**

```mermaid
sequenceDiagram
    participant Audio
    participant STT as STT Engine
    participant SDK as Voice SDK
    participant Client

    Note over Audio: Speech detected (S1)
    STT->>SDK: Acoustic features
    SDK->>Client: SpeakerStarted (S1, 0.24s)
    SDK->>Client: StartOfTurn (turn_id=0)

    Note over STT: Partial recognition
    STT->>SDK: AddPartialTranscript "Hello"
    SDK->>Client: AddPartialSegment (S1: "Hello")

    STT->>SDK: AddPartialTranscript "Hello there"
    SDK->>Client: AddPartialSegment (S1: "Hello there")

    Note over STT: Finalization
    STT->>SDK: AddTranscript "Hello there."
    STT->>SDK: EndOfUtterance

    Note over Audio: Speaker stops
    SDK->>Client: SpeakerEnded (S1, 2.0s)
    SDK->>Client: AddSegment (S1: "Hello there.")

    Note over SDK: Analyze segment
    SDK->>Client: EndOfTurnPrediction (ttl=0.56s)

    Note over Audio: Silence continues
    SDK->>Client: EndOfTurn (turn_id=0, 0.24-2.0s)
```

**[→ Explore all messages](MESSAGES.md)**

---

## ⚙️ Configuration Presets

Pre-tuned configurations for common scenarios:

```python
from speechmatics.voice import VoiceAgentConfigPreset

# Low-latency commands (200ms finalization, FIXED mode)
config = VoiceAgentConfigPreset.LOW_LATENCY()

# Balanced conversation (ADAPTIVE mode, 500ms trigger)
config = VoiceAgentConfigPreset.CONVERSATION_ADAPTIVE()

# High-accuracy conversation (SMART_TURN mode with ML)
config = VoiceAgentConfigPreset.CONVERSATION_SMART_TURN()

# Note-taking and transcription (1s finalization)
config = VoiceAgentConfigPreset.SCRIBE()

# Customize any preset with overlay
config = VoiceAgentConfigPreset.CONVERSATION_ADAPTIVE(
    overlay=VoiceAgentConfig(
        speaker_sensitivity=0.7
    )
)
```

**[→ Full configuration reference](CONFIG.md#presets)**

---

## 🎛️ Tuning Guide

### 🎯 **Use Case → Configuration**

<details>
<summary><b>🗣️ Voice Commands (Low Latency)</b></summary>

```python
VoiceAgentConfig(
    end_of_utterance_mode="fixed",
    end_of_utterance_silence_trigger=0.15,  # 150ms
    max_delay=0.5,
    speech_segment_config=SpeechSegmentConfig(
        emit_mode="on_finalized_sentence"
    )
)
```

**Characteristics:** Fast finalization, minimal delay, may cut off slow speakers

</details>

<details>
<summary><b>💬 Natural Conversation (Adaptive)</b></summary>

```python
VoiceAgentConfig(
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,   # 500ms base
    end_of_utterance_max_delay=3.0,
    max_delay=0.7,
    end_of_turn_config=EndOfTurnConfig(
        base_multiplier=1.75
    )
)
```

**Characteristics:** Adapts to speaker style, patient with pauses, prediction messages

</details>

<details>
<summary><b>🤖 Voice Assistant (Smart Turn)</b></summary>

```python
VoiceAgentConfig(
    end_of_utterance_mode="smart_turn",
    end_of_utterance_silence_trigger=0.5,
    smart_turn_config=SmartTurnConfig(
        audio_buffer_length=10.0,
        smart_turn_threshold=0.6
    ),
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        ignore_speakers=["__ASSISTANT__"]
    )
)
```

**Characteristics:** ML-based turn detection, high accuracy, requires smart turn model

</details>

<details>
<summary><b>👥 Multi-Speaker Meeting</b></summary>

```python
VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.7,         # Distinguish similar voices
    prefer_current_speaker=True,     # Reduce rapid switching
    end_of_utterance_mode="adaptive",
    speech_segment_config=SpeechSegmentConfig(
        emit_mode="on_speaker_ended"
    )
)
```

**Characteristics:** High diarization accuracy, stable speaker attribution

</details>

---

## 🔍 Troubleshooting

| Symptom                         | Likely Cause                   | Solution                                                                           |
| ------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------- |
| Words cut off mid-sentence      | `silence_trigger` too low      | Increase to 0.5-0.8s **[→](END_OF_UTTERANCE.md#utterances-finalize-too-quickly)**  |
| Long delays before finalization | `silence_trigger` too high     | Decrease to 0.2-0.3s **[→](END_OF_UTTERANCE.md#utterances-finalize-too-slowly)**   |
| Too many speaker switches       | `speaker_sensitivity` too high | Decrease to 0.3-0.5 **[→](SPEAKERS.md#too-many-speakers-detected)**                |
| All speech one speaker          | `speaker_sensitivity` too low  | Increase to 0.7-0.9 **[→](SPEAKERS.md#speakers-not-distinguished)**                |
| Only partial results, no finals | Missing finalization           | Set `end_of_utterance_mode` **[→](END_OF_UTTERANCE.md#utterances-never-finalize)** |

---

## 📚 Related Resources

- **[Python SDK Repository](https://github.com/speechmatics/speechmatics-python)**
- **[API Documentation](https://docs.speechmatics.com/)**
- **[WebSocket Protocol](https://docs.speechmatics.com/rt-api-ref)**
- **[Voice SDK Examples](../../examples/voice/)**

---

## 🏗️ Architecture Layers

```mermaid
graph TB
    subgraph "Client Layer"
        A[Your Application]
    end

    subgraph "SDK Layer"
        B[VoiceAgentClient]
        C[Fragment Buffer]
        D[Segment Processor]
        E[Turn Detector]
        F[Speaker Manager]
        G[Smart Turn Model<br/>acoustic analysis]
    end

    subgraph "STT Engine"
        H[Acoustic Model]
        I[Language Model]
        J[Diarization Model]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G

    B <--> H
    H --> I
    H --> J
    I --> B
    J --> F

    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fce4ec
    style F fill:#fff9c4
    style G fill:#ffe0f0
    style H fill:#ffebee
    style I fill:#e0f2f1
    style J fill:#f1f8e9
```
