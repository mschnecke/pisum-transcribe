# Spec Delta

## MODIFIED Requirements

### Requirement: Error notifications
When recording or transcription fails, the application SHALL abandon the current dictation, hide the overlay, return to the ready state, and show a notification with the error's user-facing message. That includes blocked microphone access, no microphone, microphone muted, microphone not responding, microphone disconnected, language not supported by the model, and transcription failure. The message for blocked microphone access SHALL name the place to allow it: the microphone privacy settings on Windows, and *System Settings → Privacy & Security → Microphone* on macOS.

#### Scenario: Microphone access blocked
- **WHEN** Windows denies microphone access and the user presses the hotkey
- **THEN** a notification explains that microphone access is blocked and points to the microphone privacy settings
- **AND** the next hotkey press tries again

#### Scenario: Microphone access blocked on macOS
- **WHEN** the microphone permission of Pisum Transcribe is turned off in System Settings on macOS and the user presses the hotkey
- **THEN** a notification explains that microphone access is blocked and names *System Settings → Privacy & Security → Microphone*
- **AND** the orange microphone indicator doesn't turn on
- **AND** the next hotkey press tries again

#### Scenario: Language not supported
- **WHEN** the selected model is `canary-1b-v2-q8_0`, the source language is `ja`, and the user completes a recording
- **THEN** nothing is inserted
- **AND** a notification says the selected model does not support the configured language
