# Spec Delta

## ADDED Requirements

### Requirement: Languages accepted for a transcription request
A transcription request SHALL be rejected with a "language not supported" error before any audio is processed when:
- the source language is not supported by the selected model, or
- the task is `translate` and the target language is not supported by the model, the two languages are equal, or neither of them is `en`.

For the `transcribe` task, the output language SHALL be the source language, and the target language setting SHALL be ignored.

#### Scenario: German to English translation
- **WHEN** the selected model is `canary-1b-v2-q8_0`, the task is `translate`, the source is `de` and the target is `en`
- **THEN** the request is accepted

#### Scenario: Source language not supported by the model
- **WHEN** the selected model is `canary-1b-v2-q8_0` and the source language is `ja`
- **THEN** the request is rejected with a "language not supported" error

#### Scenario: Translation between two non-English languages
- **WHEN** the task is `translate`, the source is `de` and the target is `fr`
- **THEN** the request is rejected with a "language not supported" error

#### Scenario: Transcription ignores the target language
- **WHEN** the task is `transcribe`, the source is `de` and the target is `en`
- **THEN** the request is accepted
- **AND** the result text is German, not translated into English

## REMOVED Requirements

### Requirement: Language validation against the model
**Reason**: Its scenario used Canary 180M Flash, which the catalog no longer contains. The behavior is unchanged.
**Migration**: Replaced by "Languages accepted for a transcription request".
