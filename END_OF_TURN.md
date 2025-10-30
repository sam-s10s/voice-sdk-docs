# End of Turn Detection Architecture

**[← Back to README](README.md)**

How the Voice SDK detects and predicts turn boundaries in conversational speech.

## Overview

A **turn** encompasses one or more utterances from active speakers. Turn detection determines when a speaker has finished their contribution in a conversation, enabling:

- Conversational systems to respond at appropriate moments
- Transcription segmentation at natural boundaries
- Predictive UI updates before turn completion

## Turn Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NoTurn: Session starts
    NoTurn --> TurnActive: Speech detected
    TurnActive --> PredictingEnd: Silence detected
    PredictingEnd --> TurnActive: Speech resumes (Reset)
    PredictingEnd --> TurnEnded: Silence threshold met
    TurnEnded --> NoTurn: Turn finalized
    TurnEnded --> TurnActive: New speech
```

---

## Message Sequence

Complete turn with prediction:

```mermaid
sequenceDiagram
    participant Client
    participant SDK
    participant STT as STT Engine

    Note over SDK: Speaker detected
    SDK->>Client: SpeakerStarted (S1, 0.24s)
    SDK->>Client: StartOfTurn (turn_id=0)

    STT->>SDK: Transcription "Hello there."
    SDK->>Client: AddPartialSegment
    SDK->>Client: AddSegment

    Note over SDK: Speaker stopped
    SDK->>Client: SpeakerEnded (S1, 2.0s)

    Note over SDK: Analyze segment annotations
    SDK->>Client: EndOfTurnPrediction<br/>(turn_id=0, ttl=0.56s)

    alt Speaker resumes
        SDK->>Client: SpeakerStarted (S1, 2.3s)
        SDK->>Client: EndOfTurnReset (turn_id=0)
    else Silence continues
        Note over SDK: Silence threshold met
        SDK->>Client: EndOfTurn<br/>(turn_id=0, start=0.24s, end=2.0s)
    end
```

---

## Turn Detection Modes

Controlled by `end_of_utterance_mode`:

### EXTERNAL

Manual control. Client explicitly calls `finalize(end_of_turn=True)`.

```python
# Client controls turn boundaries
client.finalize(end_of_turn=True)
```

**Use Case:** Custom turn detection logic, external VAD systems

**Messages Emitted:** None (client-controlled)

---

### FIXED

Uses fixed silence threshold from `end_of_utterance_silence_trigger`.

```mermaid
flowchart TD
    A[Speaker stops] --> B{Silence duration}
    B -->|< threshold| C[Wait]
    B -->|>= threshold| D[End of Utterance]
    D --> E[End of Turn]
    E --> F[Emit EndOfTurn]
```

**Configuration:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="fixed",
    end_of_utterance_silence_trigger=0.2  # 200ms silence
)
```

**Use Case:** Low-latency systems, command recognition

**Messages Emitted:**

- `StartOfTurn`
- `EndOfTurn`

---

### ADAPTIVE

Adjusts turn end timing based on speech characteristics.

```mermaid
flowchart TD
    A[Speaker stops] --> B[Analyze Last Segment]
    B --> C{Calculate Delay}
    C --> D[Base Multiplier � Penalties]
    D --> E{Annotations}
    E -->|Slow speaker| F[� 2.0]
    E -->|Ends with EOS| G[� 0.9]
    E -->|Has disfluency| H[� 1.25]
    F --> I[Predicted Delay]
    G --> I
    H --> I
    I --> J[Wait for delay]
    J --> K{Speech resumed?}
    K -->|Yes| L[Reset prediction]
    K -->|No| M[End of Turn]
```

