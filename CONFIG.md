# Voice SDK Configuration

**[← Back to README](README.md)**

Configuration options for `VoiceAgentConfig`. All parameters are optional with sensible defaults.

## Basic Configuration

### Service Parameters

**`operating_point`** (string, default: `"enhanced"`)

- Accuracy vs. latency tradeoff
- Options: `"standard"`, `"enhanced"`
- Use `"enhanced"` for best accuracy

**`language`** (string, default: `"en"`)

- Language code (e.g., `"en"`, `"es"`, `"fr"`)

**`output_locale`** (string, optional)

- Output locale for transcription (e.g., `"en-GB"`, `"en-US"`)
- Defaults to engine selection

**`domain`** (string, optional)

- Custom domain for specialized transcription
- Most users should omit this

---

## Transcription Timing

### Max Delay

**`max_delay`** (float, default: `0.7`)

- Maximum transcription delay in seconds
- Forces STT engine to emit results faster
- Lower values reduce latency but may impact accuracy
- Range: `0.5` - `2.0`

**Example:**

```python
config = VoiceAgentConfig(
    max_delay=0.5  # Low latency
)
```

---

### End of Utterance Detection

**`end_of_utterance_mode`** (string, default: `"fixed"`)

Controls how utterance boundaries are detected:

- `"fixed"`: Fixed silence threshold
- `"adaptive"`: Adjusts for speech characteristics
- `"smart_turn"`: ML-based detection (requires `speechmatics-voice[smart]`)
- `"external"`: Manual control via `finalize()`

**`end_of_utterance_silence_trigger`** (float, default: `0.2`)

- Silence duration to trigger utterance end (seconds)
- Must be less than `max_delay`

**`end_of_utterance_max_delay`** (float, default: `10.0`)

- Maximum utterance delay (seconds)
- Fallback for very long silence periods

**Example:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,
    max_delay=0.7
)
```

---

## Custom Vocabulary

**`additional_vocab`** (list, default: `[]`)

Boost accuracy for domain-specific terms, brand names, or technical jargon.

**Structure:**

```python
AdditionalVocabEntry(
    content="word",           # The term to recognize
    sounds_like=["phonetic"]  # Optional phonetic variations
)
```

**Example:**

```python
config = VoiceAgentConfig(
    additional_vocab=[
        AdditionalVocabEntry(
            content="Speechmatics",
            sounds_like=["speech matics", "speech mattics"]
        ),
        AdditionalVocabEntry(content="API"),
        AdditionalVocabEntry(
            content="Kubernetes",
            sounds_like=["koo ber net ease", "k eight s"]
        )
    ]
)
```

---

## Speaker Diarization

**`enable_diarization`** (bool, default: `false`)

- Enable speaker identification
- Assigns speaker IDs (e.g., `S1`, `S2`) to transcribed words

**`speaker_sensitivity`** (float, default: `0.5`)

- Diarization sensitivity
- Higher values help distinguish similar voices
- Range: `0.0` - `1.0`

**`max_speakers`** (int, optional)

- Force specific speaker count
- Only use when exact count is known
- Omit for automatic detection

**`prefer_current_speaker`** (bool, default: `false`)

- Weight consecutive words toward same speaker
- Reduces speaker switching for brief pauses

**Example:**

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_sensitivity=0.7,
    max_speakers=2
)
```

---

## Speaker Focus & Filtering

**`speaker_config`** (object)

Control which speakers to process and emit.

**Fields:**

- `focus_speakers`: List of speaker IDs to focus on (e.g., `["S1", "S2"]`)
- `ignore_speakers`: List of speaker IDs to exclude (e.g., `["__ASSISTANT__"]`)
- `focus_mode`: How to handle non-focus speakers
  - `"retain"`: Process but mark as passive
  - `"ignore"`: Exclude completely

