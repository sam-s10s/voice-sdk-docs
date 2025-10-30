# Speaker Diarization Architecture

**[← Back to README](README.md)**

How the Voice SDK identifies, tracks, and manages speakers in multi-speaker audio.

## Overview

**Speaker diarization** answers "who spoke when?" by:
- Assigning unique speaker IDs to transcribed words
- Distinguishing between multiple speakers
- Enabling speaker focus and filtering
- Supporting cross-session speaker identification

## Diarization Pipeline

```mermaid
flowchart TD
    A[Audio + Transcription] --> B[Speaker Embedding<br/>Extraction]
    B --> C[Clustering Algorithm]
    C --> D{New Speaker?}
    D -->|Yes| E[Assign New ID<br/>S1, S2, S3...]
    D -->|No| F[Assign Existing ID]
    E --> G[Attribute Words]
    F --> G
    G --> H[Segments with<br/>Speaker IDs]
```

---

## Speaker Identification

### Automatic Speaker IDs

When `enable_diarization=True`, speakers are automatically labeled:

```python
config = VoiceAgentConfig(
    enable_diarization=True
)
```

**ID Format:** `S1`, `S2`, `S3`, ...

**Assignment:** Sequential based on first detection

```mermaid
sequenceDiagram
    participant Audio
    participant STT
    participant Client

    Note over Audio: Speaker A talks (0-2s)
    STT->>Client: Segment (speaker_id="S1")

    Note over Audio: Speaker B talks (3-5s)
    STT->>Client: Segment (speaker_id="S2")

    Note over Audio: Speaker A talks again (6-8s)
    STT->>Client: Segment (speaker_id="S1")
```

---

### Speaker Sensitivity

Controls clustering aggressiveness:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.7  # 0.0 - 1.0
)
```

**Effect:**
- **Low (0.0-0.3)**: Fewer speakers, may merge similar voices
- **Medium (0.4-0.6)**: Balanced (default: `0.5`)
- **High (0.7-1.0)**: More speakers, distinguishes similar voices

```mermaid
flowchart TD
    A[Voice Similarity] --> B{Sensitivity}
    B -->|Low 0.3| C[Merge � S1]
    B -->|Medium 0.5| D[Separate � S1, S2]
    B -->|High 0.8| E[Separate � S1, S2, S3]
```

**Use Cases:**
- **Low**: Similar voices (family members)
- **High**: Distinct voices, prevent merging

---

### Max Speakers

Force specific speaker count:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    max_speakers=2  # Force exactly 2 speakers
)
```

**Behavior:**
- Clusters all speech into N speakers
- Useful for known speaker counts (e.g., interview with 2 people)
- **Warning:** May incorrectly merge additional speakers

**Recommendation:** Omit for automatic detection unless count is certain.

---

### Prefer Current Speaker

Reduce speaker switching for brief pauses:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    prefer_current_speaker=True
)
```

**Effect:**
- Weights consecutive words toward same speaker
- Reduces rapid speaker changes from background noise
- Useful for environments with crosstalk

```
Without prefer_current_speaker:
S1: "Hello"
S2: [brief noise]
S1: "there"

With prefer_current_speaker:
S1: "Hello there"
```

---

## Speaker Focus & Filtering

### Focus Speakers

Process only specific speakers:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1", "S2"],
        focus_mode="retain"
    )
)
```

**Modes:**

#### RETAIN (Default)

Non-focus speakers processed but marked passive.

```mermaid
flowchart TD
    A[All Speakers:<br/>S1, S2, S3] --> B{In Focus List?}
    B -->|Yes: S1, S2| C[Active Segments<br/>is_active=true]
    B -->|No: S3| D[Passive Segments<br/>is_active=false]
    C --> E[Emit in Partial]
    D --> E
    C --> F[Emit in Final]
    D --> G[Hold until next<br/>active speaker]
    G --> F
```

**Use Case:** Context awareness while focusing on main speakers

---

#### IGNORE

Non-focus speakers completely excluded.

```mermaid
flowchart TD
    A[All Speakers:<br/>S1, S2, S3] --> B{In Focus List?}
    B -->|Yes: S1, S2| C[Process]
    B -->|No: S3| D[Discard]
    C --> E[Emit Segments]
```

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1"],
        focus_mode="ignore"  # Completely ignore S2, S3
    )
)
```

**Use Case:** Single-speaker extraction, noise removal

---

### Ignore Speakers

Exclude specific speakers:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        ignore_speakers=["__ASSISTANT__", "S3"]
    )
)
```

**Behavior:**
- Ignored speakers never processed
- No VAD events, no segments
- Useful for filtering out system/assistant voice

**Convention:** Speakers with labels starting/ending with `__` are auto-ignored.

---

### Dynamic Update

Change focus during session:

```python
# During session
client.update_diarization_config(
    SpeakerFocusConfig(
        focus_speakers=["S2"],  # Switch focus to S2
        focus_mode="retain"
    )
)
```

**Use Case:** Following different speakers throughout conversation

---

## Known Speakers

### Cross-Session Recognition

