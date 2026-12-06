# Questionable priority presets

Twelve importable priority lists for the FFXIV Dalamud plugin Questionable. Each expansion from A Realm Reborn through Dawntrail has a **Blue unlocks** list and a **Yellow side quests** list. Choose just the lists you want.

[Download all 12 presets (.zip)](https://github.com/codexhades/questionable-priority-presets/releases/download/v1.0.0/Questionable-Priority-Presets.zip) or [browse the individual text files](presets/).

## Install a preset

1. Have [Questionable](https://github.com/PunishXIV/Questionable) installed and enabled in Dalamud. Type `/qst` in FFXIV and open **Priority Quests**.
2. Extract the ZIP and open the desired text file. Alternatively, open an individual file on GitHub and use **Copy raw file**. Copy the entire line starting with `qst:priority:`.
3. Save any active priority queue you want to keep as a named preset, then clear the active queue. Import adds recognized quests to the existing queue. Starting empty keeps the lists separate.
4. Click **Import from Clipboard**. Expand **Presets**, enter the filename without the `.txt` extension, and click **Save Preset**.
5. Check that the name appears under **Custom**. Start again at step 2 for each additional list, clearing the active queue between imports.

If **Import from Clipboard** is disabled, copy the raw line again, including its prefix. Questionable skips quest IDs it does not recognize. Quest prerequisites and your character's progress still apply.

## For agents

The canonical inputs are the twelve UTF-8 files in `presets/`. Use the filename stem as the display name. Each file contains one Questionable clipboard string. After the literal prefix `qst:priority:`, the payload is standard Base64 encoding of a UTF-8, semicolon-separated sequence of quest IDs. Preserve their order. To verify a download, decode the payload and check that every field is a decimal quest ID. To install, use the workflow above. Importing and saving a list are separate from starting the queue.

## Source and scope

These lists were generated from [Questionable v15.756.3.64 quest routes](https://github.com/PunishXIV/Questionable/tree/v15.756.3.64/QuestPaths) and the [FFXIV quest data snapshot](https://github.com/xivapi/ffxiv-datamining/blob/5d45773d35a859bf2ea25c20616554cb508bc5ae/csv/en/Quest.csv). The generator grouped enabled routes by expansion and quest icon and sorted each list by quest level, then quest ID. This is a snapshot of supported routes. Questionable supplies the underlying paths. See its [priority window implementation](https://github.com/PunishXIV/Questionable/blob/v15.756.3.64/Questionable/Windows/PriorityWindow.cs) for the clipboard format.
