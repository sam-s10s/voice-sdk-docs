# End of Utterance Detection Architecture

**[← Back to README](README.md)**

How the STT engine and Voice SDK detect utterance boundaries and finalize transcription.

## Overview

An **utterance** is a continuous segment of speech from the STT engine's perspective. Utterance boundaries determine when the engine should finalize partial transcription results into stable, unchanging text.

**Key Distinction:**

- **Utterance**: STT engine concept - when to finalize transcription
- **Turn**: Voice SDK concept - conversational boundary (see [END_OF_TURN.md](END_OF_TURN.md))

## STT Engine Processing

```mermaid
flowchart TD
    A[Audio Input] --> B[Acoustic Model]
    B --> C{Speech Detected?}
    C -->|Yes| D[Language Model]
    C -->|No| E[Silence]
    D --> F{Partial Words}
    F --> G[AddPartialTranscript]
    E --> H{Silence > threshold?}
    H -->|No| D
    H -->|Yes| I[Finalize Words]
    I --> J[AddTranscript]
    J --> K[EndOfUtterance]
```

---

## Detection Modes

Controlled by `end_of_utterance_mode`:

### EXTERNAL

No automatic detection. Client explicitly calls `finalize()`.

```python
# Manual finalization
await client.finalize()
```

**STT Behavior:**

- Continues processing indefinitely
- No `EndOfUtterance` messages
- Client controls all finalization

**Use Case:** Custom VAD, external turn detection

```mermaid
sequenceDiagram
    participant Client
    participant SDK
    participant STT

    STT->>SDK: AddPartialTranscript "Hello"
    SDK->>Client: AddPartialSegment
    STT->>SDK: AddPartialTranscript "Hello there"
    SDK->>Client: AddPartialSegment
    Note over Client: Decides to finalize
    Client->>SDK: finalize()
    SDK->>STT: ForceEndOfUtterance
    STT->>SDK: AddTranscript "Hello there"
    SDK->>Client: AddSegment
```

---

### FIXED

Fixed silence threshold triggers finalization.

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="fixed",
    end_of_utterance_silence_trigger=0.2  # 200ms silence
)
```

**STT Behavior:**

- Waits for specified silence duration
- Immediately finalizes after threshold
- Emits `EndOfUtterance` message

**Message Flow:**

```mermaid
sequenceDiagram
    participant STT
    participant SDK
    participant Client

    STT->>SDK: AddPartialTranscript "Hello"
    SDK->>Client: AddPartialSegment

    Note over STT: 200ms silence
    STT->>SDK: AddTranscript "Hello"
    STT->>SDK: EndOfUtterance
    SDK->>Client: AddSegment
```

**Characteristics:**

- **Latency:** Low (~200-500ms)
- **Accuracy:** May cut off slow speakers
- **Use Case:** Commands, dictation, low-latency systems

---

### ADAPTIVE

Adjusts silence threshold based on speech characteristics.

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,  # Base threshold
    max_delay=0.7
)
```

**STT Behavior:**

- Analyzes speech rate, pauses, disfluencies
- Dynamically adjusts silence threshold
- Longer wait for hesitant/slow speakers
- Shorter wait for confident/fast speakers

**Adaptation Factors:**

```mermaid
flowchart TD
    A[Speech Segment] --> B{Analyze}
    B --> C[Speech Rate]
    B --> D[Disfluencies]
    B --> E[Pauses]
    B --> F[Sentence Completion]

    C --> G{Slow?}
    D --> H{Hesitant?}
    E --> I{Long Pauses?}
    F --> J{Complete Sentence?}

    G -->|Yes| K[Increase Threshold]
    H -->|Yes| K
    I -->|Yes| K
    J -->|Yes| L[Decrease Threshold]

    K --> M[Adjusted Silence Threshold]
    L --> M
```

**Characteristics:**

- **Latency:** Medium (~300-800ms)
- **Accuracy:** Adapts to speaker style
- **Use Case:** Natural conversation, interviews

---

### SMART_TURN