Use speaker identifiers from previous sessions:

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    known_speakers=[
        SpeakerIdentifier(
            label="Alice",
            speaker_identifiers=["abc123def456..."]
        ),
        SpeakerIdentifier(
            label="Bob",
            speaker_identifiers=["xyz789uvw012..."]
        )
    ]
)
```

**Workflow:**

```mermaid
sequenceDiagram
    participant Session1 as Session 1
    participant System
    participant Session2 as Session 2

    Note over Session1: Alice and Bob speak
    Session1->>System: SpeakersResult<br/>[S1: Alice, S2: Bob]
    System->>System: Extract identifiers<br/>Alice: "abc123..."<br/>Bob: "xyz789..."

    Note over Session2: New session
    System->>Session2: Config with known_speakers<br/>[Alice, Bob]
    Note over Session2: Alice speaks
    Session2->>System: Segment (speaker_id="Alice")
    Note over Session2: Recognized!
```

---

### Obtaining Speaker Identifiers

Emitted when speakers are detected:

```python
@client.on(AgentServerMessageType.SPEAKERS_RESULT)
def on_speakers(message):
    # message contains speaker identifiers
    speakers = message['speakers']
    for speaker in speakers:
        label = speaker['label']  # e.g., "S1"
        identifiers = speaker['speaker_identifiers']  # Encrypted IDs
        print(f"{label}: {identifiers}")
```

**Example Message:**
```json
{
  "message": "SpeakersResult",
  "speakers": [
    {
      "label": "S1",
      "speaker_identifiers": ["abc123def456..."]
    },
    {
      "label": "S2",
      "speaker_identifiers": ["xyz789uvw012..."]
    }
  ]
}
```

**Requirements:**
- Minimum ~20 words per speaker for stable identification
- Identifiers are account-specific (encrypted)
- Cannot be shared across Speechmatics accounts

---

### Label Guidelines

**Avoid:**
- Generic labels: `S1`, `S2`, `S3` (reserved for auto-detection)
- System labels: `__XXX__` (auto-ignored)

**Recommended:**
- Descriptive names: `Alice`, `Bob`, `Interviewer`
- Role-based: `Agent`, `Customer`, `Host`

---

## Speaker Metrics

Track speaker activity:

```python
@client.on(AgentServerMessageType.SPEAKER_METRICS)
def on_metrics(message):
    speakers = message['speakers']
    for speaker in speakers:
        speaker_id = speaker['speaker_id']
        word_count = speaker['word_count']
        last_heard = speaker['last_heard']
        print(f"{speaker_id}: {word_count} words, last at {last_heard:.2f}s")
```

**Example:**
```json
{
  "message": "SpeakerMetrics",
  "speakers": [
    {
      "speaker_id": "S1",
      "word_count": 47,
      "last_heard": 12.5
    },
    {
      "speaker_id": "S2",
      "word_count": 23,
      "last_heard": 18.2
    }
  ]
}
```

**Use Cases:**
- Display speaker contribution percentages
- Detect dominant speakers
- Balance conversation participation

---

## VAD with Speaker Attribution

Voice activity detection includes speaker IDs:

```mermaid
sequenceDiagram
    participant Audio
    participant SDK
    participant Client

    Note over Audio: S1 starts speaking
    SDK->>Client: SpeakerStarted<br/>(speaker_id="S1", time=0.24s)

    Note over Audio: S1 speaking...
    SDK->>Client: AddPartialSegment (S1)

    Note over Audio: S1 stops
    SDK->>Client: SpeakerEnded<br/>(speaker_id="S1", time=2.0s)
    SDK->>Client: AddSegment (S1)

    Note over Audio: S2 starts speaking
    SDK->>Client: SpeakerStarted<br/>(speaker_id="S2", time=3.5s)

    Note over Audio: S2 speaking...
    SDK->>Client: AddPartialSegment (S2)
```

**Messages:**
```python
@client.on(AgentServerMessageType.SPEAKER_STARTED)
def on_speaker_start(message):
    speaker_id = message['speaker_id']  # "S1", "S2", "Alice", etc.
    time = message['time']
    print(f"{speaker_id} started at {time:.2f}s")

@client.on(AgentServerMessageType.SPEAKER_ENDED)
def on_speaker_end(message):
    speaker_id = message['speaker_id']
    time = message['time']
    print(f"{speaker_id} ended at {time:.2f}s")
```

---

## Segment Attribution

All segments include speaker information:

```json
{
  "message": "AddSegment",
  "segments": [
    {
      "speaker_id": "S1",
      "is_active": true,
      "text": "Hello there.",
      "metadata": {
        "start_time": 0.24,
        "end_time": 2.0
      }
    }
  ]
}
```

**Fields:**
- `speaker_id`: Speaker identifier
- `is_active`: Speaker is in focus (based on `speaker_config`)

---

## Multi-Speaker Scenarios

### Interview (2 Speakers)

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    max_speakers=2,
    speaker_sensitivity=0.5
)
```

**Result:**
```
S1: "Tell me about your background."
S2: "I graduated from MIT in 2010."
S1: "What did you study?"
S2: "Computer science and mathematics."
```

