# Condition - System
```cpp
1. IfConditionGroup(
	enum <ConditionGroup> ResultConditionGroup
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ConditionState`](#LINK)**
```cpp
2. IfParameterComparison(
	enum <ConditionGroup> ResultConditionGroup
	enum <ComparisonType> ComparisonType
	int LeftHandSide
	int RightHandSide
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
# Condition - Timer
```cpp
1. IfElapsedSeconds(
	enum <ConditionGroup> ResultConditionGroup
	float TargetNumberOfSeconds
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
2. IfElapsedFrames(
	enum <ConditionGroup> ResultConditionGroup
	int TargetNumberOfFrames
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
3. IfRandomElapsedSeconds(
	enum <ConditionGroup> ResultConditionGroup
	float TargetSecondsMin
	float TargetSecondsMax
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
4. IfRandomElapsedFrames(
	enum <ConditionGroup> ResultConditionGroup
	int TargetFramesMin
	int TargetFramesMax
)
```
**Definitions : [`ConditionGroup`](#LINK)**
# Condition - Event
```cpp
1. IfEventFlag(
	enum <ConditionGroup> ResultConditionGroup
	enum <OnOffChange> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int TargetEventFlagId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`OnOffChange`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
2. IfBatchEventFlags(
	enum <ConditionGroup> ResultConditionGroup
	enum <LogicalOperationType> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`LogicalOperationType`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
3. IfInOutsideArea(
	enum <ConditionGroup> ResultConditionGroup
	enum <InsideOutsideState> DesiredState
	int TargetEntityId
	int AreaEntityId
	int MinimumNumberOfTargets
)
```
**Definitions : [`ConditionGroup`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
4. IfEntityInOutsideRadiusOfEntity(
	enum <ConditionGroup> ResultConditionGroup
	enum <InsideOutsideState> DesiredState
	int TargetEntityAId
	int TargetEntityBId
	float TargetDistance
	int MinimumNumberOfTargets
)
```
**Definitions : [`ConditionGroup`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
5. IfPlayerHasDoesntHaveItem(
	enum <ConditionGroup> ResultConditionGroup
	enum <ItemType> ItemType
	int ItemId
	enum <OwnershipState> DesiredPossessionState
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ItemType`](#LINK), [`OwnershipState`](#LINK)**
```cpp
6. IfActionButtonOld(
	enum <ConditionGroup> ResultConditionGroup
	enum <TargetEntityType> TargetEntityType
	int TargetEntityId
	float ReactionAngleDeg
	short DummypolyId
	float ReactionDistance
	int HelpMessageId
	enum <ReactionType> ReactionType
	int PadId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetEntityType`](#LINK), [`ReactionType`](#LINK)**
```cpp
7. IfMultiplayerState(
	enum <ConditionGroup> ResultConditionGroup
	enum <MultiplayerState> DesiredMultiplayerState
)
```
**Definitions : [`ConditionGroup`](#LINK), [`MultiplayerState`](#LINK)**
```cpp
8. IfAllPlayersInOutsideArea(
	enum <ConditionGroup> ResultConditionGroup
	enum <InsideOutsideState> DesiredState
	int AreaEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
9. IfPlayerInOutMap(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> ShouldPlayerBeInside
	byte AreaId
	byte BlockId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
10. IfMultiplayerEvent(
	enum <ConditionGroup> ResultConditionGroup
	uint MultiplayerEventId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
11. IfCountEventFlags(
	enum <ConditionGroup> ResultConditionGroup
	enum <TargetEventFlagType> TargetEventFlagType
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
	enum <ComparisonType> ComparisonType
	int CountThreshold
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetEventFlagType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
12. IfWorldTendency(
	enum <ConditionGroup> ResultConditionGroup
	enum <TendencyType> TendencyType
	enum <ComparisonType> ComparisonType
	byte TendencyThreshold
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TendencyType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
13. IfEventValue(
	enum <ConditionGroup> ResultConditionGroup
	int BaseEventFlagId
	byte NumberOfUsedFlagBits
	enum <ComparisonType> ComparisonType
	uint ThresholdValue
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
14. IfActionButtonBossFog(
	enum <ConditionGroup> ResultConditionGroup
	enum <TargetEntityType> TargetEntityType
	int TargetEntityId
	float ReactionAngleDeg
	short DummypolyId
	float ReactionDistance
	int HelpMessageId
	enum <ReactionType> ReactionType
	int PadId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetEntityType`](#LINK), [`ReactionType`](#LINK)**
```cpp
15. IfDroppedItemsInArea(
	enum <ConditionGroup> ResultConditionGroup
	int AreaEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
16. IfDroppedItem(
	enum <ConditionGroup> ResultConditionGroup
	enum <ItemType> ItemType
	int ItemId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ItemType`](#LINK)**
```cpp
17. IfPlayerHasDoesntHaveItemIncludingBbox(
	enum <ConditionGroup> ResultConditionGroup
	enum <ItemType> ItemType
	int ItemId
	enum <OwnershipState> DesiredPossessionState
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ItemType`](#LINK), [`OwnershipState`](#LINK)**
```cpp
18. IfGameCycle(
	enum <ConditionGroup> ResultConditionGroup
	enum <ComparisonType> ComparisonType
	byte CompletedGameCyclesThreshold
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
19. IfActionButtonLineSegment(
	enum <ConditionGroup> ResultConditionGroup
	enum <TargetEntityType> TargetEntityType
	int TargetEntityId
	float ReactionAngleDeg
	short DummypolyId
	float ReactionDistance
	int HelpMessageId
	enum <ReactionType> ReactionType
	int PadId
	int LineSegmentDefinedByEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetEntityType`](#LINK), [`ReactionType`](#LINK)**
```cpp
20. IfActionButtonLineSegmentBossRoom(
	enum <ConditionGroup> ResultConditionGroup
	enum <TargetEntityType> TargetEntityType
	int TargetEntityId
	float ReactionAngleDeg
	short DummypolyId
	float ReactionDistance
	int HelpMessageId
	enum <ReactionType> ReactionType
	int PadId
	int LineSegmentDefinedByEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetEntityType`](#LINK), [`ReactionType`](#LINK)**
```cpp
21. IfCompareEventValues(
	enum <ConditionGroup> ResultConditionGroup
	int LeftSideBaseEventFlagId
	byte LeftSideNumberOfUsedFlagBits
	enum <ComparisonType> ComparisonType
	int RightSideBaseEventFlagId
	byte RightSideNumberOfUsedFlagBits
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
22. IfOwnsDlc(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> OwnsDlc
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
23. IfOnlineMode(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> OnlineMode
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
24. IfDamageType(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int AttackerEntityId
	enum <DamageType> DamageType
)
```
**Definitions : [`ConditionGroup`](#LINK), [`DamageType`](#LINK)**
```cpp
25. IfActionButton(
	enum <ConditionGroup> ResultConditionGroup
	int ActionButtonParameterId
	int TargetEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
26. IfPlayerIsNotInOwnWorldExcludesArena(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> IsNotIn
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
27. IfMapCeremonyState(
	enum <ConditionGroup> ResultConditionGroup
	enum <DisabledEnabled> DesiredState
	byte AreaId
	byte BlockId
	ushort CeremonyId
)
```
**Definitions : [`ConditionGroup`](#LINK), [`DisabledEnabled`](#LINK)**
```cpp
28. IfMultiplayerNetworkPenalized(
	enum <ConditionGroup> ResultConditionGroup
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
29. IfPlayerGender(
	enum <ConditionGroup> ResultConditionGroup
	enum <Gender> Gender
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Gender`](#LINK)**
```cpp
30. IfOngoingCutsceneFinished(
	enum <ConditionGroup> ResultConditionGroup
	int CutsceneId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
31. IfPlayerHasItemEquipped(
	enum <ConditionGroup> ResultConditionGroup
	enum <ItemType> ItemType
	int ItemId
	enum <Bool> HasEquipped
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ItemType`](#LINK), [`Bool`](#LINK)**
```cpp
32. IfSteamDisconnected(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> Disconnected
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
33. IfFriendlyPhantomCountComparison(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> DesiredComparisonState
	enum <ComparisonType> ComparisonType
	int TargetCount
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
# Condition - Character
```cpp
1. IfCharacterDeadAlive(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <DeathState> DesiredLifeState
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`DeathState`](#LINK), [`ComparisonType`](#LINK)**
```cpp
2. IfCharacterDamagedBy(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int AttackerEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
3. IfCharacterHpRatio(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	float TargetHpRatio
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
4. IfCharacterType(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <TargetType> TargetType
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`TargetType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
5. IfCharacterTargetedBy(
	enum <ConditionGroup> ResultConditionGroup
	int AggressorEntityId
	int TargetEntityId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
6. IfCharacterHasSpeffect(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int SpeffectId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
7. IfNpcPartHp(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int NpcPartId
	int HpThreshold
	enum <ComparisonType> ComparisonType
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
8. IfCharacterBackreadStatus(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <Bool> IsBackread
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
9. IfCharacterHasEventMessage(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int TargetEventMessageId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
10. IfCharacterAiState(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <AiStateType> AiState
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`AiStateType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
11. IfPlayerUsingSkullLantern(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> UsingSkullLantern
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
12. IfPlayersClass(
	enum <ConditionGroup> ResultConditionGroup
	enum <ClassType> ClassType
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ClassType`](#LINK)**
```cpp
13. IfPlayersCovenant(
	enum <ConditionGroup> ResultConditionGroup
	byte CovenantIndex
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
14. IfPlayersSoulLevel(
	enum <ConditionGroup> ResultConditionGroup
	enum <ComparisonType> ComparisonType
	uint TargetSoulLevel
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
15. IfCharacterHpValue(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	int TargetHp
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
16. IfCharacterDrawgroupState(
	enum <ConditionGroup> ResultConditionGroup
	int TargetCharacterEntityId
	enum <Bool> InsideDrawgroup
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
17. IfCharacterHpRatioNew(
	enum <ConditionGroup> ResultConditionGroup
	int CharacterEntityId
	enum <ComparisonType> ComparisonType
	float TargetAmount
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
18. IfCharacterHasEventMessageNew(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int TargetEventMessageId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
19. IfCharacterAiStateNew(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <AiStateType> AiState
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`AiStateType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
20. IfPlayerRemainingYoelLevelCount(
	enum <ConditionGroup> ResultConditionGroup
	enum <ComparisonType> ComparisonType
	int TargetLevelCount
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
21. IfCharacterInvadeType(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	byte InvadeTypeUnknown
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
22. IfPlayerSenComparison(
	enum <ConditionGroup> ResultConditionGroup
	enum <ComparisonType> ComparisonType
	uint TargetAmount
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
23. IfPlayerSwimState(
	enum <ConditionGroup> ResultConditionGroup
	enum <SwimState> SwimState
)
```
**Definitions : [`ConditionGroup`](#LINK), [`SwimState`](#LINK)**
```cpp
24. IfActionBit(
	enum <ConditionGroup> ResultConditionGroup
	byte Actionstartbit
	enum <Bool> BitSet
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
25. IfPlayerLockedOn(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <Bool> LockedOn
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
```cpp
26. IfNumberOfCharacterHealthBars(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	uint TargetNumberOfHealthBars
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
27. IfNumberOfCharacterHealthBarsOther(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	uint TargetNumberOfHealthBars
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
28. IfCharacterPostureRatio(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	float TargetPostureRatio
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
29. IfCharacterInViewRange(
	enum <ConditionGroup> ResultConditionGroup
	int ViewedEntityId
	int ViewerEntityId
	int AngleDegrees
	int MinDistance
	int MaxDistance
	enum <InsideOutsideState> DesiredState
)
```
**Definitions : [`ConditionGroup`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
30. IfPlayerActionsEnabled(
	enum <ConditionGroup> ResultConditionGroup
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`ConditionGroup`](#LINK), [`DisabledEnabled`](#LINK)**
```cpp
31. IfEntityLoaded(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <Bool> IsLoaded
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
# Condition - Object
```cpp
1. IfObjectDestroyed(
	enum <ConditionGroup> ResultConditionGroup
	enum <DestructionState> DamageState
	int TargetObjectEntityId
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`ConditionGroup`](#LINK), [`DestructionState`](#LINK), [`ComparisonType`](#LINK)**
```cpp
2. IfObjectHitBy(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	int AttackerEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
3. IfObjactEventFlag(
	enum <ConditionGroup> ResultConditionGroup
	int ObjactEventFlag
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
4. IfObjectHp(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	int HpThreshold
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
5. IfObjectBurnState(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <ComparisonType> ComparisonType
	byte BurnStateUnknown
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
```cpp
6. IfObjectBackread(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <Bool> IsBackread
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
7. IfObjectBackreadUnknown511(
	enum <ConditionGroup> ResultConditionGroup
	int TargetEntityId
	enum <Bool> IsBackread
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
8. IfObjectAnimationEnded(
	enum <ConditionGroup> ResultConditionGroup
	int ObjectEntityId
	int AnimationId
	enum <ComparisonType> ComparisonType
	float NumberOfTargetCharacters
)
```
**Definitions : [`ConditionGroup`](#LINK), [`ComparisonType`](#LINK)**
# Condition - Hit
```cpp
1. IfPlayerMovingOnHit(
	enum <ConditionGroup> ResultConditionGroup
	int HitEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
2. IfPlayerAttackingOnHit(
	enum <ConditionGroup> ResultConditionGroup
	int HitEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
3. IfPlayerStandingOnHit(
	enum <ConditionGroup> ResultConditionGroup
	int HitEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
4. IfHitLoaded(
	enum <ConditionGroup> ResultConditionGroup
	int HitEntityId
)
```
**Definitions : [`ConditionGroup`](#LINK)**
# Condition - Map
```cpp
1. IfMapAlertMusicState(
	enum <ConditionGroup> ResultConditionGroup
	enum <MusicStateType> MusicState
	enum <Bool> Playing
)
```
**Definitions : [`ConditionGroup`](#LINK), [`MusicStateType`](#LINK), [`Bool`](#LINK)**
```cpp
2. IfMusicTransitioningBetweenMaps(
	enum <ConditionGroup> ResultConditionGroup
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
3. IfPlayerHasChangedMap(
	enum <ConditionGroup> ResultConditionGroup
)
```
**Definitions : [`ConditionGroup`](#LINK)**
```cpp
4. IfGameIsLoading(
	enum <ConditionGroup> ResultConditionGroup
)
```
**Definitions : [`ConditionGroup`](#LINK)**
# Condition - Advanced
```cpp
1. IfPlayerIsLookingAtEntity(
	enum <ConditionGroup> ResultConditionGroup
	enum <Bool> Looking
	int LookingEntityId
	int TargetEntityId
	int Angle
	int Angle
)
```
**Definitions : [`ConditionGroup`](#LINK), [`Bool`](#LINK)**
# Control Flow - System
```cpp
1. WaitForConditionGroupState(
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
2. SkipIfConditionGroupStateUncompiled(
	byte NumberOfSkippedLines
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
3. EndIfConditionGroupStateUncompiled(
	enum <EventEndType> ExecutionEndType
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`EventEndType`](#LINK), [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
4. SkipUnconditionally(
	byte NumberOfSkippedLines
)
```
```cpp
5. EndUnconditionally(
	enum <EventEndType> ExecutionEndType
)
```
**Definitions : [`EventEndType`](#LINK)**
```cpp
6. SkipIfComparison(
	byte NumberOfSkippedLines
	enum <ComparisonType> ComparisonType
	int LeftHandSide
	int RightHandSide
)
```
**Definitions : [`ComparisonType`](#LINK)**
```cpp
7. EndIfComparison(
	enum <EventEndType> ExecutionEndType
	enum <ComparisonType> ComparisonType
	int LeftHandSide
	int RightHandSide
)
```
**Definitions : [`EventEndType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
8. SkipIfConditionGroupStateCompiled(
	byte NumberOfSkippedLines
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
9. EndIfConditionGroupStateCompiled(
	enum <EventEndType> ExecutionEndType
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`EventEndType`](#LINK), [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
10. WaitForNetworkApproval(
	float TimeoutS
)
```
```cpp
11. GotoIfConditionGroupStateUncompiled(
	enum <Label> Label
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`Label`](#LINK), [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
```cpp
12. GotoUnconditionally(
	enum <Label> Label
)
```
**Definitions : [`Label`](#LINK)**
```cpp
13. GotoIfComparison(
	enum <Label> Label
	enum <ComparisonType> ComparisonType
	int LeftHandSide
	int RightHandSide
)
```
**Definitions : [`Label`](#LINK), [`ComparisonType`](#LINK)**
```cpp
14. GotoIfConditionGroupStateCompiled(
	enum <Label> Label
	enum <ConditionState> DesiredConditionGroupState
	enum <ConditionGroup> TargetConditionGroup
)
```
**Definitions : [`Label`](#LINK), [`ConditionState`](#LINK), [`ConditionGroup`](#LINK)**
# Control Flow - Timer
```cpp
1. WaitFixedTimeSeconds(
	float NumberOfSeconds
)
```
```cpp
2. WaitFixedTimeFrames(
	int NumberOfFrames
)
```
```cpp
3. WaitRandomTimeSeconds(
	float MinNumberOfSeconds
	float MaxNumberOfSeconds
)
```
```cpp
4. WaitRandomTimeFrames(
	int MinNumberOfFrames
	int MaxNumberOfFrames
)
```
```cpp
5. WaitHollowArenaHalfTimeStayparamLookup(
	enum <HollowArenaMatchType> MatchType
	enum <Bool> IsSecondHalf
)
```
**Definitions : [`HollowArenaMatchType`](#LINK), [`Bool`](#LINK)**
# Control Flow - Event
```cpp
1. WaitForEventFlag(
	enum <OnOffChange> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int TargetEventFlagId
)
```
**Definitions : [`OnOffChange`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
2. SkipIfEventFlag(
	byte NumberOfSkippedLines
	enum <OnOff> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int TargetEventFlagId
)
```
**Definitions : [`OnOff`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
3. EndIfEventFlag(
	enum <EventEndType> ExecutionEndType
	enum <OnOff> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int TargetEventFlagId
)
```
**Definitions : [`EventEndType`](#LINK), [`OnOff`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
4. SkipIfBatchEventFlags(
	byte NumberOfSkippedLines
	enum <LogicalOperationType> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
)
```
**Definitions : [`LogicalOperationType`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
5. EndIfBatchEventFlags(
	enum <EventEndType> ExecutionEndType
	enum <LogicalOperationType> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
)
```
**Definitions : [`EventEndType`](#LINK), [`LogicalOperationType`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
6. SkipIfMultiplayerState(
	byte NumberOfSkippedLines
	enum <MultiplayerState> DesiredMultiplayerState
)
```
**Definitions : [`MultiplayerState`](#LINK)**
```cpp
7. EndIfMultiplayerState(
	enum <EventEndType> ExecutionEndType
	enum <MultiplayerState> DesiredMultiplayerState
)
```
**Definitions : [`EventEndType`](#LINK), [`MultiplayerState`](#LINK)**
```cpp
8. SkipIfPlayerInOutMap(
	byte NumberOfSkippedLines
	enum <Bool> Inside
	byte AreaId
	byte BlockId
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
9. EndIfPlayerInOutMap(
	enum <EventEndType> ExecutionEndType
	enum <Bool> Inside
	byte AreaId
	byte BlockId
)
```
**Definitions : [`EventEndType`](#LINK), [`Bool`](#LINK)**
```cpp
10. SkipIfNumberOfCoOpClients(
	byte NumberOfSkippedLines
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`ComparisonType`](#LINK)**
```cpp
11. EndIfNumberOfCoOpClients(
	enum <EventEndType> ExecutionEndType
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`EventEndType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
12. GotoIfCharacterHasSpeffect(
	enum <Label> Label
	int TargetEntityId
	int SpeffectId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	int NumberOfTargetCharacters
)
```
**Definitions : [`Label`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
13. GotoIfPlayerIsNotInOwnWorldExcludesArena(
	enum <Label> Label
	enum <Bool> IsNotIn
)
```
**Definitions : [`Label`](#LINK), [`Bool`](#LINK)**
```cpp
14. EndIfPlayerIsNotInOwnWorldExcludesArena(
	enum <EventEndType> ExecutionEndType
	enum <Bool> IsNotIn
)
```
**Definitions : [`EventEndType`](#LINK), [`Bool`](#LINK)**
```cpp
15. SkipIfNumberOfClientsOfType(
	byte NumberOfSkippedLines
	enum <ClientType> ClientType
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`ClientType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
16. GotoIfNumberOfClientsOfType(
	enum <Label> Label
	enum <ClientType> ClientType
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`Label`](#LINK), [`ClientType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
17. EndIfNumberOfClientsOfType(
	enum <EventEndType> ExecutionEndType
	enum <ClientType> ClientType
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`EventEndType`](#LINK), [`ClientType`](#LINK), [`ComparisonType`](#LINK)**
```cpp
18. GotoIfEventFlag(
	enum <Label> Label
	enum <OnOff> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int TargetEventFlagId
)
```
**Definitions : [`Label`](#LINK), [`OnOff`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
19. GotoIfBatchEventFlags(
	enum <Label> Label
	enum <LogicalOperationType> DesiredFlagState
	enum <TargetEventFlagType> TargetEventFlagType
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
)
```
**Definitions : [`Label`](#LINK), [`LogicalOperationType`](#LINK), [`TargetEventFlagType`](#LINK)**
```cpp
20. GotoIfMultiplayerState(
	enum <Label> Label
	enum <MultiplayerState> DesiredMultiplayerState
)
```
**Definitions : [`Label`](#LINK), [`MultiplayerState`](#LINK)**
```cpp
21. GotoIfPlayerInOutMap(
	enum <Label> Label
	enum <Bool> Inside
	byte AreaId
	byte BlockId
)
```
**Definitions : [`Label`](#LINK), [`Bool`](#LINK)**
```cpp
22. GotoIfNumberOfCoOpClients(
	enum <Label> Label
	enum <ComparisonType> ComparisonType
	byte TargetNumberOfClients
)
```
**Definitions : [`Label`](#LINK), [`ComparisonType`](#LINK)**
```cpp
23. EndIfCharacterHasSpeffect(
	enum <EventEndType> ExecutionEndType
	int TargetEntityId
	int SpeffectId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	int NumberOfTargetCharacters
)
```
**Definitions : [`EventEndType`](#LINK), [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
24. SkipIfCharacterHasSpeffect(
	byte NumberOfSkippedLines
	int TargetEntityId
	int SpeffectId
	enum <Bool> ShouldHave
	enum <ComparisonType> ComparisonType
	int NumberOfTargetCharacters
)
```
**Definitions : [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
25. GotoIfPlayerInOutsideArea(
	enum <Label> Label
	enum <InsideOutsideState> DesiredState
	int TargetEntityId
	int AreaEntityId
	int NumberOfTargetCharacters
)
```
**Definitions : [`Label`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
26. EndIfPlayerInOutsideArea(
	enum <EventEndType> ExecutionEndType
	enum <InsideOutsideState> DesiredState
	int TargetEntityId
	int AreaEntityId
)
```
**Definitions : [`EventEndType`](#LINK), [`InsideOutsideState`](#LINK)**
```cpp
27. SkipIfPlayerInOutsideArea(
	byte NumberOfSkippedLines
	enum <InsideOutsideState> DesiredState
	int TargetEntityId
	int AreaEntityId
	int NumberOfTargetCharacters
)
```
**Definitions : [`InsideOutsideState`](#LINK)**
# Control Flow - Object
```cpp
1. WaitForObjectDestroyed(
	enum <DestructionState> DamageState
	int TargetObjectEntityId
)
```
**Definitions : [`DestructionState`](#LINK)**
```cpp
2. SkipIfObjectDestroyed(
	byte NumberOfSkippedLines
	enum <DestructionState> DamageState
	int TargetObjectEntityId
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`DestructionState`](#LINK), [`ComparisonType`](#LINK)**
```cpp
3. EndIfObjectDestroyed(
	enum <EventEndType> ExecutionEndType
	enum <DestructionState> DamageState
	int TargetObjectEntityId
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`EventEndType`](#LINK), [`DestructionState`](#LINK), [`ComparisonType`](#LINK)**
```cpp
4. GotoIfObjectDestroyed(
	enum <Label> Label
	enum <DestructionState> DamageState
	int TargetObjectEntityId
	enum <ComparisonType> ComparisonType
	float NumberOfTargetObjects
)
```
**Definitions : [`Label`](#LINK), [`DestructionState`](#LINK), [`ComparisonType`](#LINK)**
# Control Flow - Label
# System
```cpp
1. InitializeEvent(
	int EventSlotId
	uint EventId
	uint Parameters
)
```
```cpp
2. TerminateEvent(
	int EventSlotId
	uint EventId
)
```
```cpp
3. SetNetworkSyncState(
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. ClearCompiledConditionGroupState(
	byte Dummy
)
```
```cpp
5. PrefetchRequest(
	uint RequestId
)
```
```cpp
6. SaveRequest(
	byte Dummy
)
```
```cpp
7. InitializeCommonEvent(
	uint EventId
	uint Parameters
)
```
# Timer
# Cutscene
```cpp
1. PlayCutsceneToAll(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
2. PlayCutsceneAndWarpAllPlayers(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
3. PlayCutsceneToPlayer(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PlayerEntityId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
4. PlayCutsceneAndWarpPlayer(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
5. PlayCutsceneAndRotatePlayerAroundVerticalAxis(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	float YAxisXCoordM
	float YAxisZCoordM
	int RotationDeg
	float VerticalTranslationM
	int PlayerEntityId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
6. PlayCutsceneChangeTimePeriodAndWarpPlayer(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
	byte TimePeriodId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
7. FadeOutAndWarpPlayer(
	int PointEntityId
	byte AreaId
	byte BlockId
)
```
```cpp
8. DummyPlayCutsceneAndWarpPlayer(
	int PointEntityId
	byte AreaId
	byte BlockId
)
```
```cpp
9. PlayCutsceneChangeMapCeremonyAndWarpPlayer(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	uint CeremonyId
	int Unknown
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
10. PlayCutsceneToPlayerAndChangeCurrentMapCeremony(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	uint CeremonyId
	int Unknown
	int PlayerEntityId
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
11. PlayOngoingCutsceneAndWarpPlayer(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
	byte Unknown
	byte Unknown
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
12. PlayCutsceneAndWarpPlayerUnknown200212(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
	int PointEntityId2
)
```
**Definitions : [`CutscenePlayMode`](#LINK)**
```cpp
13. PlayCutsceneAndWarpPlayerWithLighting200213(
	int CutsceneId
	enum <CutscenePlayMode> PlaybackMethod
	int PointEntityId
	byte AreaId
	byte BlockId
	int PlayerEntityId
	enum <TimeOfDay> TimeOfDay
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`CutscenePlayMode`](#LINK), [`TimeOfDay`](#LINK), [`DisabledEnabled`](#LINK)**
# Event
```cpp
1. RequestAnimationPlayback(
	int EntityId
	int AnimationId
	enum <Bool> ShouldLoop
	enum <Bool> ShouldWaitForCompletion
	enum <ComparisonType> ComparisonType
	float NumberOfTargetEntities
)
```
**Definitions : [`Bool`](#LINK), [`ComparisonType`](#LINK)**
```cpp
2. SetEventFlag(
	int EventFlagId
	enum <OnOff> FlagState
)
```
**Definitions : [`OnOff`](#LINK)**
```cpp
3. DeActivateGenerator(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. AwardItemLot(
	int ItemLotId
)
```
```cpp
5. ShootBullet(
	int BulletTeamEntityId
	int BulletProducerEntityId
	int DummypolyId
	int BehaviorId
	int FiringAngleX
	int FiringAngleY
	int FiringAngleZ
)
```
```cpp
6. DeActivateMapHit(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
7. SetMapVisibility(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
8. SetEventState(
	int EventId
	int EventSlotId
	enum <EventEndType> EventState
)
```
**Definitions : [`EventEndType`](#LINK)**
```cpp
9. InvertEventFlag(
	int EventFlagId
)
```
```cpp
10. SetEventNavimesh(
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
11. DisplayBossHealthBar(
	enum <DisabledEnabled> DisabledEnabled
	int EntityId
	short SlotNumber
	int NameId
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
12. HandleBossDefeat(
	int EntityId
)
```
```cpp
13. ModifyNavimeshConnectionBitflag(
	int EntityId
	enum <NavimeshType> NavimeshType
	enum <BitopType> TypeBitOperation
)
```
**Definitions : [`NavimeshType`](#LINK), [`BitopType`](#LINK)**
```cpp
14. WarpPlayer(
	byte AreaId
	byte BlockId
	int InitialAreaId
)
```
```cpp
15. HandleMinibossDefeat(
	int EntityId
)
```
```cpp
16. TriggerMultiplayerEvent(
	uint MultiplayerEventId
)
```
```cpp
17. RandomlySetEventFlagInRange(
	uint EventFlagIdMin
	uint EventFlagIdMax
	enum <OnOff> FlagState
)
```
**Definitions : [`OnOff`](#LINK)**
```cpp
18. ForceAnimationPlayback(
	int EntityId
	int AnimationId
	enum <Bool> ShouldLoop
	enum <Bool> ShouldWaitForCompletion
	enum <Bool> IgnoreWaitForTransition
	byte Unknown
	float Unknown
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
19. SetAreaDrawparamBankSlotIndex(
	short AreaId
	short AreaDrawparamBankSlotIndex
)
```
```cpp
20. SetTemporaryPlayerRespawnPoint(
	int RespawnPointEntityId
)
```
```cpp
21. IncrementGameCycle(
	byte Dummy
)
```
```cpp
22. BatchSetEventFlags(
	int EventFlagIdStart
	int EventFlagIdEnd
	enum <OnOff> FlagState
)
```
**Definitions : [`OnOff`](#LINK)**
```cpp
23. SetPlayerRespawnPoint(
	int RespawnPointEntityId
)
```
```cpp
24. RemoveItemFromPlayer(
	enum <ItemType> ItemType
	int ItemId
	int Number
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
25. PlaceNpcSummonSign(
	enum <SummonSignType> SignType
	int SummonedNpcEntityId
	int SpawnPointEntityId
	int SummonEventFlagId
	int DismissalEventFlagId
)
```
**Definitions : [`SummonSignType`](#LINK)**
```cpp
26. SetVisibilityOfMessage(
	int MessageEntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
27. Missing(
	byte Dummy
)
```
```cpp
28. AwardAchievement(
	int AchievementId
)
```
```cpp
29. ChangeWorldTendency(
	enum <TendencyType> TendencyType
	sbyte ChangeValue
)
```
**Definitions : [`TendencyType`](#LINK)**
```cpp
30. DisableVagrantSpawning(
	enum <Bool> Disabled
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
31. IncrementEventValue(
	int BaseEventFlagId
	uint NumberOfUsedFlagBits
	uint MaximumAllowedValue
)
```
```cpp
32. ClearEventValue(
	int BaseEventFlagId
	uint NumberOfUsedFlagBits
)
```
```cpp
33. SetSnugglyNextTrade(
	int EventFlagId
)
```
```cpp
34. SpawnSnugglyItem(
	int ItemLotId
	int PlacementAreaEntityId
	int EventFlagId
	int HitEntityId
)
```
```cpp
35. MoveBloodstainAndDroppedItems(
	int SourceAreaEntityId
	int DestinationAreaEntityId
)
```
```cpp
36. AwardItemsIncludingClients(
	int ItemLotId
)
```
```cpp
41. EventValueOperation(
	int BaseEventFlagId
	uint NumberOfUsedFlagBits
	int Operand
	int BaseEventFlagIdOperand
	uint NumberOfUsedEventFlagBitsOperand
	enum <CalculationType> CalculationType
)
```
**Definitions : [`CalculationType`](#LINK)**
```cpp
42. StoreItemAmountHeldInEventValue(
	enum <ItemType> ItemType
	int ItemId
	int BaseEventFlagId
	uint NumberOfUsedFlagBits
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
43. DirectlyGivePlayerItem(
	enum <ItemType> ItemType
	int ItemId
	int BaseEventFlagId
	uint NumberOfUsedFlagBits
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
44. ToggleDirectionDisplay(
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
45. SetMapHitgridCorrespondence(
	int HitEntityId
	short Level
	short GridCoordX
	short GridCoordY
	enum <AddDelete> Process
)
```
**Definitions : [`AddDelete`](#LINK)**
```cpp
46. SetMapContentImageDisplay(
	short ContentImagePartId
	enum <DisplayState> State
)
```
**Definitions : [`DisplayState`](#LINK)**
```cpp
47. SetMapBoundariesDisplay(
	short Hierarchy
	short GridCoordX
	short GridCoordY
	enum <DisplayState> State
)
```
**Definitions : [`DisplayState`](#LINK)**
```cpp
48. SetAreaWind(
	int AreaEntityId
	enum <DisabledEnabled> DisabledEnabled
	float ChangeTimeS
	int WindParameterId
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
49. WarpPlayerToRespawnPoint(
	int RespawnPointParameterId
)
```
```cpp
50. StartEnemyGenerator(
	int EnemySpawnerId
)
```
```cpp
51. SummonNpc(
	enum <SingleplayerSummonSignType> SignType
	int SummonedNpcEntityId
	int SpawnPointEntityId
	int SummonEventFlagId
	int DismissalEventFlagId
)
```
**Definitions : [`SingleplayerSummonSignType`](#LINK)**
```cpp
52. InitializeWarpObject(
	int WarpObjectEntityId
)
```
```cpp
53. MakeEnemyAppearEvent(
	int EntityId
)
```
```cpp
54. SetCurrentMapCeremony(
	uint CeremonyId
)
```
```cpp
55. AttachObjectToCharacter(
	int CharacterEntityId
	int DummypolyId
	int ObjectEntityId
)
```
```cpp
56. SetMapCeremony(
	uint AreaId
	byte BlockId
	uint CeremonyId
)
```
```cpp
57. DisplayEpitaphMessage(
	int MessageId
)
```
```cpp
58. SetNetworkConnectedEventFlag(
	int EventFlagId
	enum <OnOff> FlagState
)
```
**Definitions : [`OnOff`](#LINK)**
```cpp
59. BatchSetNetworkConnectedEventFlags(
	int EventFlagIdStart
	int EventFlagIdEnd
	enum <OnOff> FlagState
)
```
**Definitions : [`OnOff`](#LINK)**
```cpp
60. SetOmissionModeCounts(
	int Level1Count
	int Level2Count
)
```
```cpp
62. InitializeCrowTrade(
	enum <ItemType> ItemType
	int ItemId
	int ItemLotId
	int TradeCompletedEventFlagId
	int CrowDialogueResponseEventFlagId
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
63. InitializeCrowTradeArea(
	int AreaEntityId
)
```
```cpp
64. SetNetworkInteractionState(
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
65. HideHud(
	enum <Bool> ShouldBeHidden
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
66. SetBonfireWarpingState(
	int BonfireEntityId
	int AnimationId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
67. SetAutogeneratedEventSpecificEventFlag1Unknown200373(
	byte Unknown
	byte Unknown
)
```
```cpp
68. HandleBossDefeatAndDisplayBanner(
	int EntityId
	enum <TextBannerType> BannerType
)
```
**Definitions : [`TextBannerType`](#LINK)**
```cpp
69. SetAutogeneratedEventSpecificEventFlag2Unknown200375(
	byte Unknown
	byte Unknown
)
```
```cpp
70. DisableLoadingScreenTips(
	enum <Bool> ShouldBeDisabled
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
71. AwardGestureItem(
	ushort GestureIndex
	enum <ItemType> ItemType
	int ItemId
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
72. SendNpcSummonHome(
	int SummonEntityId
)
```
```cpp
73. SetWireSearchability(
	int WiresetparamId
)
```
```cpp
74. SetAreaEnvmap(
	byte EnvmapId
)
```
```cpp
75. SetLightingUnknown(
	enum <TimeOfDay> TimeOfDay
	float Unknown
)
```
**Definitions : [`TimeOfDay`](#LINK)**
```cpp
76. SetMenuFade(
	enum <FadeType> Fade
	float FadeTimeS
)
```
**Definitions : [`FadeType`](#LINK)**
```cpp
77. ForcePlayerArmorEquip(
	enum <ArmorType> ArmorType
	int ArmorItemId
)
```
**Definitions : [`ArmorType`](#LINK)**
```cpp
78. AddResurrectionNodes(
	byte AmountOfNodes
)
```
```cpp
80. DisplayMinibossHealthBar(
	enum <DisabledEnabled> DisabledEnabled
	int EntityId
	short SlotNumber
	int NameId
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
81. SetAreaGparamSubId(
	uint AreaId
	uint BlockId
	byte GparamSubId
	float ChangeTimeS
)
```
```cpp
82. DisableBonfire(
	int BonfireEntityId
)
```
```cpp
83. GrantSkill(
	uint SkillparamId
)
```
```cpp
84. SetForceScaleRender(
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
85. WarpPlayerNew(
	byte AreaId
	byte BlockId
	int RespawnPointEntityId
)
```
# Character
```cpp
1. SetCharacterAiState(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
2. SetCharacterTeamType(
	int EntityId
	enum <TeamType> TeamType
)
```
**Definitions : [`TeamType`](#LINK)**
```cpp
3. CharacterWarpRequest(
	int EntityId
	enum <TargetEntityType> WarpType
	int WarpDestinationEntityId
	int DummypolyId
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
4. ForceCharacterDeath(
	int EntityId
	enum <Bool> ShouldReceiveSouls
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
5. ChangeCharacterEnableState(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
6. EzstateInstructionRequest(
	int EntityId
	int Command
	byte Slot
)
```
```cpp
7. CreateBulletOwner(
	int EntityId
)
```
```cpp
8. SetSpeffect(
	int EntityId
	int SpeffectId
)
```
```cpp
9. SetSpecialAnimationS(
	int EntityId
	int WaitingAnimation
	int DamageAnimation
	int CancelAnimation
	int DeathAnimation
	int ReturnAnimation
)
```
```cpp
10. SetCharacterGravity(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
11. SetCharacterEventTarget(
	int EntityId
	int EntityId2
)
```
```cpp
12. SetCharacterImmortality(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
13. SetCharacterHome(
	int EntityId
	int AreaEntityId
)
```
```cpp
14. RotateCharacter(
	int EntityId
	int EntityId2
	int PlayAnimationId
	enum <Bool> ShouldWaitForCompletion
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
15. SetCharacterInvincibility(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
16. ClearCharactersAiTarget(
	int EntityId
)
```
```cpp
17. RequestCharacterAiCommand(
	int EntityId
	int CommandId
	byte SlotNumber
)
```
```cpp
18. SetEventPoint(
	int EntityId
	int EntityId2
	float ReactionDistance
)
```
```cpp
19. SetCharacterAiId(
	int EntityId
	int AiId
)
```
```cpp
20. RequestCharacterAiRePlan(
	int EntityId
)
```
```cpp
21. ClearSpeffect(
	int EntityId
	int SpeffectId
)
```
```cpp
22. CreateNpcPart(
	int EntityId
	short NpcPartId
	enum <NpcPartType> NpcPartGroupIdx
	int NpcPartHp
	float DamageCorrection
	float BodyDamageCompensation
	enum <Bool> IsInvincible
	enum <Bool> StartInStoppedState
)
```
**Definitions : [`NpcPartType`](#LINK), [`Bool`](#LINK)**
```cpp
23. SetNpcPartHp(
	int EntityId
	int NpcPartId
	int DesiredHp
	enum <Bool> ShouldAllowHpAboveMaxHp
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
24. SetNpcPartSeAndSfx(
	int EntityId
	int NpcPartId
	int DefenseMaterialSeId
	int DefenseMaterialSfxId
)
```
```cpp
25. SetNpcPartBulletDamageMultiplier(
	int EntityId
	int NpcPartId
	float BulletDamageMultiplier
)
```
```cpp
26. ChangeCharacterDispmask(
	int EntityId
	byte BitNumber
	enum <OnOffChange> SwitchType
)
```
**Definitions : [`OnOffChange`](#LINK)**
```cpp
27. ChangeCharacterHitmask(
	int EntityId
	byte BitNumber
	enum <OnOffChange> SwitchType
)
```
**Definitions : [`OnOffChange`](#LINK)**
```cpp
28. SetNetworkUpdateAuthority(
	int EntityId
	enum <AuthorityLevel> AuthorityLevel
)
```
**Definitions : [`AuthorityLevel`](#LINK)**
```cpp
29. SetCharacterBackreadState(
	int EntityId
	enum <Bool> Removed
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
30. SetCharacterHpBarDisplay(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
31. SetCharacterMaphit(
	int EntityId
	enum <Bool> Disabled
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
32. RequestCharacterAiCommandEventValue(
	int EntityId
	int CommandId
	byte SlotNumber
	int StartingTargetEventFlagId
	int EndingTargetEventFlagId
)
```
```cpp
33. CreateReferredDamagePair(
	int SourceEntityId
	int TargetEntityId
)
```
```cpp
34. SetNetworkUpdateRate(
	int EntityId
	enum <Bool> UseFixedFrequency
	enum <CharacterUpdateFrequency> UpdateFrequency
)
```
**Definitions : [`Bool`](#LINK), [`CharacterUpdateFrequency`](#LINK)**
```cpp
35. SetCharacterDefaultBackreadState(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
36. HellkiteBreathControl(
	int CharacterEntityId
	int ObjectEntityId
	int CharacterAnimationId
)
```
```cpp
37. ForceCharacterTreasure(
	int CharacterEntityId
)
```
```cpp
38. BetrayCharactersCurrentCovenant(
	byte Dummy
)
```
```cpp
39. SetCharacterAnimationState(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
40. WarpCharacterAndSetFloor(
	int EntityId
	enum <TargetEntityType> WarpType
	int WarpDestinationEntityId
	int DummypolyId
	int WarpDestinationHitEntityId
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
41. IssueShortWarpRequest(
	int EntityId
	enum <TargetEntityType> WarpType
	int WarpDestinationEntityId
	int DummypolyId
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
42. WarpCharacterAndCopyFloor(
	int EntityId
	enum <TargetEntityType> WarpType
	int WarpDestinationEntityId
	int DummypolyId
	int EntityIdToCopyFloorFrom
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
43. RequestCharacterAnimationReset(
	int EntityId
	enum <Interpolation> InterpolationMethod
)
```
**Definitions : [`Interpolation`](#LINK)**
```cpp
44. ChangeCharacterTeamTypeAndForceExitSpecialAnimations(
	int EntityId
	enum <TeamType> TeamType
)
```
**Definitions : [`TeamType`](#LINK)**
```cpp
45. RegisterNpcHumanityEventValue(
	int NpcEntityId
	int HumanityEventValueBaseEventFlagId
)
```
```cpp
46. IncrementPlayerPvpSin(
	byte Dummy
)
```
```cpp
48. ChangeCharactersCloth(
	int EntityId
	byte BitNumber
	byte StateId
)
```
```cpp
49. ChangeCharacterPatrolBehavior(
	int CharacterEntityId
	int PatrolInformationEntityId
)
```
```cpp
50. SetLockOnPoint(
	int EntityId
	int LockOnDummypolyId
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
51. TestRequestRagdollRestraint(
	int EntityIdRecipientSide
	int TargetRigidIndexRecipientSide
	int DummypolyIdRecipientSide
	int EntityIdAttachmentSide
	int TargetRigidIndexAttachmentSide
	int DummypolyIdAttachmentSide
)
```
```cpp
52. ChangeCharacter(
	int CharinitparamId
)
```
```cpp
53. AdaptHpChangingSpeffectToNpcPartOfTarget(
	int EntityId
)
```
```cpp
54. ImmediateActivateUnknown200454(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
55. SetCharacterTalkRange(
	int EntityId
	float Range
)
```
```cpp
56. IncrementCharacterGameCycle(
	int EntityId
)
```
```cpp
57. SetMultiplayerDependentBuffsNonBoss(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
58. Unknown200459(
	int EntityId
	enum <DisabledEnabled> DisabledEnabled
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
59. SetCharacterRemainingYoelLevels(
	byte LevelCount
)
```
```cpp
60. ResetCharacterPosition(
	int CharacterEntityId
)
```
```cpp
61. SetNpcPartDamagingProsthetic(
	int CharacterEntityId
	short NpcPartId
	enum <ProstheticType> PartDamagingProsthetic
)
```
**Definitions : [`ProstheticType`](#LINK)**
```cpp
62. WarpPlayerWithinAreaSettingCameraOrientation(
	int CharacterEntityId
	enum <TargetEntityType> Type
	int PointEntityId
	int Unknown
	sbyte Unknown
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
63. ForceUseObjact(
	int CharacterEntityId
	int ObjectEntityId
	int ObjactparamId
	int Unknown
)
```
```cpp
64. ForceCharacterTarget(
	int TargeterEntityId
	int TargetedEntityId
)
```
```cpp
65. EnableAiStateChangeFromEnemyTeam(
	int CharacterEntityId
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
66. Unknown200468(
	int Unknown
)
```
# Object
```cpp
1. RequestObjectDestruction(
	int EntityId
	sbyte SlotNumber
)
```
```cpp
2. RequestObjectRestoration(
	int EntityId
)
```
```cpp
3. DeActivateObject(
	int TargetObjectEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. SetObjectTreasureState(
	int TargetObjectEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
5. InitializeObjact(
	int EntityId
	int ObjactparamId
	int RelativeTargetIdx
)
```
```cpp
6. SetObjactState(
	int EntityId
	int ObjactparamId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
7. ReproduceObjectAnimation(
	int TargetObjectEntityId
	int AnimationId
)
```
```cpp
8. ReproduceObjectDestruction(
	int EntityId
	sbyte SlotNumber
)
```
```cpp
9. CreateDamagingObject(
	int EventFlagId
	int EntityId
	int DummypolyId
	int BehaviorId
	enum <DamageTargetType> Target
	float Radius
	float Lifespan
	float RepetitionTimeS
)
```
**Definitions : [`DamageTargetType`](#LINK)**
```cpp
10. RegisterStatue(
	int EntityId
	byte AreaId
	byte BlockId
	enum <StatueType> StatueType
)
```
**Definitions : [`StatueType`](#LINK)**
```cpp
11. WarpObjectToCharacter(
	int EntityId
	int CharacterEntityId
	short DummypolyId
)
```
```cpp
12. DeleteObjectEvent(
	int EventFlagId
)
```
```cpp
13. SetObjectInvulnerability(
	int TargetObjectEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
14. DeActivateObjactAssignIdx(
	int EntityId
	int ObjactparamId
	int RelativeTargetIdx
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
15. RerollObjectTreasure(
	int TargetObjectEntityId
)
```
```cpp
17. ShowObjectByMapCeremony(
	int TargetObjectEntityId
	uint CeremonyId
	int Unknown
)
```
```cpp
18. SetObjectInteraction(
	int ObjectEntityId
	enum <ObjectInteractionType> Interaction
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`ObjectInteractionType`](#LINK), [`DisabledEnabled`](#LINK)**
# SFX
```cpp
1. DeleteMapSfx(
	int EntityId
	enum <Bool> OnlyDeleteRoot
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
2. SpawnMapSfx(
	int EntityId
)
```
```cpp
3. SpawnOneshotSfx(
	enum <TargetEntityType> Type
	int EntityId
	int DummypolyId
	int SfxId
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
4. CreateObjectFollowingSfx(
	int ObjectEntityId
	int DummypolyId
	int SfxId
)
```
```cpp
5. DeleteObjectFollowingSfx(
	int ObjectEntityId
	enum <Bool> ShouldDeleteRoot
)
```
**Definitions : [`Bool`](#LINK)**
# Message
```cpp
1. DisplayGenericDialog(
	int MessageId
	enum <PromptType> DialogType
	enum <NumberOfOptions> NumberOfOptions
	int EntityId
	float DisplayDistance
)
```
**Definitions : [`PromptType`](#LINK), [`NumberOfOptions`](#LINK)**
```cpp
2. DisplayBanner(
	enum <TextBannerType> BannerType
)
```
**Definitions : [`TextBannerType`](#LINK)**
```cpp
3. DisplayStatusMessage(
	int MessageId
	enum <DisabledEnabled> PadState
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. DisplayMessage(
	int MessageId
	byte ScreenLocationIndex
)
```
```cpp
5. SetBattleOfStocismNametagA(
	int PlayerEntityId
)
```
```cpp
6. SetBattleOfStocismNametagB(
	int PlayerEntityId
)
```
```cpp
7. SetBattleOfStocismNametagC(
	int PlayerEntityId
)
```
```cpp
8. SetBattleOfStocismNametagD(
	int PlayerEntityId
)
```
```cpp
9. DisplayBattleOfStocismDissolutionMessage(
	int MessageId
)
```
```cpp
10. DisplayGenericDialogAndSetEventFlags(
	int MessageId
	enum <PromptType> DialogType
	enum <NumberOfOptions> NumberOfOptions
	int EntityId
	float DisplayDistance
	int LeftResponseEventFlagId
	int RightResponseEventFlagId
	int CancelResponseEventFlagId
)
```
**Definitions : [`PromptType`](#LINK), [`NumberOfOptions`](#LINK)**
```cpp
11. DisplayAreaWelcomeMessage(
	int AreaNameMessageId
)
```
```cpp
12. DisplayGenericDialogGloballyAndSetEventFlags(
	int MessageId
	enum <PromptType> DialogType
	enum <NumberOfOptions> NumberOfOptions
	int LeftResponseEventFlagId
	int RightResponseEventFlagId
	int CancelResponseEventFlagId
)
```
**Definitions : [`PromptType`](#LINK), [`NumberOfOptions`](#LINK)**
```cpp
13. ShowHintBox(
	int HintBoxId
	int TitleMessageId
	int BodyMessageId
)
```
```cpp
14. RemoveHintBox(
	int HintBoxId
)
```
```cpp
15. ShowSmallHintBox(
	int HintBoxId
	int MessageId
)
```
```cpp
16. ShowTutorialText(
	int PreTitleMessageId
	int TitleMessageId
	int BodyMessageId
	int ImageTextureId
)
```
```cpp
17. ShowLargeInspectBox(
	int TitleMessageId
	int BodyMessageId
)
```
# Camera
```cpp
1. ChangeCamera(
	int NormalCameraId
	int LockedCameraId
)
```
```cpp
2. SetCameraVibration(
	int VibrationId
	enum <TargetEntityType> Type
	int EntityId
	int DummypolyId
	float DecayStartDistance
	float DecayEndDistance
)
```
**Definitions : [`TargetEntityType`](#LINK)**
```cpp
3. SetLockcamSlotNumber(
	byte AreaId
	byte BlockId
	ushort LockcamSlotNumber
)
```
```cpp
4. SetAreaCamerasetparamSubid(
	int CamerasetparamSubid
)
```
# Script
```cpp
1. RegisterLadder(
	int DisableTopEventFlagId
	int DisableBottomEventFlagId
	int EntityId
)
```
```cpp
2. InitializeWanderingDemon(
	int EventFlagId
	int EntityId
	int AppearenceEventFlagId
)
```
```cpp
3. RegisterWanderingDemon(
	int EventFlagId
	int EntityId
	int EntityId2
)
```
```cpp
4. RegisterBonfire(
	int EventFlagId
	int EntityId
	float ReactionDistance
	float ReactionAngle
	int SetStandardKindlingLevel
)
```
```cpp
5. ActivateMultiplayerDependantBuffs(
	int EntityId
)
```
```cpp
6. RegisterHealingFountain(
	int EventFlagId
	int EntityId
	float ReactionDistance
	float ReactionAngle
	int InitialSwordNumber
	int SwordLevel
)
```
```cpp
7. IssueBossRoomEntryNotification(
	byte Dummy
)
```
```cpp
8. SendInvadingPhantomsHome(
	int Unknown
)
```
```cpp
9. SendAllPhantomsHomeAndUpdateServerPvpStats(
	int Unknown
)
```
```cpp
10. SendAllPhantomsHome(
	int Unknown
)
```
# Sound
```cpp
1. PlayBgm(
	enum <OnOff> ShouldPlay
	ushort SlotNumber
	int EntityId
	enum <SoundType> SoundType
	int SoundId
)
```
**Definitions : [`OnOff`](#LINK), [`SoundType`](#LINK)**
```cpp
2. PlaySe(
	int EntityId
	enum <SoundType> SoundType
	int SoundId
)
```
**Definitions : [`SoundType`](#LINK)**
```cpp
3. SetMapSoundState(
	int EntityId
	enum <DisabledEnabled> EnableDisable
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. EnableBossMapSound(
	int EntityId
	enum <DisabledEnabled> EnableDisable
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
5. NotifySoundDampeningOfDoorEvent(
	int EntityId
	enum <DoorState> DoorState
)
```
**Definitions : [`DoorState`](#LINK)**
```cpp
6. EnableMapSoundWithFade(
	int EntityId
	enum <DisabledEnabled> EnableDisable
	float FadeTime
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
7. Unknown201007(
	int EntityId
)
```
```cpp
8. SetMapSoundStateUnknown(
	int AreaEntityId
	enum <Bool> Unknown
	enum <Bool> Unknown
)
```
**Definitions : [`Bool`](#LINK)**
```cpp
9. SetMapSoundFadeOutTime(
	float TimeS
)
```
# Hit
```cpp
1. ActivateHit(
	int HitEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
2. ActivateHitBackreadMask(
	int HitEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
3. ActivateHitres(
	int HitEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
4. ActivateHitAndCreateNavimesh(
	int HitEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
5. ActivateWallHug(
	int HitEntityId
	sbyte Unknown
	int Unknown
	int Unknown
	int HitEntityId
	sbyte Unknown
	int Unknown
	int Unknown
	enum <DisabledEnabled> DesiredState
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
# Map
```cpp
1. ActivateMapPart(
	int MapPartEntityId
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
2. SetAreaWelcomeMessageState(
	enum <DisabledEnabled> State
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
# PlayLog
```cpp
1. CreatePlaylog(
	 PlaylogName
)
```
```cpp
2. StartTimeMeasurement(
	uint MeasurementId
	 PlaylogName
	enum <DisabledEnabled> Overwrite
)
```
**Definitions : [`DisabledEnabled`](#LINK)**
```cpp
3. EndTimeMeasurement(
	uint MeasurementId
)
```
```cpp
4. ParameterOutput(
	enum <PlayerPlaylogParameter> Category
	 PlaylogName
	enum <PlaylogMultiplayerType> OutputMultiplayerStatus
)
```
**Definitions : [`PlayerPlaylogParameter`](#LINK), [`PlaylogMultiplayerType`](#LINK)**
# Project
```cpp
1. IfCharacterDeath(
	int EntityId
)
```
```cpp
2. IfCharacterInArea(
	int CharacterEntityId
	int AreaEntityId
)
```
```cpp
3. IfEventFlagOn(
	int EventFlagId
)
```
```cpp
4. IfObjectDestroyed(
	int EntityId
)
```
```cpp
5. IfCharacterInRadius(
	int EntityId
	int EntityId2
	float DistanceM
)
```
```cpp
6. IfCharacterTakenDamage(
	int EntityId
	int EntityId2
)
```
```cpp
7. IfObjectTakenDamage(
	int EntityId
	int EntityId2
)
```
```cpp
8. IfPlayerHasItem(
	enum <ItemType> ItemType
	int ItemId
)
```
**Definitions : [`ItemType`](#LINK)**
```cpp
9. IfActionButton(
	enum <TargetEntityType> TargetEntityType
	int EntityId
	int ReactionAngle
	int DummypolyId
	float ReactionDistance
	int HelpMessageId
	enum <ReactionType> ReactionType
	int EventFlagId
)
```
**Definitions : [`TargetEntityType`](#LINK), [`ReactionType`](#LINK)**
```cpp
10. MakeSystemCall(
	enum <CallType> Type
	int EventId
)
```
**Definitions : [`CallType`](#LINK)**
```cpp
11. IfCharacterHp(
	int EntityId
	float HpRatio
)
```
```cpp
12. IfCharacterType(
	int EntityId
	enum <TargetType> TargetType
)
```
**Definitions : [`TargetType`](#LINK)**