**Configuration:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,
    end_of_turn_config=EndOfTurnConfig(
        base_multiplier=1.75,
        min_end_of_turn_delay=0.025
    )
)
```

**Use Case:** Natural conversations, interview transcription

**Messages Emitted:**

- `StartOfTurn`
- `EndOfTurnPrediction` (predicted timing)
- `EndOfTurnReset` (if prediction wrong)
- `EndOfTurn`

---

### SMART_TURN

ML-based turn detection using acoustic features.

```mermaid
flowchart TD
    A[Speaker stops] --> B[Extract Audio Slice]
    B --> C[Apply ADAPTIVE penalties]
    C --> D{Turn End<br/>Confidence}
    D -->|above threshold| E[Predict Turn End]
    D -->|below threshold| F[Predict Continuation]
    E --> G[Apply Positive Penalty]
    F --> H[Apply Negative Penalty]
    G --> I[Calculate Final Delay]
    H --> I
    I --> J{Speech resumed?}
    J -->|Yes| K[Reset prediction]
    J -->|No| L[End of Turn]
```

**Configuration:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="smart_turn",
    smart_turn_config=SmartTurnConfig(
        audio_buffer_length=10.0,
        smart_turn_threshold=0.5,
        positive_penalty=-1.0,   # Reduce delay if ML predicts end
        negative_penalty=2.5     # Increase delay if ML predicts continuation
    )
)
```

**Use Case:** High-accuracy conversational systems

**Requirements:** `pip install speechmatics-voice[smart]`

**Messages Emitted:**

- `StartOfTurn`
- `EndOfTurnPrediction` (includes `smart_turn_true/false` reason)
- `EndOfTurnReset`
- `EndOfTurn`

---

## Delay Calculation (ADAPTIVE/SMART_TURN)

### Formula

```
delay = base_multiplier � penalty_product � end_of_utterance_silence_trigger
clamped_delay = min(delay, end_of_utterance_max_delay)
final_delay = max(clamped_delay - last_ttfb, min_end_of_turn_delay)
```

**Where:**

- `base_multiplier`: Base delay multiplier (default: `1.75`)
- `penalty_product`: Product of all applicable penalties
- `end_of_utterance_silence_trigger`: Base silence threshold
- `last_ttfb`: Time to first byte (processing latency)
- `min_end_of_turn_delay`: Minimum delay (default: `0.025`)

### Penalty System

Penalties multiply based on segment annotations:

```python
EndOfTurnConfig(
    base_multiplier=1.75,
    penalties=[
        # Increase delay for slow speakers
        EndOfTurnPenaltyItem(
            penalty=3.0,
            annotation=[AnnotationFlags.VERY_SLOW_SPEAKER]
        ),
        EndOfTurnPenaltyItem(
            penalty=2.0,
            annotation=[AnnotationFlags.SLOW_SPEAKER]
        ),

        # Increase delay for disfluencies
        EndOfTurnPenaltyItem(
            penalty=2.5,
            annotation=[AnnotationFlags.ENDS_WITH_DISFLUENCY]
        ),
        EndOfTurnPenaltyItem(
            penalty=0.25,
            annotation=[AnnotationFlags.HAS_DISFLUENCY]
        ),

        # Increase delay when NO sentence ending
        EndOfTurnPenaltyItem(
            penalty=1.0,
            annotation=[AnnotationFlags.ENDS_WITH_EOS],
            is_not=True  # Apply when NOT present
        ),

        # Decrease delay for clean sentence endings
        EndOfTurnPenaltyItem(
            penalty=-0.1,
            annotation=[
                AnnotationFlags.ENDS_WITH_EOS,
                AnnotationFlags.ENDS_WITH_FINAL
            ]
        )
    ]
)
```

### Calculation Example

**Scenario:** Slow speaker ending with complete sentence

```
Base: 1.75
Penalty (slow_speaker): � 2.0
Penalty (ends_with_eos, ends_with_final): � -0.1
Silence trigger: 0.5s

delay = 1.75 � 2.0 � (-0.1) � 0.5 = -0.175s
� Clamped to min_end_of_turn_delay (0.025s)
� Final delay: 0.025s (25ms)
```

**Result:** Quick turn end due to clean sentence termination

---

## Prediction Messages

### EndOfTurnPrediction

Emitted when silence suggests turn end.

**Fields:**

- `turn_id`: Turn identifier
- `metadata.ttl`: Time remaining until predicted end (seconds)
- `metadata.reasons`: List of factors influencing prediction