ML-based detection using acoustic features (requires smart turn model).

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="smart_turn",
    end_of_utterance_silence_trigger=0.5,
    smart_turn_config=SmartTurnConfig(
        audio_buffer_length=10.0,
        smart_turn_threshold=0.5
    )
)
```

**STT Behavior:**

- Uses ML model for turn-end detection
- Analyzes prosody, intonation, breathing
- More accurate than silence-only detection

**Processing Flow:**

```mermaid
flowchart TD
    A[Speech Stops] --> B[Extract Audio Context]
    B --> C[ML Model Analysis]
    C --> D{Turn End<br/>Confidence}
    D -->|> threshold| E[Early Finalization]
    D -->|< threshold| F[Extended Wait]
    E --> G[EndOfUtterance]
    F --> H{Silence continues?}
    H -->|Yes| G
    H -->|No| A
```

**Characteristics:**

- **Latency:** Medium-High (~400-900ms)
- **Accuracy:** Best for turn boundaries
- **Use Case:** Conversational AI, voice assistants
- **Requirement:** `pip install speechmatics-voice[smart]`

---

## Configuration Parameters

### end_of_utterance_silence_trigger

Base silence duration before finalization.

```python
# Quick finalization (200ms)
config = VoiceAgentConfig(
    end_of_utterance_silence_trigger=0.2
)

# Patient finalization (800ms)
config = VoiceAgentConfig(
    end_of_utterance_silence_trigger=0.8
)
```

**Guidelines:**

- **0.1-0.3s**: Commands, keywords
- **0.3-0.5s**: General transcription
- **0.5-1.0s**: Slow/hesitant speakers

---

### end_of_utterance_max_delay

Maximum wait time before forcing finalization.

```python
config = VoiceAgentConfig(
    end_of_utterance_max_delay=10.0  # Force finalize after 10s
)
```

**Purpose:** Prevent indefinite waiting during long pauses or thinking time.

---

### max_delay

Maximum transcription delay from STT engine.

```python
config = VoiceAgentConfig(
    max_delay=0.7  # Force partial results every 700ms
)
```

**Effect:**

- Lower values: More frequent updates, lower latency
- Higher values: Better accuracy, higher latency
- Must be greater than `end_of_utterance_silence_trigger`

---

## Relationship to Segments

End of utterance triggers segment finalization:

```mermaid
flowchart LR
    A[EndOfUtterance] --> B[Fragment Buffer]
    B --> C{Has Partial Words?}
    C -->|Yes| D[Finalize Fragments]
    C -->|No| E[No Action]
    D --> F[Create Final Segment ...]
```

**Example:**

```python
# Before EndOfUtterance
AddPartialSegment: "Hello there"  # Some words partial

# After EndOfUtterance
AddSegment: "Hello there."  # All words finalized, punctuation added
```

---

## Interaction with End of Turn

```mermaid
sequenceDiagram
    participant STT as STT Engine
    participant SDK as Voice SDK
    participant Client

    Note over STT: Speech detected
    STT->>SDK: AddPartialTranscript
    SDK->>Client: AddPartialSegment

    Note over STT: FIXED mode: 200ms silence
    STT->>SDK: AddTranscript
    STT->>SDK: EndOfUtterance
    SDK->>Client: AddSegment

    Note over SDK: ADAPTIVE mode: Analyze segment
    Note over SDK: Calculate turn end delay (500ms)
    SDK->>Client: EndOfTurnPrediction (ttl=0.5s)

    Note over SDK: 500ms silence continues
    SDK->>Client: EndOfTurn
