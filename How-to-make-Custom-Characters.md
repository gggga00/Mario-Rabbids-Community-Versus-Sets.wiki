Note: Do not submit any custom characters yet. We first want to decided on a clean, scaleable process to do so for this mod.


A character at its core is a FighterSettings Object. These are usually declared in the .mfightersettings files (moria\assets\fightersettings\pvp_dm_...)

Since we currently can't add entirely new files you either have to make use of existing FighterSettings Objects or add new ones inside existing files. Note here, that it has to be the first FighterSettings Object inside that file or else it will not be considered by the game. 

To add it to versus:
Inside moria\game system data\juice\pvp\fighterpresets.juice is a GameModeFighterPresets Object, containing "myPresetsGroup". 
In there make a "FighterPresetsList" Object of the same name as the FighterSettings Object you made for the character (The order of the objects determines the order they are listed in game. You can add as many as you want, but by default the cursor only goes to 8). Then you can make new sets for them as usual.


Here are all the the things you can modify:
myClass

myDescription

myBossType: NoBoss, MidBoss, Boss1, Boss2, Boss3, Boss4, Boss5, Boss6, Boss7, Boss8, Boss9, Boss10

mySize: Small, Medium, Big, Huge

myVisuals: List of Visualsettings. Can be different for each world

myGeneralSettings: A GeneralSettings Object, which in turn comes with a large variety of variables
- myCoverUsageBehavior
- myCoverTypeUsedForDefense
- myPostHitBehavior
- myShieldPlacingSetting 
- myMovementHeightParam
- myAlwaysArmed
- myIsTall
- myIsGhostly
- myCanBlockVisibility
- myCanBeGrab: Refers to RK Boss grab
- myCanPickupItems
- myNormalMovementShouldTriggerReact
- myPostHitBehaviorShouldTriggerReact
- myInteractionAreaCenter: 3d vector, that determines the Offset of the bounding sphere for pre-interactions with points of interest
- myInteractionAreaRadius: 0.2
- myInteractionCenter: 3d vector, that determines the Offset of the bounding sphere for interactions
- myInteractionRadius
- myInteractionAngle: Half the cone angle
- myExitGhostlyStateCameraTimer
- myCellOccupationDiameter
- myVisualEffectsOccupationRadius: Used to trigger visual effects based on this shape size
- myShowThrowExplosionPreviewOnFighter
- myShowLeashAreaWhenInside
- myCellOccupationData

myMATSettings: CharacterMATActionPointsSettings Object. Determines the action point settings

myFMSettings: CharacterFreeMovementSettings Object. Determines the walk behavior outside of battle

mySightPointSettings

myRanks

myMoveAbilitiesSettings: Reference to ListMoveAbilitiesSettings Object

myPrimaryWeaponList: Reference to ListWeaponSettings Object

mySecondaryWeaponList: Reference to ListWeaponSettings Object

myWeaponsOrder: Reference to HeroesWeaponsOrder Object (commonly defined in moria/game system data/juice/weaponsettings/weaponorder_warmaster.juice)

myPrimaryTechnique: Reference to TechniqueSettings Object

mySecondaryTechnique: Reference to TechniqueSettings Object

myAngleParameters: Reference to AngleParameters, which determines at what angle someone is considered in fron/behind the character, through
- myHalfFrontAngle
- myHalfBackAngle

myPositioningConditions: Reference to PositioningConditions, which contains a list of all of the following PositioningModifiers
- Exposed
- Flanked (next to cover, but exposed to the shooter)
- Backstab
- HalfCover
- FullCover
- SameHeight
- AboveSingleHeight
- AboveDoubleHeight
- BelowDoubleHeight
- BelowSingleHeight
- Blocked
Each of which can have different settings for:
- myHitDamageMod			
- mySuperDamageMod			
- myHitChance			
- mySuperChance			
- myMissChance

myTeamJumpSettings: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior
myDashSettings: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior
myPipeSettings: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior
mySlideSettings: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior
myOutOfBoundariesSettings: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior
myMovementAnimationParameters: Reference to the visual settings as defined in moria\game system data\juice\movesettings\behavior

mySideEffectSettings: List that contains reference to the each of the following (commonly defined in moria/game system data/juice/weaponsettings/behavior/sideeffect_behavior_...")
- mySideEffect_Bounce_Behavior
- mySideEffect_Burn_Behavior
- mySideEffect_Honey_Behavior
- mySideEffect_Ink_Behavior
- mySideEffect_Freeze_Behavior
- mySideEffect_Vampire_Behavior
- mySideEffect_Push_Behavior

myListLootDrop: Can make the fighter spawn coins

myFighterInventory: Unused inventory?
	
myPetList: For unused pet system
	
myAIBehavior: Filename

mySpawnPointIconFile: Filename

myTrackingId

myMusicEvent_Movement

myUISettings: Reference to UISetting Object (commonly defined in moria\game system data\juice\ui\uifightersettings.juice) 

myVFX_CHR_Library: Reference to VFX_CHR_Library Object (commonly defined in moria/game system data/juice/vfx/vfx_chr_library.juice)

myVFX_WPN_Library: Reference to VFX_WeaponSideFX Object (commonly defined in moria/game system data/juice/vfx/vfx_wpn_library.juice)
	
myCharacterBB
myCameraDirectorBB
myAdditionalCharacterBBs
myDebugSetup: Reference to a FighterSetup Object

myAdditionalTechniques: TechniqueSettingsArray, which is a list containing TechniqueSettings Objects.
mySkillTree: Reference to a SkillTree Object (commonly defined in moria\game system data\juice\skilltree\skilltree_her_yoshi.juice)
myImpactSettings: The damage model for this fighter when thrown