---

### Meeting (4+ Speakers)

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.7,  # Higher to distinguish similar voices
    prefer_current_speaker=True  # Reduce rapid switching
)
```

**Result:**
```
S1: "Let's start with the quarterly results."
S2: "Revenue is up 15% this quarter."
S3: "That's great news."
S4: "Any concerns about next quarter?"
S2: "We're monitoring market conditions."
```

---

### Voice Assistant (Focus on User)

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        ignore_speakers=["__ASSISTANT__"],  # Ignore assistant voice
        focus_speakers=[],  # Process all other speakers
        focus_mode="retain"
    )
)
```

**Result:**
```
[User - S1]: "What's the weather today?"
[Assistant ignored]
[User - S1]: "Set a timer for 10 minutes."
[Assistant ignored]
```

---

## Performance Considerations

### Computational Cost

Diarization adds processing overhead:

```
No Diarization:    ~50ms per second of audio
With Diarization:  ~80ms per second of audio
```

**Impact:** Minimal for real-time processing

---

### Accuracy Factors

1. **Audio Quality**
   - Clean audio: >95% accuracy
   - Noisy audio: 80-90% accuracy

2. **Speaker Overlap**
   - Sequential speakers: High accuracy
   - Overlapping speech: Reduced accuracy

3. **Voice Similarity**
   - Distinct voices: High accuracy
   - Similar voices: Increase `speaker_sensitivity`

4. **Duration**
   - >5 seconds per speaker: Good clustering
   - <2 seconds: May misattribute

---

## Troubleshooting

### Too Many Speakers Detected

**Symptom:** Rapid speaker switching, S1 � S2 � S1 � S3

**Solution:**
```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.3,  # Reduce sensitivity
    prefer_current_speaker=True,
    max_speakers=2  # If count is known
)
```

---

### Speakers Not Distinguished

**Symptom:** All speech attributed to S1

**Solution:**
```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.8,  # Increase sensitivity
    max_speakers=None  # Allow automatic detection
)
```

---

### Known Speakers Not Recognized

**Symptom:** Known speakers labeled as S1, S2 instead of names

**Checklist:**
1. Sufficient enrollment: >20 words in original session
2. Similar audio conditions: Microphone, environment
3. Identifiers from `SpeakersResult` message
4. Account-specific identifiers

---

## Configuration Examples

### Basic Diarization

```python
config = VoiceAgentConfig(
    enable_diarization=True
)
```

---

### High-Accuracy Multi-Speaker

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.7,
    prefer_current_speaker=True,
    include_results=False  # Exclude raw results for lower bandwidth
)
```

---

### Speaker Focus (Main Speaker Only)

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1"],
        focus_mode="ignore"  # Discard all others
    )
)
```

---

### Cross-Session Recognition

```python
# Session 1: Enroll speakers
config1 = VoiceAgentConfig(
    enable_diarization=True
)
# ... save speaker identifiers from SpeakersResult

# Session 2: Use known speakers
config2 = VoiceAgentConfig(
    enable_diarization=True,
    known_speakers=[
        SpeakerIdentifier(label="Alice", speaker_identifiers=["abc..."]),
        SpeakerIdentifier(label="Bob", speaker_identifiers=["xyz..."])
    ]
)
```

---

## Integration Example

```python
from speechmatics.voice import (
    VoiceAgentClient,
    VoiceAgentConfig,
    SpeakerFocusConfig,
    AgentServerMessageType
)

# Configure with speaker focus
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.6,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1", "S2"],
        focus_mode="retain"
    )
)

client = VoiceAgentClient(api_key="...", config=config)

# Track speakers
speaker_transcripts = {}

@client.on(AgentServerMessageType.SPEAKER_STARTED)
def on_speaker_start(message):
    speaker_id = message['speaker_id']
    print(f"\n{speaker_id} speaking...")

@client.on(AgentServerMessageType.ADD_SEGMENT)
def on_segment(message):
    for segment in message['segments']:
        speaker_id = segment['speaker_id']
        text = segment['text']
        is_active = segment['is_active']

        # Store transcript
        if speaker_id not in speaker_transcripts:
            speaker_transcripts[speaker_id] = []
        speaker_transcripts[speaker_id].append(text)

        # Display
        marker = "" if is_active else "�"
        print(f"{marker} {speaker_id}: {text}")

@client.on(AgentServerMessageType.SPEAKER_METRICS)
def on_metrics(message):
    print("\n--- Speaker Metrics ---")
    for speaker in message['speakers']:
        sid = speaker['speaker_id']
        count = speaker['word_count']
        percent = count / sum(s['word_count'] for s in message['speakers']) * 100
        print(f"{sid}: {count} words ({percent:.1f}%)")
```

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[CONFIG](CONFIG.md)**: Configuration reference
- **[MESSAGES](MESSAGES.md)**: Server message reference
- **[SEGMENTS](SEGMENTS.md)**: Segment processing
- **[END_OF_UTTERANCE](END_OF_UTTERANCE.md)**: Utterance detection
- **[END_OF_TURN](END_OF_TURN.md)**: Turn detection
