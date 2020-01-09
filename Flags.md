- [Flags](#flags)
- [Manual Flags](#manual-flags)
- [Automatic Flags](#automatic-flags)
- [Tags](#tags)

# Flags

# Manual Flags

These flags must be set manually by a mod.

| Name | Type | Description |
| :--- | :--- | :--- |
| LeaderLib_CustomStatusAnimationEnabled | Character | Enables custom animations to play if the LeaderLib_CustomStatusAnimation var is set on the character. |
| LeaderLib_CustomStillAnimationEnabled | Character | Enables custom animations to play if the LeaderLib_CustomStillAnimation var is set on the character, when they go to play a still animation. |
| LeaderLib_Behavior_RandomArchetypesEnabled | Global | Makes NPC archetypes be randomly picked OnInit, using the AI's weapon type. |
| LeaderLib_Behavior_OnDamageEventsEnabled | Global | Makes all characters send CharacterCharacter and CharacterItem events when OnDamage fires. |
| LeaderLib_Behavior_OnDamageEventsEnabled | Character | Makes a character send CharacterCharacter and CharacterItem events when OnDamage fires. |
| LeaderLib_Behavior_SkipTurnOverrideEnabled | Global | Enables allowing a custom skip turn effect for all characters. |
| LeaderLib_Behavior_SkipTurnOverrideEnabled | Character | Enables setting a custom skip turn effect for a specific character. |

# Automatic Flags

These flags are automatically set by this mod.

| Name | Type | Description |
| :--- | :--- | :--- |
| LeaderLib_Behavior_IsInvisible | Character | Used as a way to make all INVISIBLE type statuses considered in DefaultCharacter. |
| LeaderLib_Behavior_IsDisabled | Character | Used as a way to make all KNOCKED_DOWN, STUNNED, or other disabling status types considered in DefaultCharacter. |
| LeaderLib_Behavior_IsFloating | Character | ETHERAL_SOLES workaround for DefaultCharacter, allowing other FLOATING type statuses affect the script. Also makes the AI not avoid surfaces. |

# Tags

If these tags are set on the character, it affects their default behavior scripts.

| Name | Type | Description |
| :--- | :--- | :--- |
| LeaderLib_Behavior_SeeThroughInvisiblity | Character | Makes the AI ignore invisibility for maximum metagaming. |