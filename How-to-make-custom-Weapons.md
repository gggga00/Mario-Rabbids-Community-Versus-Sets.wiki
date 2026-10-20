**WeaponSettings:** This is where you can make new weapons. 
Here are all the things you can modify.

"myGraphObject"
-------
The filepath for the model the weapon uses

"myWeaponStyle"
-------
 Not sure what that does. It is an enum, but I can't find the declaration

"myUnlockState"
-------
Its starting unlock state

"myEquipmentDescriptor"
-------
Its description, also controls stuff like icon. Refers to an Object in "moria/game system data/juice/ui/descriptors/weaponsdescriptors.juice"

"myUnlockDescriptor"
------
Unlock description. Refers to an Object in "moria/game system data/juice/ui/descriptors/weaponunlockdescriptors.juice"

"myAttackParameters"
-----
Various weapon stats.

Here are all the built in ones:

myDamageBase: Base damage

myDamageMin: myDamageBase + myDamageMin is the lower bounde of the damage range

myDamageMax: myDamageBase + myDamageMax is the upper bound of the damage range

myCoverDamage: Cover Damage 

myHitChance: Chance not to crit

mySuperChance: Chance to crit

mySuperDamageMod: (myDamageBase + myDamageMax) * (1 + mySuperDamageMod) is the crit damage 

myTargetingRangeMin: Minimum targeting range

myTargetingRangeMax: Maximum targeting range

myTargetingHeightMax: Maximum targeting height 

myReactTargetingHeightMax: Maximum targeting height for reaction shots

myCooldown: Usage cooldown of the weapon

myProjectiles_Number: Amount of projectiles per shot. Just visual

myNoCoverDamage: If TRUE attack doesn't damage cover

myNoFriendlyFire: If TRUE attack doesn't damage teammates

myNoSelfDamage: If TRUE attack doesn't damage self

myVampireAttackGain: Vampire gain curve

myListIgnorePositionings: List of PositionCondition Objects. The attacke will ignore the present positioning conditions on the target

myShapeRadius: Radius of the cone

myShapeAngle: Angle of the cone

myShapeOffset: Offset for the cone along the aim axis

myConeHasCapsule: 

myConeHasInnerCapsule: 

myDamageOcclusion: DamageOcclusion Object, which itself can determine
- myIgnoreFighterOcclusion: If TRUE, ignores occlusion created by a character
- myOcclusionLevel: If TRUE, occlude cells on different height alltogether
- myOcclusionInLevel: Occlude cells depending on y offset
- myOcclusionLoF: Occlude using 3d line of fire starting from the given y offset

myShapeDamageCurve: Damage drop off curve

myChanceModCurve: Chance modifier curve based on outcomes of all Targets inside the cone

myTargetsNumber: 

myTargetsNumberInReact: 

myMaxDistanceBetweenTargets: 

myAttackerMaxDistance: 

myShouldConsiderAttackerRange: 

myShouldConeAoeExcludeAttackerCover: If TRUE the cone AOE will exclude your own cover



"myBonus1"/"myBonus2"/"myBonus3"
------
These refer to an "WeaponBonus" Object in moria\game system data\juice\weaponsettings\params\weaponbonuses.juice
The game already has a bunch unused bonuses, that do a lot more than just giving the weapon super effects. You can either use them or make entirely new ones.

Here are all the things a WeaponBonus can modify:

mySideEffectType

myDeployableHealthpoints

myDeployableAom

myPrimary_SuperChance

myPrimary_AttackCooldown

mySecondary_SuperChance

mySecondary_AttackCooldown

myPrimary_TechniqueRadius

myHealthPoints

myAom

myPipeAom

myDandelionsAom

myDashDamage

myDashDamageAbsolute

myDashNumber

myExplosiveDashRadius

myVampireDashGain

myTeamJumpRadius

myTeamJumpNumber

myQuakeRadius

myQuakeDamage

myQuakeDamageAbsolute

myLandingShotRadius

myLandingShotDamage

myLandingShotDamageAbsolute

myLoveJumpRadius

myLoveJumpHealing

myStompDamage

myStompDamageAbsolute

myStompRadius

myPrimary_TechniqueNumber

myPrimary_TechniqueDamage

myPrimary_TechniqueCooldown

myPrimary_TechniqueDamageReductionWeapon

myPrimary_TechniqueDamageReductionMovement

myPrimary_TechniqueDamageReductionEnvironment

myPrimary_TechniqueSideEffectImmunity

mySecondary_TechniqueCooldown

mySecondary_TechniqueRadius

myHealAllHp

myMaratonerArea

myEmpowerDamage

myKpowerMovementDamage

myWeakinizerDamage

myProtectDamage

myDefense_DamageReductionWeapon

myDefense_DamageReductionMovement

myDefense_DamageReductionEnvironment

myDefense_SideEffectImmunity

myPrimary_TargetingRangeMax

myPrimary_CoverDamage

