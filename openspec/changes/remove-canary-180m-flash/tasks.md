# Tasks

`dotnet build Pisum.Transcribe.slnx` and `dotnet test Pisum.Transcribe.slnx` must pass after every group.

## 1. Remove the model from the catalog

- [x] 1.1 Move the tests that only need a second catalog model from `canary-180m-flash-q8_0` to `canary-1b-v2-q4_k_m`: `TranscriberHostedServiceTests` (its `OtherModel` is already Q4_K_M, so it takes the default model instead), `SettingsApplierTests`, `ModelSectionViewModelTests`, `SettingsViewModelTests`, `ModelSetupViewModelTests`, `ModelStoreTests`, `ModelStoreDownloadTests` and `JsonSettingsStoreTests`. Verify: these classes pass while the catalog still has three models, except the tests that task 1.2 rewrites.
- [x] 1.2 Rewrite the tests that need the four languages of the 180M model (design D4):
  - `TranscriptionOptionsValidatorTests`: the source and target `ja` on `canary-1b-v2-q8_0` are rejected, and `ja` as the target of a transcription is ignored
  - `LanguageOptionsTests`: a `SpeechModel` built in the test with `de`, `en`, `es` and `fr` offers exactly these sources
  - `SettingsViewModelTests`: with `ja` as the saved source language, the window shows the source error and disables **Save** after another edit; choosing a supported language clears the error and enables **Save**

  Also change the message text in `DictationControllerTests` that names the 180M model. Verify: these classes pass.
- [x] 1.3 Delete the entry and its constants from `ModelCatalog` (design D1). In `ModelCatalogTests`, expect the two remaining identifiers, delete the test of the 180M model's languages, and add `canary-180m-flash-q8_0` as a case that resolves to the default model (design D2). Verify: `dotnet test Pisum.Transcribe.slnx` passes, and `grep -rniE "180m" src tests` only finds that case.
- [x] 1.4 Update the docs: remove the model from the table in `README.md`, and let step 3 of the sandbox check in `packaging/README.md` download Canary 1B v2 (Q4_K_M) (701 MB). Verify: `grep -niE "180m" README.md packaging/README.md` finds nothing.

## 2. Delete the leftover file

- [x] 2.1 Delete `canary-180m-flash-Q8_0.gguf` from the models folder in `ModelStore.StartAsync`, with a log entry when the file exists, and update the XML doc of `ModelStore` (design D3). Add tests to `ModelStoreTests` (spec `model-management` "Removed model files"): the file is deleted, the files of the catalog models and an unknown `.gguf` file are kept, and the start succeeds without the file. Verify: `dotnet test Pisum.Transcribe.slnx --filter-class "*.ModelStoreTests"` passes.

## 3. Integration check

- [ ] 3.1 Check the update path by hand with the dev bundle on the Mac. Quit the installed app and back up `settings.json` and the models folder first, and restore both afterwards. With the 180M model selected and its file present:
  - with Q8_0 installed: the app starts with Q8_0 ready, the 180M file is gone, and the settings window lists two models
  - without Q8_0: the setup window opens with Q8_0 preselected and offers Q4_K_M

  Verify: both cases behave as described, and the log shows the deletion.
- [ ] 3.2 Final check. Verify: `openspec validate remove-canary-180m-flash --strict` reports no errors and no warnings that this change adds, `dotnet build Pisum.Transcribe.slnx` and `dotnet test Pisum.Transcribe.slnx` pass on the Mac, and CI passes on both platforms on the pull request.

## Workflow follow-up

- The release notes of the next version say that Canary 180M Flash is gone and why, that its users need to download a 1B model (701 MB or 1.07 GB) before they can dictate again, and that the app deletes the old file.
