# Voice SDK Server Messages

**[← Back to README](README.md)**

Messages emitted from the Voice SDK to the client application. All messages contain a `message` field identifying the message type.

## Segment Messages

### AddPartialSegment

Interim transcription results that update in real-time as speech is processed.

**Fields:**

- `message`: `"AddPartialSegment"`
- `segments`: Array of segment objects
- `metadata`: Timing metadata

**Segment Object:**

- `speaker_id`: Speaker identifier (e.g., `"S1"`)
- `is_active`: Speaker is in focus (bool)
- `text`: Transcribed text
- `annotation`: Processing flags (array of strings)
- `metadata`: Segment timing
  - `start_time`: Start time in seconds
  - `end_time`: End time in seconds
  - `processing_time`: Processing latency

**Example:**

```json
{
  "message": "AddPartialSegment",
  "segments": [
    {
      "speaker_id": "S1",
      "is_active": true,
      "timestamp": "2025-10-30T11:43:50.318+00:00",
      "language": "en",
      "text": "Welcome to Speechmatics",
      "annotation": ["has_partial", "has_final", "starts_with_final"],
      "metadata": {
        "start_time": 0.24,
        "end_time": 1.28,
        "processing_time": 0.36
      }
    }
  ],
  "metadata": {
    "start_time": 0.24,
    "end_time": 1.28,
    "processing_time": 0.36
  }
}
```

---

### AddSegment

Finalized transcription results. Text is stable and will not change.

**Fields:** Same structure as `AddPartialSegment`

**Example:**

```json
{
  "message": "AddSegment",
  "segments": [
    {
      "speaker_id": "S1",
      "is_active": true,
      "timestamp": "2025-10-30T11:43:50.318+00:00",
      "language": "en",
      "text": "Welcome to Speechmatics.",
      "annotation": [
        "has_final",
        "starts_with_final",
        "ends_with_final",
        "ends_with_eos",
        "ends_with_punctuation"
      ],
      "metadata": {
        "start_time": 0.24,
        "end_time": 2.0,
        "processing_time": 0.26
      }
    }
  ],
  "metadata": {
    "start_time": 0.24,
    "end_time": 2.0,
    "processing_time": 0.26
  }
}
```

**Annotation Flags:**

- `has_partial`: Contains partial words
- `has_final`: Contains finalized words
- `starts_with_final`: Begins with finalized word
- `ends_with_final`: Ends with finalized word
- `ends_with_eos`: Ends with sentence punctuation
- `ends_with_punctuation`: Ends with any punctuation
- `has_disfluency`: Contains disfluent speech
- `starts_with_disfluency`: Begins with disfluency
- `ends_with_disfluency`: Ends with disfluency
- `slow_speaker`: Speaker speaking slowly
- `very_slow_speaker`: Speaker speaking very slowly
- `fast_speaker`: Speaker speaking quickly
- `multiple_speakers`: Multiple speakers in segment

---

## Voice Activity Detection

### SpeakerStarted

Speech detected from a speaker.

**Fields:**

- `message`: `"SpeakerStarted"`
- `is_active`: `true`
- `speaker_id`: Speaker identifier
- `time`: Start time in seconds

**Example:**

```json
{
  "message": "SpeakerStarted",
  "is_active": true,
  "speaker_id": "S1",
  "time": 0.24
}
```

---

### SpeakerEnded

Speaker stopped speaking.

**Fields:**

- `message`: `"SpeakerEnded"`
- `is_active`: `false`
- `speaker_id`: Speaker identifier
- `time`: End time in seconds

**Example:**

```json
{
  "message": "SpeakerEnded",
  "is_active": false,
  "speaker_id": "S1",
  "time": 2.0
}
```

---

## Turn Management

### StartOfTurn

Turn began. A turn encompasses one or more utterances from active speakers.

**Fields:**

- `message`: `"StartOfTurn"`
- `turn_id`: Turn identifier (increments per session)
- `metadata`: Timing
  - `start_time`: Turn start in seconds

**Example:**

```json
{
  "message": "StartOfTurn",
  "turn_id": 0,
  "metadata": {
    "start_time": 0.24
  }
}
```

---

### EndOfTurnPrediction

