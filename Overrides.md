- [Base.charScript](#basecharscript)
	- [New Behavior Vars](#new-behavior-vars)
	- [New Behavior Events](#new-behavior-events)
- [DefaultCharacter.charScript](#defaultcharactercharscript)
	- [New Behavior Events](#new-behavior-events-1)
		- [LeaderLib_OnDamage](#leaderlib_ondamage)
			- [Vars](#vars)
		- [LeaderLib_AI_CharacterAiFetchSaveActionPointsCommand](#leaderlib_ai_characteraifetchsaveactionpointscommand)
			- [Vars](#vars-1)
		- [LeaderLib_AI_CharacterAiFetchAttackCommand](#leaderlib_ai_characteraifetchattackcommand)
			- [Vars](#vars-2)
		- [LeaderLib_AI_CharacterAiFetchConsumeCommand](#leaderlib_ai_characteraifetchconsumecommand)
			- [Vars](#vars-3)
		- [LeaderLib_AI_CharacterAiFetchSkillCommand](#leaderlib_ai_characteraifetchskillcommand)
			- [Vars](#vars-4)
		- [LeaderLib_AI_CharacterAiFetchMoveSkillCommand](#leaderlib_ai_characteraifetchmoveskillcommand)
			- [Vars](#vars-5)
	- [Misc Events](#misc-events)
		- [LeaderLib_GetSkipTurnEffect](#leaderlib_getskipturneffect)
			- [Vars](#vars-6)
- [Player.charScript](#playercharscript)
	- [New Global Vars](#new-global-vars)

# Base.charScript

Inherited by every character (DefaultCharacter inherits this).

## New Behavior Vars

`LeaderLib_CustomStatusAnimation` `FIXEDSTRING`

An animation to play if LeaderLib_CustomStatusAnimationEnabled is set.

`LeaderLib_CustomStillAnimation` `FIXEDSTRING`

An animation to play if LeaderLib_CustomStillAnimationEnabled, instead of still.

## New Behavior Events

`LeaderLib_OnAttackOfOpportunity` `CharacterCharacter`

Called when a character performs an Attack of Opportunity.

```prolog
IF
CharacterCharacterEvent(_Attacker, _Target, "LeaderLib_OnAttackOfOpportunity")
THEN
DB_NOOP(1);
```

# DefaultCharacter.charScript

Used by every character.

## New Behavior Events

### LeaderLib_OnDamage

Called when OnDamage fires.

#### Vars

`ReceivedDamage.Source` `CHARACTER`

The source of the damage.

`ReceivedDamage.DamageType` `FIXEDSTRING/INTEGER`

The damage type enum.

`ReceivedDamage.DamagePercentage` `FLOAT/REAL`

Percentage of damage done, relative to the hit character.

`ReceivedDamage.ItemSource` `ITEM`

The item source of the damage. Can be null.

```prolog
IF
StoryEvent((CHARACTERGUID)_Char, "LeaderLib_OnDamage")
AND
GetVarObject(_Char, "ReceivedDamage.Source", _Source)
AND
ObjectIsCharacter((CHARACTERGUID)_Source, 1)
AND
GetVarFixedString(_Char, "ReceivedDamage.DamageType", _DamageType)
THEN
CharacterStatusText(_Char, _DamageType);
CharacterStatusText(_Source, "Damage Source!");
```

Other events if LeaderLib_Behavior_OnDamageEventsEnabled is set (global or on the character).
```prolog
IF
CharacterCharacterEvent(_Target, _Source, "LeaderLib_OnDamage")
THEN
DB_NOOP(1);

IF
CharacterItemEvent(_Target, _Source, "LeaderLib_OnDamage")
THEN
DB_NOOP(1);
```

### LeaderLib_AI_CharacterAiFetchSaveActionPointsCommand

Called when CharacterAiFetchSaveActionPointsCommand fires.

#### Vars

`Combat_AI_Fallback.TargetPosition` `FLOAT3`

The position to move to.

`Combat_AI_Fallback.EndPosition` `FLOAT3`

The position to stop at prematurely.

`Combat_AI_Fallback.FallbackADDialog` `STRING`

The automated dialog to play when saving AP.

### LeaderLib_AI_CharacterAiFetchAttackCommand

Called when CharacterAiFetchAttackCommand fires.

#### Vars

`Combat_AI_Attack.TargetPosition` `FLOAT3`

The position to move to.

`Combat_AI_Attack.EndPosition` `FLOAT3`

The position to stop at prematurely.

`Combat_AI_Attack.TargetCharacter` `CHARACTER`

The target character to attack.

`Combat_AI_Attack.TargetItem` `ITEM`

The target item to attack.

```prolog
IF
StoryEvent((CHARACTERGUID)_Npc, "LeaderLib_AI_CharacterAiFetchAttackCommand")
AND
DB_MyMod_ForceAttackTarget(_Npc, _Target)
AND
ObjectIsCharacter((CHARACTERGUID)_Target, 1)
THEN
SetVarObject(_Npc, "Combat_AI_Attack.TargetCharacter", (CHARACTERGUID)_Target);
```

### LeaderLib_AI_CharacterAiFetchConsumeCommand

Called when CharacterAiFetchConsumeCommand fires.

#### Vars

`Combat_AI_Consume.Item` `ITEM`

The item to use.

### LeaderLib_AI_CharacterAiFetchSkillCommand

Called when CharacterAiFetchSkillCommand fires.

#### Vars

`Combat_AI_CastSkill.Skill` `SKILL`

The skill to cast.

`Combat_AI_CastSkill.SkillItem` `ITEM`

The item the skill may be coming from.

`Combat_AI_CastSkill.EndPosition` `FLOAT3`

The position to move to.

`Combat_AI_CastSkill.TargetPos1` `FLOAT3`

The position to use the skill on.

`Combat_AI_CastSkill.TargetPos2` `FLOAT3`

The position to use the skill on.

`Combat_AI_CastSkill.TargetCharacter1` `CHARACTER`

The character to move to or use the skill on.

`Combat_AI_CastSkill.TargetCharacter2` `CHARACTER`

The character to use the skill on.

`Combat_AI_CastSkill.TargetItem1` `ITEM`

The item to move to or use the skill on.

`Combat_AI_CastSkill.TargetItem2` `ITEM`

The item use the skill on.

### LeaderLib_AI_CharacterAiFetchMoveSkillCommand

Called when CharacterAiFetchMoveSkillCommand fires.

#### Vars

`Combat_AI_CastSkill.Skill` `SKILL`

The skill to cast.

`Combat_AI_CastSkill.SkillItem` `ITEM`

The item the skill may be coming from.

`Combat_AI_CastSkill.TargetPos` `FLOAT3`

The position to use the skill on.

## Misc Events

### LeaderLib_GetSkipTurnEffect

#### Vars

`LeaderLib_SkipTurnEffect.Effect` `STRING`

Default: `RS3_FX_UI_Icon_SkipTurn_01`

The effect to play.

`LeaderLib_SkipTurnEffect.Bone` `FIXEDSTRING`

Default: `Dummy_OverheadFX`

The bone name to play the effect on.

Called if the LeaderLib_Behavior_SkipTurnOverrideEnabled flag is set globally or on a character.

```prolog
IF
StoryEvent(_Char_, "LeaderLib_GetSkipTurnEffect")
THEN
SetVarString(_Char, "LeaderLib_SkipTurnEffect.Effect", "MYMOD_FX_UI_Icon_SkipTurn_01");
SetVarFixedString(_Char, "LeaderLib_SkipTurnEffect.Bone", "Dummy_OverheadFX");
```

`LeaderLib_GetRandomArchetype` `Character`

Called when a an AI is about to set a random archetype. Set the `Archetype` var on the character (FIXEDSTRING) to override the result.

```prolog
IF
StoryEvent(_Npc, "LeaderLib_GetRandomArchetype")
THEN
SetVarFixedString(_Npc, "Archetype", "berserker");
```

`LeaderLib_SetArchetype` `Character`

Call to make a character set their Archetype to their `Archetype` var.

```prolog
THEN
SetVarFixedString(_Npc, "Archetype", "ranger");
SetStoryEvent(_Npc, "LeaderLib_SetArchetype");
```

# Player.charScript

Used by every player character.

## New Global Vars

`LeaderLib_CustomCCAnimation` `SKILL`

An animation to play in CC if LeaderLib_CustomCCAnimationEnabled is set.

```prolog
THEN
SetVarFixedString(_Player_, "LeaderLib_CustomCCAnimation", "skill_prepare_weapon_2h_loop");
ObjectSetFlag(_Player, "LeaderLib_CustomCCAnimationEnabled", 0);
```
