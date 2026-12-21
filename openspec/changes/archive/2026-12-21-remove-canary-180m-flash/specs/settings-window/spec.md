# Spec Delta

## ADDED Requirements

### Requirement: Task and language settings
The dictation section SHALL let the user set the task (Translate or Transcribe), the source language and, for Translate, the target language. Language pickers SHALL show language names and SHALL offer only languages the selected model supports. For Translate, the target options SHALL be English when the source is not English, and the model's non-English languages when the source is English. For Transcribe, the target picker SHALL be hidden.

#### Scenario: Translate from German
- **WHEN** the task is Translate and the source language is German
- **THEN** the target language picker offers only English

#### Scenario: Languages of the selected model
- **WHEN** the selected model is `canary-1b-v2-q8_0`
- **THEN** the source language picker offers exactly the 25 languages of that model

### Requirement: Language validation in the settings window
If the current language settings are not supported by the model selected in the window, whether a different model was chosen or the settings file names an unsupported language, the settings window SHALL show a validation error on the language setting until a supported language is chosen.

#### Scenario: Unsupported source language in the settings file
- **WHEN** the settings file names the source language `ja`, which no catalog model supports, and the user opens the settings window
- **THEN** the source language shows a validation error
- **AND** **Save** is disabled

## MODIFIED Requirements

### Requirement: Settings changed elsewhere
While the settings window is open, settings saved elsewhere, such as the model chosen in the setup window, SHALL be shown in every field the user has not edited. Saving SHALL NOT overwrite such a setting with the value the window showed before.

#### Scenario: Setup window selects a model while the settings window is open
- **WHEN** the settings window is open, the user has changed only the hotkey, and the setup window saves `canary-1b-v2-q4_k_m` as the selected model
- **THEN** the settings window shows `canary-1b-v2-q4_k_m` as the active model
- **AND** after the user chooses **Save**, the selected model is still `canary-1b-v2-q4_k_m`

### Requirement: Model settings
The model section SHALL list all catalog models with name, download size, supported languages, installed state and license attribution, and SHALL mark the active model. An installed model SHALL be selectable as the active model; a model that is not installed SHALL NOT be selectable. A model that is not installed SHALL offer **Download** with progress and cancellation. An installed model that is neither the saved active model nor the model selected in the window SHALL offer **Delete**, which asks for confirmation. **Delete** SHALL NOT be available while the engine status is `Loading`. **Download** and **Delete** SHALL take effect immediately: they SHALL NOT need **Save**, and **Close** SHALL NOT undo them. When a download is rejected because the model is already downloading, or a delete fails, the model section SHALL say so.

#### Scenario: Download a second model
- **WHEN** the user chooses **Download** for `canary-1b-v2-q4_k_m`
- **THEN** download progress is shown in the model list
- **AND** when complete, the model is shown as installed and becomes selectable

#### Scenario: Delete an inactive model
- **WHEN** the user chooses **Delete** for an installed model that is not active and confirms
- **THEN** the model file is removed
- **AND** the model is shown as not installed

#### Scenario: Delete is not undone by Close
- **WHEN** the user deletes an installed model that is not active and then chooses **Close**
- **THEN** the model stays deleted

#### Scenario: Active model protected
- **WHEN** a model is the saved active model or the model selected in the window
- **THEN** no **Delete** action is available for it

#### Scenario: No delete while the engine loads
- **WHEN** the engine status is `Loading`
- **THEN** no **Delete** action is available for any model

#### Scenario: Model already downloading in the setup window
- **WHEN** the setup window is downloading `canary-1b-v2-q4_k_m` and the user chooses **Download** for it in the settings window
- **THEN** the settings window says that the model is already downloading
- **AND** the setup window's download continues

## REMOVED Requirements

### Requirement: Dictation settings
**Reason**: Its scenario used Canary 180M Flash, which the catalog no longer contains. The behavior is unchanged.
**Migration**: Replaced by "Task and language settings".

### Requirement: Language validation on model change
**Reason**: Its only scenario switched to Canary 180M Flash, which the catalog no longer contains. All remaining models support the same languages, so the requirement now also covers the settings file.
**Migration**: Replaced by "Language validation in the settings window".