Predicted turn end timing. Emitted when silence suggests turn completion.

**Fields:**

- `message`: `"EndOfTurnPrediction"`
- `turn_id`: Turn identifier
- `metadata`:
  - `ttl`: Time remaining until turn end (seconds)
  - `reasons`: Prediction factors (array of strings)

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

- `ends_with_eos__ends_with_final`: Sentence ending
- `slow_speaker`: Adjusted for slow speech rate
- `very_slow_speaker`: Adjusted for very slow speech
- `ends_with_disfluency`: Speaker hesitated
- `smart_turn_true`: ML model predicts turn end
- `smart_turn_false`: ML model predicts continuation

---

### EndOfTurnReset

Prediction cancelled. Speaker continued after predicted end.

**Fields:**

- `message`: `"EndOfTurnReset"`
- `turn_id`: Turn identifier
- `metadata`:
  - `time`: Reset time in seconds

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

Turn completed. No more speech detected after silence threshold.

**Fields:**

- `message`: `"EndOfTurn"`
- `turn_id`: Turn identifier
- `metadata`:
  - `start_time`: Turn start in seconds
  - `end_time`: Turn end in seconds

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

---

## Metrics

### SessionMetrics

Session statistics. Emitted periodically (default: every 5 seconds).

**Fields:**

- `message`: `"SessionMetrics"`
- `total_time`: Elapsed time (seconds)
- `total_time_str`: Formatted duration (`HH:MM:SS`)
- `total_bytes`: Audio bytes processed
- `processing_time`: Latest processing latency (seconds)

**Example:**

```json
{
  "message": "SessionMetrics",
  "total_time": 5.0,
  "total_time_str": "00:00:05",
  "total_bytes": 160640,
  "processing_time": 0.44
}
```

---

### SpeakerMetrics

Per-speaker statistics. Emitted after speaker activity changes.

**Fields:**

- `message`: `"SpeakerMetrics"`
- `speakers`: Array of speaker objects
  - `speaker_id`: Speaker identifier
  - `word_count`: Words spoken
  - `last_heard`: Last speech time (seconds)

**Example:**

```json
{
  "message": "SpeakerMetrics",
  "speakers": [
    {
      "speaker_id": "S1",
      "word_count": 3,
      "last_heard": 2.0
    }
  ]
}
```

## Message Flow

Typical message sequence for a simple utterance:

```
1. RecognitionStarted
2. StartOfTurn (turn_id: 0)
3. SpeakerStarted (speaker: S1, time: 0.24)
4. AddPartialSegment (text: "Welcome")
5. AddPartialSegment (text: "Welcome to")
6. AddPartialSegment (text: "Welcome to Speechmatics")
7. SpeakerEnded (speaker: S1, time: 2.0)
8. AddSegment (text: "Welcome to Speechmatics.")
9. SpeakerMetrics (S1: 3 words)
10. EndOfTurnPrediction (ttl: 0.56)
11. EndOfTurn (turn_id: 0)
```

---

## Event Handling

Register handlers for specific message types:

```python
from speechmatics.voice import AgentServerMessageType

@client.on(AgentServerMessageType.ADD_PARTIAL_SEGMENT)
def handle_partial(message):
    for segment in message['segments']:
        print(f"Partial: {segment['text']}")

@client.on(AgentServerMessageType.ADD_SEGMENT)
def handle_final(message):
    for segment in message['segments']:
        print(f"Final: {segment['text']}")

@client.on(AgentServerMessageType.END_OF_TURN)
def handle_turn_end(message):
    print(f"Turn {message['turn_id']} completed")
```

---

## Timing Reference

All time values are in seconds, relative to session start (`RecognitionStarted`).

- `start_time`: When speech/segment began
- `end_time`: When speech/segment ended
- `processing_time`: Latency from audio receipt to message emission
- `ttl`: Time remaining until predicted event

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[CONFIG](CONFIG.md)**: Configuration reference
- **[SEGMENTS](SEGMENTS.md)**: Segment processing
- **[END_OF_UTTERANCE](END_OF_UTTERANCE.md)**: Utterance detection
- **[END_OF_TURN](END_OF_TURN.md)**: Turn detection
- **[SPEAKERS](SPEAKERS.md)**: Speaker diarization