```

**Timing:**

1. **End of Utterance** (STT) � Finalizes transcription (~200ms)
2. **End of Turn** (SDK) � Detects conversation boundary (~500ms)

---

## Force Finalization

When `enable_preview_features=True` and mode is `ADAPTIVE` or `SMART_TURN`:

```python
# Force immediate finalization
await client.force_end_of_utterance()
```

**Effect:**

- Bypasses silence threshold
- Immediately finalizes current transcription
- Does NOT trigger end of turn

**Use Case:** Interrupting speaker, switching to new speaker

```mermaid
sequenceDiagram
    participant Client
    participant SDK
    participant STT

    STT->>SDK: AddPartialTranscript "Hello there"
    SDK->>Client: AddPartialSegment
    Note over Client: User interrupts
    Client->>SDK: force_end_of_utterance()
    SDK->>STT: ForceEndOfUtterance
    STT->>SDK: AddTranscript "Hello there"
    SDK->>Client: AddSegment
```

---

## Configuration Examples

### Low-Latency Commands

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="fixed",
    end_of_utterance_silence_trigger=0.15,  # 150ms
    max_delay=0.5
)
```

**Behavior:** Quick finalization, minimal delay

---

### Natural Conversation

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,   # 500ms base
    end_of_utterance_max_delay=3.0,         # Max 3s wait
    max_delay=0.7
)
```

**Behavior:** Adapts to speaker, patient with pauses

---

### Voice Assistant

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="smart_turn",
    end_of_utterance_silence_trigger=0.4,
    smart_turn_config=SmartTurnConfig(
        audio_buffer_length=10.0,
        smart_turn_threshold=0.6  # Higher confidence required
    ),
    max_delay=0.7
)
```

**Behavior:** ML-based, high accuracy for turn detection

---

## Client Implementation

### Handling EndOfUtterance (FIXED mode)

```python
@client.on(AgentServerMessageType.END_OF_UTTERANCE)
def on_end_of_utterance(message):
    print("STT engine finalized utterance")
    # Typically followed by AddSegment
```

**Note:** Only emitted in `FIXED` mode.

---

### Manual Finalization (EXTERNAL mode)

```python
async def process_audio():
    # Custom VAD logic
    if silence_detected():
        await client.finalize()
```

---

### Force Finalization (Preview)

```python
@client.on(AgentServerMessageType.SPEAKER_STARTED)
def on_speaker_change(message):
    # New speaker detected, finalize previous speaker
    asyncio.create_task(client.force_end_of_utterance())
```

---

## Performance Tuning

### Latency vs. Accuracy

```
Lower end_of_utterance_silence_trigger:
 Faster response
 May cut off slow speakers
 May finalize mid-sentence

Higher end_of_utterance_silence_trigger:
 Better accuracy
 Waits for complete thoughts
 Higher latency
```

### Mode Selection

| Mode       | Latency     | Accuracy | Complexity | Use Case     |
| ---------- | ----------- | -------- | ---------- | ------------ |
| EXTERNAL   | Variable    | High\*   | High       | Custom VAD   |
| FIXED      | Low         | Medium   | Low        | Commands     |
| ADAPTIVE   | Medium      | High     | Medium     | Conversation |
| SMART_TURN | Medium-High | Highest  | High       | Voice AI     |

\*Accuracy depends on client implementation

---

## Troubleshooting

### Utterances Finalize Too Quickly

**Symptom:** Words cut off, incomplete sentences

**Solution:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="adaptive",  # Switch from "fixed"
    end_of_utterance_silence_trigger=0.6  # Increase threshold
)
```

---

### Utterances Finalize Too Slowly

**Symptom:** Long delays, system feels unresponsive

**Solution:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="fixed",  # Switch from "adaptive"
    end_of_utterance_silence_trigger=0.3,  # Decrease threshold
    max_delay=0.5  # Force faster partial updates
)
```

---

### Utterances Never Finalize

**Symptom:** Only partial transcripts, no final segments

**Solution:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="fixed",  # Ensure not "external"
    end_of_utterance_max_delay=5.0  # Force finalization after 5s
)
```

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[CONFIG](CONFIG.md)**: Configuration reference
- **[MESSAGES](MESSAGES.md)**: Server message reference
- **[END_OF_TURN](END_OF_TURN.md)**: Turn detection
- **[SEGMENTS](SEGMENTS.md)**: Segment processing
- **[SPEAKERS](SPEAKERS.md)**: Speaker diarization
