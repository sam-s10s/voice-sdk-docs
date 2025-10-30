# Segment Processing Architecture

**[← Back to README](README.md)**

How the Voice SDK accumulates, processes, and emits partial and final transcription segments.

## Overview

The SDK processes raw STT transcription results into structured segments that combine:
- Speaker attribution (diarization)
- Partial and final word states
- Punctuation and sentence boundaries
- Processing annotations

## Processing Pipeline

```mermaid
flowchart TD
    A[Raw STT Results] --> B[Fragment Creation]
    B --> C[Fragment Buffer]
    C --> D{Transcription<br/>Update?}
    D -->|Yes| E[Create Segment View]
    E --> F[Annotate Segments]
    F --> G{Emit Mode}
    G -->|Partial| H[AddPartialSegment]
    G -->|Final| I[AddSegment]
    H --> J[Client]
    I --> J
```

---

## Fragment Model

### SpeechFragment

Individual transcription units from the STT engine.

**Key Fields:**
- `idx`: Fragment position in buffer
- `content`: Word or punctuation text
- `start_time`: Start time (seconds)
- `end_time`: End time (seconds)
- `speaker`: Speaker ID (if diarization enabled)
- `is_final`: Finalized by STT engine
- `is_eos`: End of sentence marker
- `is_disfluency`: Disfluent speech (e.g., "um", "uh")
- `is_punctuation`: Punctuation mark
- `confidence`: STT confidence (0-1)

**Example:**
```python
SpeechFragment(
    idx=1,
    content="Welcome",
    start_time=0.24,
    end_time=0.92,
    speaker="S1",
    is_final=True,
    confidence=1.0
)
```

---

## Fragment Accumulation

### Buffer Management

Fragments accumulate in a session buffer:

```mermaid
sequenceDiagram
    participant STT as STT Engine
    participant SDK as Voice SDK
    participant Buffer as Fragment Buffer

    STT->>SDK: AddPartialTranscript (word: "Welcome")
    SDK->>Buffer: Add Fragment (is_final=False)

    STT->>SDK: AddTranscript (word: "Welcome")
    SDK->>Buffer: Update Fragment (is_final=True)

    STT->>SDK: AddPartialTranscript (word: "to")
    SDK->>Buffer: Add Fragment (is_final=False)

    STT->>SDK: AddTranscript (word: "to")
    SDK->>Buffer: Update Fragment (is_final=True)
```

### Fragment States

1. **Partial**: Word recognized but may change
2. **Final**: Word finalized, won't change
3. **EOS**: End of sentence punctuation added

---

## Segment Creation

### Grouping Logic

Fragments are grouped into segments based on:
- **Speaker changes**: New speaker = new segment
- **Active/passive status**: Focus speakers vs. others
- **Finalization state**: Partial vs. final content

```mermaid
flowchart LR
    A[Fragments] --> B{Same Speaker?}
    B -->|Yes| C{Same Active State?}
    B -->|No| D[New Segment]
    C -->|Yes| E[Same Segment]
    C -->|No| D
```

### SpeakerSegment Structure

**Fields:**
- `speaker_id`: Speaker identifier
- `is_active`: Speaker is focused
- `text`: Combined text from fragments
- `fragments`: Underlying fragment list
- `annotation`: Processing flags
- `metadata`: Timing information

**Example:**
```python
SpeakerSegment(
    speaker_id="S1",
    is_active=True,
    text="Welcome to Speechmatics",
    fragments=[...],
    annotation=["has_partial", "has_final", "starts_with_final"],
    metadata={
        "start_time": 0.24,
        "end_time": 1.28,
        "processing_time": 0.36
    }
)
```

---

## Segment Emission Modes

Controlled by `speech_segment_config.emit_mode`:

### ON_SPEAKER_ENDED (Default)

Emit finalized segment when speaker stops speaking.

```mermaid
sequenceDiagram
    participant Client
    participant SDK

    Note over SDK: Speaker S1 starts
    SDK->>Client: SpeakerStarted
    SDK->>Client: AddPartialSegment (S1: "Hello")
    SDK->>Client: AddPartialSegment (S1: "Hello there")
    Note over SDK: Speaker S1 stops
    SDK->>Client: SpeakerEnded
    SDK->>Client: AddSegment (S1: "Hello there.")
```

**Use Case:** General transcription, capturing speaker changes