**Example:**

```json
{
  "message": "EndOfTurnPrediction",
  "turn_id": 0,
  "metadata": {
    "ttl": 0.56,
    "reasons": ["ends_with_eos__ends_with_final"]
  }
}
```

**Common Reasons:**

- `ends_with_eos__ends_with_final`: Clean sentence ending
- `slow_speaker`: Adjusted for slow speech
- `very_slow_speaker`: Adjusted for very slow speech
- `ends_with_disfluency`: Speaker hesitated
- `has_disfluency`: Contains disfluent speech
- `smart_turn_true`: ML model predicts turn end
- `smart_turn_false`: ML model predicts continuation
- `not__ends_with_eos`: No sentence terminator

---

### EndOfTurnReset

Prediction cancelled. Speaker resumed after predicted end.

**Fields:**

- `turn_id`: Turn identifier
- `metadata.time`: Time when reset occurred

**Example:**

```json
{
  "message": "EndOfTurnReset",
  "turn_id": 0,
  "metadata": {
    "time": 2.5
  }
}
```

---

### EndOfTurn

Turn finalized. No more speech after silence threshold.

**Fields:**

- `turn_id`: Turn identifier
- `metadata.start_time`: Turn start time
- `metadata.end_time`: Turn end time

**Example:**

```json
{
  "message": "EndOfTurn",
  "turn_id": 0,
  "metadata": {
    "start_time": 0.24,
    "end_time": 2.0
  }
}
```

## Client Implementation

### Basic Handler

```python
@client.on(AgentServerMessageType.START_OF_TURN)
def on_turn_start(message):
    turn_id = message['turn_id']
    print(f"Turn {turn_id} started")
    # Prepare UI for new turn

@client.on(AgentServerMessageType.END_OF_TURN)
def on_turn_end(message):
    turn_id = message['turn_id']
    duration = message['metadata']['end_time'] - message['metadata']['start_time']
    print(f"Turn {turn_id} ended (duration: {duration:.2f}s)")
    # Finalize turn processing
```

---

### With Predictions

```python
import asyncio

pending_response_task = None

@client.on(AgentServerMessageType.END_OF_TURN_PREDICTION)
def on_prediction(message):
    global pending_response_task
    ttl = message['metadata']['ttl']
    reasons = message['metadata']['reasons']

    print(f"Turn likely ending in {ttl:.2f}s ({reasons})")

    # Schedule response preparation
    if pending_response_task:
        pending_response_task.cancel()
    pending_response_task = asyncio.create_task(
        prepare_response(delay=ttl)
    )

@client.on(AgentServerMessageType.END_OF_TURN_RESET)
def on_reset(message):
    global pending_response_task
    print("Turn prediction reset - speaker continued")

    # Cancel premature response
    if pending_response_task:
        pending_response_task.cancel()
        pending_response_task = None

@client.on(AgentServerMessageType.END_OF_TURN)
def on_turn_end(message):
    global pending_response_task
    print("Turn confirmed ended")

    # Deliver response immediately
    if pending_response_task:
        pending_response_task.cancel()
    asyncio.create_task(deliver_response())
```

---

## Relationship to End of Utterance

- **End of Utterance**: STT engine finalizes transcription
- **End of Turn**: Voice SDK determines conversation boundary

```mermaid
flowchart LR
    A[End of Utterance] -->|Triggers| B[Segment Finalization]
    B -->|Starts| C[Turn End Detection]
    C -->|May trigger| D[End of Turn]
```

See [END_OF_UTTERANCE.md](END_OF_UTTERANCE.md) for utterance detection details.

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[CONFIG](CONFIG.md)**: Configuration reference
- **[MESSAGES](MESSAGES.md)**: Server message reference
- **[END_OF_UTTERANCE](END_OF_UTTERANCE.md)**: Utterance detection
- **[SEGMENTS](SEGMENTS.md)**: Segment processing
- **[SPEAKERS](SPEAKERS.md)**: Speaker diarization