**Example:**

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1"],
        ignore_speakers=["__ASSISTANT__"],
        focus_mode="retain"
    )
)
```

**Notes:**

- Speaker IDs starting/ending with `__` are ignored by default
- Focus speakers emit finalized segments; others emit as passive
- Can be updated during session via `client.update_diarization_config()`

---

## Known Speakers

**`known_speakers`** (list, default: `[]`)

Use speaker identifiers from previous sessions to recognize speakers across sessions.

**Structure:**

```python
SpeakerIdentifier(
    label="Name",
    speaker_identifiers=["encrypted_id_from_previous_session"]
)
```

**Example:**

```python
config = VoiceAgentConfig(
    enable_diarization=True,
    known_speakers=[
        SpeakerIdentifier(
            label="Alice",
            speaker_identifiers=["abc123xyz..."]
        ),
        SpeakerIdentifier(
            label="Bob",
            speaker_identifiers=["def456uvw..."]
        )
    ]
)
```

**Notes:**

- Speaker identifiers are account-specific encrypted values
- Obtain from `SpeakersResult` messages after enrolling speakers
- Requires 20+ words of speech for reliable identification

---

## Segment Emission

**`speech_segment_config`** (object)

Control when finalized segments are emitted.

**Fields:**

- `emit_mode`: When to emit finalized segments
  - `"on_speaker_ended"`: When speaker stops (default)
  - `"on_finalized_sentence"`: When sentence completes
  - `"on_end_of_turn"`: When turn completes
- `add_trailing_eos`: Add period if missing (bool, default: `false`)

**Example:**

```python
config = VoiceAgentConfig(
    speech_segment_config=SpeechSegmentConfig(
        emit_mode="on_finalized_sentence",
        add_trailing_eos=True
    )
)
```

---

## Turn Management

### End of Turn Configuration

**`end_of_turn_config`** (object)

Fine-tune turn end timing based on speech characteristics.

**Fields:**

- `base_multiplier` (float, default: `1.75`): Base delay multiplier
- `min_end_of_turn_delay` (float, default: `0.025`): Minimum delay (seconds)
- `end_of_turn_adjustment_factor` (float, default: `1.0`): Global adjustment factor
- `penalties`: List of penalty items for specific conditions

**Penalty Structure:**

```python
EndOfTurnPenaltyItem(
    penalty=2.0,                          # Multiplier to apply
    annotation=["slow_speaker"],          # Conditions to match
    is_not=False                          # Apply when condition NOT present
)
```

**Default Penalties:**

```json
[
  { "penalty": 3.0, "annotation": ["very_slow_speaker"] },
  { "penalty": 2.0, "annotation": ["slow_speaker"] },
  { "penalty": 2.5, "annotation": ["ends_with_disfluency"] },
  { "penalty": 0.25, "annotation": ["has_disfluency"] },
  { "penalty": 1.0, "annotation": ["ends_with_eos"], "is_not": true },
  { "penalty": -0.1, "annotation": ["ends_with_eos", "ends_with_final"] }
]
```

**Example:**

```python
config = VoiceAgentConfig(
    end_of_turn_config=EndOfTurnConfig(
        base_multiplier=2.0,
        penalties=[
            EndOfTurnPenaltyItem(
                penalty=3.0,
                annotation=[AnnotationFlags.SLOW_SPEAKER]
            )
        ]
    )
)
```

---

### Smart Turn Configuration

**`smart_turn_config`** (object)

Configuration for ML-based turn detection (`end_of_utterance_mode="smart_turn"`).

**Fields:**

- `audio_buffer_length` (float, default: `0.0`): Audio buffer for ML model (seconds)
- `smart_turn_threshold` (float, default: `0.5`): Confidence threshold (0-1)
- `slice_margin` (float, default: `0.05`): Audio buffer margin (seconds)
- `positive_penalty` (float, default: `-1.0`): Penalty when ML predicts turn end
- `negative_penalty` (float, default: `2.5`): Penalty when ML predicts continuation

**Example:**

```python
config = VoiceAgentConfig(
    end_of_utterance_mode="smart_turn",
    smart_turn_config=SmartTurnConfig(
        audio_buffer_length=10.0,
        smart_turn_threshold=0.6
    )
)
```

**Note:** Requires `pip install speechmatics-voice[smart]`

---

## Audio Configuration

**`sample_rate`** (int, default: `16000`)

- Audio sample rate (Hz)
- Supported: `8000`, `16000`

**`audio_encoding`** (string, default: `"pcm_s16le"`)

- Audio format
- Options: `"pcm_s16le"`, `"pcm_f32le"`, `"mulaw"`

**Example:**

```python
config = VoiceAgentConfig(
    sample_rate=16000,
    audio_encoding="pcm_s16le"
)
```

---

## Advanced Options

### Transcription Update Preset

**`transcription_update_preset`** (string, default: `"complete"`)

Control partial segment update frequency:

- `"complete"`: Text changes only
- `"complete_plus_timing"`: Text or timing changes
- `"words"`: Word changes (no punctuation)
- `"words_plus_timing"`: Word or timing changes
- `"timing"`: Timing changes only (not recommended)

**Example:**

```python
config = VoiceAgentConfig(
    transcription_update_preset="complete_plus_timing"
)
```

---

### Debugging

**`include_results`** (bool, default: `false`)

- Include raw word results in segment messages
- Useful for debugging
- Increases message size

**`enable_preview_features`** (bool, default: `false`)

- Enable experimental features
- Requires preview endpoint access

---

### Engine Control (Internal)

**`advanced_engine_control`** (object, optional)

Direct STT engine configuration. Internal use only.

**Example:**

```json
{
  "skip_spec_validation": true,
  "engine_config": {
    "chunk-length-rt": 2560
  }
}
```

---

## Configuration Presets

Use presets for common scenarios:

```python
from speechmatics.voice import VoiceAgentConfigPreset

