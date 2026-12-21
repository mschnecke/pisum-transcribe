# Spec Delta

## ADDED Requirements

### Requirement: Removed model files
At startup, the application SHALL delete the file of a model that an earlier version offered and that is no longer in the catalog, `canary-180m-flash-Q8_0.gguf`, from the models folder. It SHALL keep every other model file. If the file cannot be deleted, the application SHALL start normally and try again at the next start.

#### Scenario: Leftover file deleted
- **WHEN** the models folder contains `canary-180m-flash-Q8_0.gguf` and the application starts
- **THEN** the file is deleted
- **AND** the files of the catalog models are kept

#### Scenario: Unknown file kept
- **WHEN** the models folder contains a `.gguf` file that no version of the application has offered and the application starts
- **THEN** the file is kept

#### Scenario: Leftover file cannot be deleted
- **WHEN** `canary-180m-flash-Q8_0.gguf` is in use by another process and the application starts
- **THEN** the application starts normally
- **AND** the next start tries to delete the file again

## MODIFIED Requirements

### Requirement: Model catalog
The application SHALL provide a fixed catalog of supported speech models. Each entry SHALL define an identifier, display name, file size, SHA-256 hash, download source, supported source languages, supported translation directions, and license with attribution text. The catalog SHALL contain:

| Identifier | Model | Size | Languages |
|---|---|---|---|
| `canary-1b-v2-q8_0` | Canary 1B v2 (Q8_0) | 1,144,290,016 bytes | bg, cs, da, de, el, en, es, et, fi, fr, hr, hu, it, lt, lv, mt, nl, pl, pt, ro, ru, sk, sl, sv, uk |
| `canary-1b-v2-q4_k_m` | Canary 1B v2 (Q4_K_M) | 735,476,448 bytes | same as above |

For every catalog model, translation SHALL be supported from each non-English language into English and from English into each non-English language.

#### Scenario: Catalog lists models
- **WHEN** the setup window is shown
- **THEN** it lists the two catalog models with display name, download size and supported languages

### Requirement: Selected model setting
The application SHALL persist the selected model as `model.selectedModelId`, with default `canary-1b-v2-q8_0`. An unknown identifier in the settings file, including that of a model removed from the catalog, SHALL be treated as the default.

#### Scenario: Default selection
- **WHEN** no model has been selected before
- **THEN** the selected model is `canary-1b-v2-q8_0`

#### Scenario: Unknown model identifier
- **WHEN** the settings file names a model identifier that is not in the catalog
- **THEN** the selected model is `canary-1b-v2-q8_0`

#### Scenario: Model removed from the catalog
- **WHEN** the settings file of an earlier version names `canary-180m-flash-q8_0`
- **THEN** the selected model is `canary-1b-v2-q8_0`
- **AND** the setup window opens at the start if `canary-1b-v2-q8_0` is not installed

### Requirement: First-run setup
When the application starts and the selected model is not installed, it SHALL open a setup window. On macOS, it SHALL also open the setup window when Accessibility or the microphone permission is not granted (see `macos-permissions`). The window SHALL let the user choose a catalog model (preselected: the selected model), start the download, watch progress, cancel, and retry after an error. Starting a download SHALL save the chosen model as the selected model before any model data is received, so that the model is already selected when it becomes installed. On Windows, the window SHALL close after a successful download. On macOS, the window SHALL close once the selected model is installed and Accessibility and the microphone permission are granted, in whichever order they are completed; the optional permissions SHALL NOT keep it open.

#### Scenario: First start without a model
- **WHEN** the application starts and the selected model is not installed
- **THEN** the setup window opens with the selected model preselected

#### Scenario: User picks a smaller model
- **WHEN** the user selects `canary-1b-v2-q4_k_m` in the setup window and starts the download
- **THEN** `model.selectedModelId` is saved as `canary-1b-v2-q4_k_m`
- **AND** the setup window closes after the download succeeds

#### Scenario: User cancels after picking a model
- **WHEN** the user selects `canary-1b-v2-q4_k_m`, starts the download and cancels it
- **THEN** `model.selectedModelId` stays `canary-1b-v2-q4_k_m`
- **AND** the model is reported as not installed
- **AND** the next time the setup window opens, `canary-1b-v2-q4_k_m` is preselected

#### Scenario: Model installed but a permission missing on macOS
- **WHEN** Pisum Transcribe starts on macOS, the selected model is installed and the microphone permission is not granted
- **THEN** the setup window opens

#### Scenario: Download finishes before the permissions on macOS
- **WHEN** the download succeeds on macOS while Accessibility is not granted
- **THEN** the setup window stays open
- **AND** it closes once Accessibility is granted

#### Scenario: Optional permissions don't hold the window on macOS
- **WHEN** on macOS the selected model is installed and both required permissions are granted, and the user hasn't answered the notification permission
- **THEN** the setup window closes

### Requirement: One download per model
At most one download of a model SHALL run at a time. Starting a download of a model that is already downloading SHALL be rejected with an error saying that the model is already downloading. The running download SHALL continue unaffected.

#### Scenario: Same model started twice
- **WHEN** a download of `canary-1b-v2-q4_k_m` is running and another download of the same model is started
- **THEN** the second download is rejected with an error saying the model is already downloading
- **AND** the first download continues
- **AND** the model is reported as installed once the first download succeeds