myPrimary_ShapeRadius

mySecondary_TargetingRangeMax

mySecondary_CoverDamage

mySecondary_ShapeRadius

myPrimary_DamageMod

myPrimary_SuperDamageMod

mySecondary_DamageMod

mySecondary_SuperDamageMod

myRushDamageAbsolute

myRushNumber


myAdvantage
-----

This refers to an "Advantage" Object in moria\game system data\juice\weaponsettings\advantages\advantages.juice
This is where you can do stuff like enemy specific damage bonuses.

The Object contains a **myBonus** variable that refers to a "AdvantageBonus" Object that determines the bonus. The bonus has the following variables to work with

myDamageMod

mySuperChanceMod

mySuperDamageMod


It also contains a **myRequirement** variable that refers to a "RequirementList" Object in moria\game system data\juice\weaponsettings\advantages\requirements.juice, that determines the condition under which the bonus triggers.
With myOperator you can determine whether any of the requirements (OR) or all of the requirements (AND) in the List have to be met. You can chose from the following requirement types:

myWorldToCheck

mySizeToCheck

myArchetypeToCheck


"myWeaponCategory"
-------
The category of the weapon. 
If you change this category make sure to also change the model to one of a fitting weapon type, otherwise the animation may not play out properly. 
If you also want to use the respective AttackParameters and/or BulletParameters make sure to add them as includes at the top of the file.

Here are all of the existing categories: 

None

Lightgun

Shotgun

PrecisionGun

ElementalWeapon

MeleeWeapon

HeavyGun

Grenade

Rocket

PowerGun

Deployable

DeployableDynamite

Bananarang

GroundPound

Crossbow

BarrelGrenade

SpinningWeapon


You can make new weapon categories in "moria\game system data\fruit\weaponsettings\params\weaponcategories.fruit", but we can only actually make use of them if we also make a fitting exeFS patch.


"myBulletParameters"
-------
This refers to a "BulletParameters" Object in moria/game system data/juice/weaponsettings/params/bulletparameters_...

Here are all the default attributes a bullet can have:

myRadius

myTimeUp

mySpeedBaseOnTime

myMaxSpeed

mySpeedCurve

myMissedMaxDistance


Here are more attributes it gets depending on what "myWeaponCategory" is set to

- Shotgun:

myTargetSameLevelGroundLevels

myTargetAboveGroundLevels

myTargetBelowGroundLevels


- Grenade:

myVisibilityCurveMaxHeight

myVisibilityCurveStartOffset

myVisibilityCurveEndOffset

myPreviewCurveMaxHeight

myPreviewCurveStartOffset

myPreviewCurveEndOffset

myStartPreviewOffset

myEndPreviewOffset

myVerticalSpeedCurve

myNoBounceDistance

myOneBounceDistance

myOneBounceFirstPoint

myTwoBounceDistance

myTwoBounceFirstPoint

myTwoBounceSecondPoint

myThreeBounceDistance

myThreeBounceFirstPoint

myThreeBounceSecondPoint

myThreeBounceThirdPoint


- Deployable:

myDeployableFighterName

myAttackerCanTriggerTheExplosion

mySistersDeployablesCanTriggerTheExplosion

myCanTriggerTheExplosionWhenMoving

myExplosionSpeed

myMaxNumberOfLivingDeployables

myADeployableExplodesWhenTheAttackerDies

myTriggeringSphereOpeningTimeInSecs

myTriggeringSphereRedColorDurationInSecs

myTriggeringSphereGraphObjectPath

myEndOfPathMarkerGraphObjectPath

myFinalDestinationMarkerGraphObjectPath


- Bananarang:

myReturnSpeed

myPreviewParams


- GroundPound:

myWaveSpeed_3m

myWaveSpeed_5m

myWaveSpeed_7m

myWaveSpeed_9m

myWaveSpeed_11m


- SpinningWeapon:

myInitialAngleOffset

myIsCWRotation



"myAttackLevels"
------
This refers to a "AttackParameters" Object in moria/game system data/juice/weaponsettings/params/attackparameters_...

Here are all the variables you can modify in AttackParameters:

myDamageBase

myDamageMin

myDamageMax

myCoverDamage

myShapeRadius

myShapeAngle

myShapeOffset

myConeHasCapsule

myConeHasInnerCapsule

myDamageOcclusion

myListIgnorePositionings

myHitChance

mySuperChance

mySuperDamageMod

myTargetingRangeMin

myTargetingRangeMax

myTargetingHeightMax

myReactTargetingHeightMax

myCooldown

myProjectiles_Number

myNoCoverDamage

myNoFriendlyFire

myNoSelfDamage

myShapeDamageCurve

myVampireAttackGain

myChanceModCurve

myTargetsNumber

myTargetsNumberInReact

myMaxDistanceBetweenTargets

myAttackerMaxDistance

myShouldConsiderAttackerRange

myShouldConeAoeExcludeAttackerCover