# Low latency
config = VoiceAgentConfigPreset.LOW_LATENCY()

# Conversational (adaptive)
config = VoiceAgentConfigPreset.CONVERSATION_ADAPTIVE()

# Smart turn detection
config = VoiceAgentConfigPreset.CONVERSATION_SMART_TURN()

# Note-taking / scribe
config = VoiceAgentConfigPreset.SCRIBE()
```

### Customizing Presets

Override preset values:

```python
config = VoiceAgentConfigPreset.LOW_LATENCY(
    VoiceAgentConfig(
        language="es",
        additional_vocab=[
            AdditionalVocabEntry(content="Speechmatics")
        ]
    )
)
```

---

## Complete Example

```python
from speechmatics.voice import (
    VoiceAgentConfig,
    AdditionalVocabEntry,
    SpeakerFocusConfig,
    SpeakerFocusMode,
    SpeechSegmentConfig,
    SpeechSegmentEmitMode,
    EndOfUtteranceMode
)

config = VoiceAgentConfig(
    # Service
    operating_point="enhanced",
    language="en",

    # Timing
    max_delay=0.7,
    end_of_utterance_mode="adaptive",
    end_of_utterance_silence_trigger=0.5,

    # Vocabulary
    additional_vocab=[
        AdditionalVocabEntry(
            content="Speechmatics",
            sounds_like=["speech matics"]
        )
    ],

    # Diarization
    enable_diarization=True,
    speaker_sensitivity=0.7,
    speaker_config=SpeakerFocusConfig(
        focus_speakers=["S1"],
        focus_mode="retain"
    ),

    # Segments
    speech_segment_config=SpeechSegmentConfig(
        emit_mode="on_finalized_sentence"
    ),

    # Audio
    sample_rate=16000,
    audio_encoding="pcm_s16le"
)
```

---

## JSON Configuration

Complete configuration as JSON:

```json
{
  "operating_point": "enhanced",
  "language": "en",
  "max_delay": 0.7,
  "end_of_utterance_silence_trigger": 0.5,
  "end_of_utterance_max_delay": 10.0,
  "end_of_utterance_mode": "adaptive",
  "additional_vocab": [
    {
      "content": "Speechmatics",
      "sounds_like": ["speech matics"]
    }
  ],
  "enable_diarization": true,
  "speaker_sensitivity": 0.5,
  "speaker_config": {
    "focus_speakers": [],
    "ignore_speakers": [],
    "focus_mode": "retain"
  },
  "speech_segment_config": {
    "add_trailing_eos": false,
    "emit_mode": "on_speaker_ended"
  },
  "end_of_turn_config": {
    "base_multiplier": 1.75,
    "min_end_of_turn_delay": 0.025,
    "end_of_turn_adjustment_factor": 1.0,
    "penalties": [
      { "penalty": 3.0, "annotation": ["very_slow_speaker"], "is_not": false },
      { "penalty": 2.0, "annotation": ["slow_speaker"], "is_not": false },
      {
        "penalty": 2.5,
        "annotation": ["ends_with_disfluency"],
        "is_not": false
      },
      { "penalty": 0.25, "annotation": ["has_disfluency"], "is_not": false },
      { "penalty": 1.0, "annotation": ["ends_with_eos"], "is_not": true },
      {
        "penalty": -0.1,
        "annotation": ["ends_with_eos", "ends_with_final"],
        "is_not": false
      }
    ]
  },
  "smart_turn_config": {
    "audio_buffer_length": 0.0,
    "smart_turn_threshold": 0.5,
    "slice_margin": 0.05,
    "positive_penalty": -1.0,
    "negative_penalty": 2.5
  },
  "sample_rate": 16000,
  "audio_encoding": "pcm_s16le"
}
```

---

## Related Documentation

- **[README](README.md)**: Overview and quick start
- **[MESSAGES](MESSAGES.md)**: Server message reference
- **[SEGMENTS](SEGMENTS.md)**: Segment processing
- **[END_OF_UTTERANCE](END_OF_UTTERANCE.md)**: Utterance detection
- **[END_OF_TURN](END_OF_TURN.md)**: Turn detection
- **[SPEAKERS](SPEAKERS.md)**: Speaker diarization