---

### ON_FINALIZED_SENTENCE

Emit segment when sentence completes (EOS detected).

```mermaid
sequenceDiagram
    participant Client
    participant SDK

    SDK->>Client: AddPartialSegment ("Hello")
    SDK->>Client: AddPartialSegment ("Hello there")
    Note over SDK: EOS detected (".")
    SDK->>Client: AddSegment ("Hello there.")
    SDK->>Client: AddPartialSegment ("How are")
    SDK->>Client: AddPartialSegment ("How are you")
    Note over SDK: EOS detected ("?")
    SDK->>Client: AddSegment ("How are you?")
```

**Use Case:** Note-taking, sentence-by-sentence output

---

### ON_END_OF_TURN

Emit all segments only when turn completes.

```mermaid
sequenceDiagram
    participant Client
    participant SDK

    SDK->>Client: StartOfTurn
    SDK->>Client: AddPartialSegment ("Hello there")
    SDK->>Client: AddPartialSegment ("Hello there. How are")
    SDK->>Client: AddPartialSegment ("Hello there. How are you")
    Note over SDK: Turn ends
    SDK->>Client: AddSegment ("Hello there. How are you?")
    SDK->>Client: EndOfTurn
```

**Use Case:** Conversational systems, complete turn processing

---

## Transcription Update Presets

Controls when partial segments are emitted (`transcription_update_preset`):

### COMPLETE (Default)

Emit when text content changes (punctuation counts).

```
"Hello"         � Emit
"Hello there"   � Emit (text changed)
"Hello there."  � Emit (punctuation added)
```

### COMPLETE_PLUS_TIMING

Emit when text or timing changes.

```
"Hello" [0.0-0.5]   � Emit
"Hello" [0.0-0.6]   � Emit (timing changed)
"Hello there"       � Emit (text changed)
```

### WORDS

Emit when word content changes (ignore punctuation).

```
"Hello"         � Emit
"Hello there"   � Emit (word added)
"Hello there."  � Skip (only punctuation)
```

### WORDS_PLUS_TIMING

Emit when words or timing change.

```
"Hello" [0.0-0.5]   � Emit
"Hello" [0.0-0.6]   � Emit (timing changed)
"Hello there"       � Emit (word added)
"Hello there."      � Skip (only punctuation)
```

---

## Annotation System

Segments are annotated with processing flags:

### Content Annotations

- `has_partial`: Contains partial words
- `has_final`: Contains finalized words
- `starts_with_final`: First word is final
- `ends_with_final`: Last word is final
- `no_text`: Empty segment

### Punctuation Annotations

- `ends_with_eos`: Ends with sentence terminator (`.`, `?`, `!`)
- `ends_with_punctuation`: Ends with any punctuation
- `only_punctuation`: Only contains punctuation

### Speech Characteristics

- `has_disfluency`: Contains disfluent speech
- `starts_with_disfluency`: Begins with disfluency
- `ends_with_disfluency`: Ends with disfluency
- `high_disfluency_count`: Multiple disfluencies

### Speaker Annotations

- `slow_speaker`: Speaking slowly
- `very_slow_speaker`: Speaking very slowly
- `fast_speaker`: Speaking quickly
- `multiple_speakers`: Multiple speakers in segment
- `only_active_speakers`: Only focused speakers
- `contains_inactive_speakers`: Includes passive speakers

### Update Annotations

- `new`: New segment
- `updated_full`: Full text changed
- `updated_finals`: Final words changed
- `updated_partials`: Partial words changed
- `updated_word_timings`: Word timing changed
- `finalized`: Segment finalized

---

## Segment Lifecycle Example

Complete lifecycle for "Welcome to Speechmatics.":

```mermaid
sequenceDiagram
    participant STT as STT Engine
    participant SDK as Voice SDK
    participant Client

    Note over STT: Speaker detected
    SDK->>Client: SpeakerStarted (S1, 0.24s)

    STT->>SDK: Partial "Welcome"
    SDK->>Client: AddPartialSegment<br/>text="Welcome"<br/>annotation=["has_partial"]

    STT->>SDK: Final "Welcome", Partial "to"
    SDK->>Client: AddPartialSegment<br/>text="Welcome to"<br/>annotation=["has_partial", "has_final", "starts_with_final"]

    STT->>SDK: Final "to", Partial "Speechmatics"
    SDK->>Client: AddPartialSegment<br/>text="Welcome to Speechmatics"<br/>annotation=["has_partial", "has_final", "starts_with_final"]

    STT->>SDK: Final "Speechmatics", EOS "."
    Note over SDK: Speaker stopped
    SDK->>Client: SpeakerEnded (S1, 2.0s)
    SDK->>Client: AddSegment<br/>text="Welcome to Speechmatics."<br/>annotation=["has_final", "starts_with_final",<br/>"ends_with_final", "ends_with_eos",<br/>"ends_with_punctuation"]
```

