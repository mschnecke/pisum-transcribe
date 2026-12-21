# Design

## Context

See `proposal.md` for the motivation. `ModelCatalog.Resolve` already returns the default model for an identifier it doesn't know, and every reader of `model.selectedModelId` goes through it. `ModelStore.StartAsync` already deletes unfinished downloads at startup. Its `TryDelete` logs a warning when a file can't be deleted.

### Measurements

A throwaway program ran the three models on 2026-12-21 on the development Mac, with TranscribeCppSharp 0.2.0 and the native package 0.2.3 that the app ships. The audio was synthetic speech from macOS `say`.

| Input | 180M Flash | 1B Q4_K_M and Q8_0 |
|---|---|---|
| "auf fünfzehn Uhr dreißig verschieben" | "auf Uhr verschieben" | "auf 15.30 Uhr verschieben" |
| "am dritten März um vierzehn Uhr" | "am März um vierzehn Uhr" | "am 3. März um 14 Uhr" |
| "um neun Uhr vierzig", "zweihundertfünfzig Euro" | complete | complete |
| German punctuation | a space before each mark | correct |
| 16 s of English, translated to German | empty | text with errors |
| 9 English clips of 2 to 4 s, translated to German | complete | complete |

- The first set of clips, with the "fünfzehn Uhr dreißig" sentence and the empty result, ran on Metal and on the CPU, and the 180M model gave the same text on both. The other clips ran on Metal only.
- The 1B models had errors too, on the 16 s English clip: Q4_K_M mixed English words into the German, and Q8_0 changed the meaning.
- **Limits:** a few synthetic voices, no real dictation, and no run on Windows.

## Goals / Non-Goals

**Goals:**
- Nobody can select or keep using the 180M model.
- Its file doesn't stay behind on the user's disk.

**Non-Goals:**
- A replacement for low-memory machines. Q4_K_M is the smallest option now.
- A notice in the app that explains why the model is gone. The release notes explain it.
- Finding out why the 180M model drops words.

## Decisions

### D1: Remove the entry instead of marking it as retired
The entry and its two constants are deleted from `ModelCatalog`. *Alternative:* keep it with a flag that hides it from new users. Existing users would keep losing words, and every list of models would need to know the flag.

### D2: Fall back to the default model
The removed identifier resolves to `canary-1b-v2-q8_0`, like any unknown one, without a settings migration and without raising `AppSettings.CurrentSchemaVersion`. If the default isn't installed, the setup window opens and also offers Q4_K_M. *Alternative:* map it to Q4_K_M, which is closer in size. That needs a special case for one identifier, and the setup window already offers the choice.

### D3: Delete the leftover file by its exact name
`ModelStore.StartAsync` deletes `canary-180m-flash-Q8_0.gguf` next to its cleanup of `*.partial` files, with `TryDelete`. The name is a constant in `ModelStore`. The cleanup logs the deletion only when the file exists. A failure logs a warning, doesn't stop the start, and the next start tries again. *Alternatives:*
- Delete every `.gguf` file that isn't in the catalog. That could delete files the user put there.
- Leave the file and mention it in the release notes. It takes 208 MB that the user can't free in the app.

### D4: Keep the language checks as they are
`TranscriptionOptionsValidator` and `LanguageOptions` stay generic. A hand-edited `settings.json` can still name an unsupported language, and a later model may support fewer languages. The settings window already checks the languages when it opens, so no code changes. Tests of an unsupported language use `ja` with a 1B model. The test that a model's own languages fill the picker builds a `SpeechModel` with four languages.

## Risks / Trade-offs

- [Users of the 180M model can't dictate after the update until they have downloaded 701 MB or more, and not at all while offline.] → The setup window opens by itself, and the release notes announce it.
- [The 1B models need more memory and time on weak machines.] → Accepted: a slower transcript is better than one with missing words.
- [Going back to an earlier version needs a new download of the 180M model.] → Accepted.
- [A user with the 180M model selected and only Q4_K_M installed is asked to download Q8_0.] → They can select Q4_K_M in the settings window. The case is too rare for its own code.
