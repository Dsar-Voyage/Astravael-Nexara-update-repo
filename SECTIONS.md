# Sections (11.30)

Every section of the world, as one file in [`sections/`](sections/). The big sections are also split
into one file per entry in [`entries/`](entries/). **content** and **settings** sections are safe to
copy into your own save; leave **meta** sections alone.

| Section | Category | What it holds | Size | Entries | Changed in 11.30 |
|---|---|---|---|---|---|
| [abilities](sections/abilities.json) · [entries](entries/abilities/INDEX.md) | content | Every technique and ability (affinities, magic, combat), with unlock levels and effects | 947,766 B | 869 | **yes** |
| [aiInstructions](sections/aiInstructions.json) · [entries](entries/aiInstructions/INDEX.md) | settings | Narrator and engine instruction blocks (story, NPCs, encounters, starts) | 370,415 B | 18 | **yes** |
| [arcs](sections/arcs.json) · [entries](entries/arcs/INDEX.md) | content | Long story arcs | 725 B | 1 | **yes** |
| [areas](sections/areas.json) · [entries](entries/areas/INDEX.md) | content | Every area inside a location (v38 keeps areas as their own records) | 2,243,475 B | 1594 | **yes** |
| [attributeSettings](sections/attributeSettings.json) | settings | Attributes and their modifiers | 1,090 B |  | **yes** |
| [authorSeeds](sections/authorSeeds.json) | content | Writing-style seeds for the narrator | 6,415 B |  | no |
| [characterArchetypes](sections/characterArchetypes.json) · [entries](entries/characterArchetypes/INDEX.md) | content | Templates for generated characters | 10,882 B | 22 | **yes** |
| [characterCreationMusic](sections/characterCreationMusic.json) | settings | Music used during character creation | 10 B |  | no |
| [characterCreationSettings](sections/characterCreationSettings.json) | settings | Character creator steps and options | 74 B |  | **yes** |
| [combatSettings](sections/combatSettings.json) | settings | Damage types and combat rules | 1,718 B |  | **yes** |
| [compatibilityRevision](sections/compatibilityRevision.json) | meta | Voyage layout revision | 2 B |  | **yes** |
| [death](sections/death.json) | settings | What happens when a character goes down | 3,950 B |  | no |
| [encounterElements](sections/encounterElements.json) · [entries](entries/encounterElements/INDEX.md) | content | Building blocks for generated encounters | 15,774 B | 48 | no |
| [endGame](sections/endGame.json) | settings | Ending narration | 539 B |  | no |
| [factions](sections/factions.json) · [entries](entries/factions/INDEX.md) | content | The six Houses, minor Houses, academies, guilds and other groups | 102,020 B | 36 | **yes** |
| [gameModes](sections/gameModes.json) · [entries](entries/gameModes/INDEX.md) | content | Play modes and their narrator rules | 102,046 B | 14 | **yes** |
| [gameplayMusicSettings](sections/gameplayMusicSettings.json) | settings | Gameplay music | 27,123 B |  | no |
| [heroesVersion](sections/heroesVersion.json) | meta | World schema version | 3 B |  | **yes** |
| [imageModelSource](sections/imageModelSource.json) | settings | Image model choice | 20 B |  | no |
| [imagePromptConfiguration](sections/imagePromptConfiguration.json) | settings | Image prompt routing for portraits and scenes | 14,954 B |  | **yes** |
| [itemSettings](sections/itemSettings.json) | settings | Item categories, tiers and slots | 4,273 B |  | **yes** |
| [itemTypes](sections/itemTypes.json) · [entries](entries/itemTypes/INDEX.md) | content | Every item: weapons, armor, tools, clothing, food, Credits | 342,351 B | 361 | **yes** |
| [locationArchetypes](sections/locationArchetypes.json) · [entries](entries/locationArchetypes/INDEX.md) | content | Templates for generated locations | 9,297 B | 18 | no |
| [locationSettings](sections/locationSettings.json) | settings | Location rules | 261 B |  | no |
| [locations](sections/locations.json) · [entries](entries/locations/INDEX.md) | content | Every place, its areas, pictures and hidden info | 543,576 B | 164 | **yes** |
| [mods](sections/mods.json) | meta | Installed mods | 60 B |  | **yes** |
| [nameFilterSettings](sections/nameFilterSettings.json) | settings | Name filter rules | 78,860 B |  | no |
| [narrativeEvents](sections/narrativeEvents.json) · [entries](entries/narrativeEvents/INDEX.md) | content | Timeline events and side events | 87,805 B | 37 | **yes** |
| [narratorStyle](sections/narratorStyle.json) | settings | Narrator voice | 2,019 B |  | no |
| [npcTypes](sections/npcTypes.json) · [entries](entries/npcTypes/INDEX.md) | content | Types used for generated NPCs | 231,597 B | 61 | **yes** |
| [npcs](sections/npcs.json) · [entries](entries/npcs/INDEX.md) | content | Every named character: profiles, looks and hidden info | 2,228,945 B | 379 | **yes** |
| [otherSettings](sections/otherSettings.json) | settings | Miscellaneous numbers | 53 B |  | no |
| [premadeCharacters](sections/premadeCharacters.json) · [entries](entries/premadeCharacters/INDEX.md) | content | The premade player characters | 39,923 B | 20 | **yes** |
| [progressionSettings](sections/progressionSettings.json) | settings | Levelling cadence | 1,933 B |  | **yes** |
| [questTriggers](sections/questTriggers.json) · [entries](entries/questTriggers/INDEX.md) | content | Quest progress triggers | 50,102 B | 57 | **yes** |
| [quests](sections/quests.json) · [entries](entries/quests/INDEX.md) | content | Every quest | 104,395 B | 58 | **yes** |
| [randomNames](sections/randomNames.json) | content | Random name pools | 10,556 B |  | no |
| [realms](sections/realms.json) · [entries](entries/realms/INDEX.md) | content | The realm (Nexara) | 8,346 B | 1 | **yes** |
| [regionArchetypes](sections/regionArchetypes.json) · [entries](entries/regionArchetypes/INDEX.md) | content | Templates for generated regions | 16,764 B | 23 | no |
| [regions](sections/regions.json) · [entries](entries/regions/INDEX.md) | content | Map regions | 667,692 B | 400 | **yes** |
| [relationshipStages](sections/relationshipStages.json) | settings | Relationship stages | 506 B |  | no |
| [resources](sections/resources.json) · [entries](entries/resources/INDEX.md) | settings | Health, Stamina and the species resources | 6,806 B | 5 | **yes** |
| [skillSettings](sections/skillSettings.json) | settings | Skill rules | 606 B |  | no |
| [skills](sections/skills.json) · [entries](entries/skills/INDEX.md) | content | Every skill | 99,278 B | 186 | **yes** |
| [storySettings](sections/storySettings.json) | settings | Story settings | 6,373 B |  | **yes** |
| [storyStarts](sections/storyStarts.json) · [entries](entries/storyStarts/INDEX.md) | content | Every story start | 441,462 B | 96 | **yes** |
| [successLevelSettings](sections/successLevelSettings.json) | settings | Success level narration | 7,642 B |  | **yes** |
| [tipSettings](sections/tipSettings.json) | settings | Loading tips | 6,195 B |  | no |
| [traitCategories](sections/traitCategories.json) · [entries](entries/traitCategories/INDEX.md) | content | Trait categories (species, backgrounds, affinities ...) | 53,282 B | 14 | **yes** |
| [traits](sections/traits.json) · [entries](entries/traits/INDEX.md) | content | Every trait: species, Houses, affinities, backgrounds and their narrator rules | 2,282,309 B | 1829 | **yes** |
| [triggerDefinitions](sections/triggerDefinitions.json) · [entries](entries/triggerDefinitions/INDEX.md) | content | Every trigger: the clock, events, combat, homes, portrait looks ... | 2,077,775 B | 896 | **yes** |
| [worldLore](sections/worldLore.json) · [entries](entries/worldLore/INDEX.md) | content | World lore entries | 983,350 B | 630 | **yes** |