---

## Speaker Focus Impact

How `speaker_config` affects segment emission:

### Focus Mode: RETAIN

```mermaid
flowchart TD
    A[Fragments: S1, S2, S1] --> B{Group by Speaker}
    B --> C[Segment: S1<br/>is_active=true]
    B --> D[Segment: S2<br/>is_active=false]
    B --> E[Segment: S1<br/>is_active=true]

    C --> F{Emit Mode}
    D --> F
    E --> F

    F -->|Partial| G[Emit All Segments]
    F -->|Final| H{is_active?}
    H -->|True| I[Emit S1 segments]
    H -->|False| J[Hold S2 segment]
```

### Focus Mode: IGNORE

```mermaid
flowchart TD
    A[Fragments: S1, S2, S1] --> B{Filter by Focus}
    B -->|Focus: S1| C[Keep S1 fragments]
    B -->|Not Focus: S2| D[Discard S2 fragments]
    C --> E[Create S1 Segments Only]
    E --> F[Emit to Client]
```

---

## Configuration Impact

### Speech Segment Config

```python
# Emit on sentence boundaries
config = VoiceAgentConfig(
    speech_segment_config=SpeechSegmentConfig(
        emit_mode="on_finalized_sentence",
        add_trailing_eos=True  # Add "." if missing
    )
)
```

### Transcription Update Preset

```python
# Emit on text changes only
config = VoiceAgentConfig(
    transcription_update_preset="complete"
)

# Emit on text or timing changes
config = VoiceAgentConfig(
    transcription_update_preset="complete_plus_timing"
)
```

---

## Performance Considerations

### Partial Segment Frequency

High-frequency partials increase network traffic:

```
complete:              ~5-10 updates/second
complete_plus_timing:  ~10-20 updates/second
words:                 ~2-5 updates/second
```

**Recommendation:** Use `complete` for most applications.

### Fragment Buffer Size

Buffer grows with session duration. Segments reference fragments, so memory usage scales with transcription length.

**Mitigation:** Process and discard segments after use rather than accumulating.

---

## Client Implementation

### Basic Handler

```python
@client.on(AgentServerMessageType.ADD_PARTIAL_SEGMENT)
def on_partial(message):
    for segment in message['segments']:
        if segment['is_active']:
            print(f"[Partial] {segment['speaker_id']}: {segment['text']}")

@client.on(AgentServerMessageType.ADD_SEGMENT)
def on_final(message):
    for segment in message['segments']:
        if segment['is_active']:
            print(f"[Final] {segment['speaker_id']}: {segment['text']}")
```

### With Annotations

```python
@client.on(AgentServerMessageType.ADD_SEGMENT)
def on_final(message):
    for segment in message['segments']:
        annotations = segment.get('annotation', [])

        if 'ends_with_eos' in annotations:
            # Sentence completed
            save_sentence(segment['text'])

        if 'slow_speaker' in annotations:
            # Adjust UI for slow speaker
            adjust_timeout(multiplier=2.0)
```

---

## Timing Reference

All segment times are relative to session start:

```python
segment = {
    'metadata': {
        'start_time': 3.52,      # Segment started 3.52s into session
        'end_time': 6.32,        # Segment ended 6.32s into session
        'processing_time': 0.36  # Took 0.36s to process
    }
}
```

**Duration:** `end_time - start_time = 2.8 seconds`

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[CONFIG](CONFIG.md)**: Configuration reference
- **[MESSAGES](MESSAGES.md)**: Server message reference
- **[END_OF_UTTERANCE](END_OF_UTTERANCE.md)**: Utterance detection
- **[END_OF_TURN](END_OF_TURN.md)**: Turn detection
- **[SPEAKERS](SPEAKERS.md)**: Speaker diarization
