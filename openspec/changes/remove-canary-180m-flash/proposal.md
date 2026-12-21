# Proposal

## Why

The smallest catalog model, Canary 180M Flash (Q8_0), silently drops words. In a comparison of the three catalog models on 2026-12-21, it left out the time in "auf fünfzehn Uhr dreißig" and the date in "am dritten März", put a space before every German punctuation mark, and returned nothing for one 16 s English clip translated to German. Both 1B models kept the times and dates. A missing time or date is easy to overlook in dictated text, so the app shouldn't offer this model.

`design.md` records the measurements and their limits.

## What Changes

- **BREAKING: the catalog no longer contains `canary-180m-flash-q8_0`.** Canary 1B v2 remains as Q8_0, the default, and as Q4_K_M. The smallest download grows from 208 MB to 701 MB.
- **Users who had selected it fall back to the default model,** as for any unknown identifier. If the default isn't installed, the setup window opens at the start, and they can't dictate until they have downloaded a model. The release notes say so.
- **The app deletes the leftover model file** `canary-180m-flash-Q8_0.gguf` from the models folder at startup, because no window lists it anymore.
- **The language checks stay.** Both remaining models support the same 25 languages, so an unsupported language can now only come from an edited `settings.json`. The spec scenarios use that case.

## Capabilities

### New Capabilities
<!-- none -->

### Modified Capabilities
- `model-management`: the catalog has two models, a removed model's identifier falls back to the default, and a removed model's file is deleted at startup.
- `settings-window`: the scenarios no longer use the 180M model, and the language validation covers an unsupported language from the settings file.
- `transcription`: the scenario for an unsupported source language uses a language that no catalog model supports.
- `dictation`: the same for the notification scenario.

## Impact

- **Code:** `SpeechModels/ModelCatalog.cs` (the entry and its constants) and `SpeechModels/ModelStore.cs` (the cleanup at startup).
- **Tests:** about ten test classes use the 180M model as their second model or for its four languages.
- **Settings:** no format change. The old identifier stays in `settings.json` until the next save that changes the model.
- **Docs:** the model table in `README.md` and the sandbox check in `packaging/README.md`. `docs/idea.md` and the archived changes stay as history.
