To add a new set make a new FighterPreset Object in moria/game system data/juice/pvp/fighterpresets.juice. This is fundamentaly what a versus set is.

To make sure the game recognizes your new set as unique, adjust the uid to be a unique number.
To ensure that this stays the case as the amount of sets grows I decided on a scheme that you should adhere to when entering the uid:

It is as follow: D7AA725759D62DFA000000000X00000Y

Where 'X' is the number of the character and
'Y' is the number of the set of that character, both as integers instead of hex.

To then also make the set available for versus you will have to add it in the FighterPresetsList of that specific character, which is located in the GameMode_Deathmatch Object at the end of the fighterpresets.juice file.

For a current list of all sets see [List of all included Versus Sets](https://github.com/gggga00/Mario-Rabbids-Community-Versus-Sets/wiki/List-of-all-Versus-sets-included)

In the FighterPreset Object you can modify everything about the set. Usually that is done by referring to other files though and I recommend you do so as well, so we can keep everything nice and organized. This is espacially important when the amount of sets we add grows large.


Let's go through each of the variables we can set:

**myDescriptor**
-------
Here you can enter a name of a PresetDescriptor Object. 
This can control stuff like the name, info card and these comparison arrows.

You can make a new PresetDescriptor Object in moria/game system data/juice/ui/descriptors/pvppresetsdescriptors.juice
Such an Object contains

"myName" which controls the name as you guessed. You can refer to a uid from the menu.locpack files (at moria/localization/packages) and make a new entry there, with whatever you want the name to be in all the languages (make sure that entry has a unique uid, that is shared across the languages). If you want to use certain characters, e.g. commas, put the name inside the menu.locpack file in quotation marks.

Once again to ensure uniqueness with scaling you should follow a set scheme:

It is as follow: D7AA725759E8BCDD000000000X00000Y

Where 'X' is the number of the character and
'Y' is the number of the set of that character, both as integers instead of hex.



"myInfoCardLayout" refers to the layout of the infocard. You can just leave it at the default one, but if you want you can also refer to a new entry in and make it in moria/game system data/juice/ui/descriptors/infocard/infocardtemplates.juice.

"myInfoCardSlotComparison" refers to the comparison arrows. You can make a new entry in moria/game system data/juice/ui/descriptors/pvppresetsslotcomparison.juice


**myFighterSetup**
--------
Here you can refer the base stats of the fighter.

- "myRank"

Controls HP. 

Specifically it refers to the Ranks List Object. Refer to it with "RankX", where X is the X-1st element in the List (0 is the first element)
You can make a new entry in moria\game system data\juice\fighter\params\pvp_ranksparameters_... with a RanksParameters Object. 
Make sure to also List it in the named position inside the List Object.

The Value for "myRank" is an enum, so if the X exceeds the elements listed in the enum declaration at moria\game system data\fruit\fighter\fighter_enums.fruit under "EnumSetupRank", it won't work. 
So make sure that the Rank you want use is listed and if not add it to fighter_enums.fruit.


- "myMoveAbility"

Controls everything movement related. 

Specifically it refers to the ListMoveAbilitiesSettings List Object. Refer to it with "CoreX", where X is the Xth element in the List (1 is the first element)
You can make a new entry in moria\game system data\juice\movesettings\pvp_moveabilities_... with a MoveAbilitiesSettings Object.
Make sure to also List it in the named position inside the List Object.

For more detail about MoveAbilitiesSettings see [How to make custom Movement Sets](https://github.com/gggga00/Mario-Rabbids-Community-Versus-Sets/wiki/How-to-make-custom-Movement-Sets)

The Value for "myMoveAbility" is an enum, so if the X exceeds the elements listed in the enum declaration at moria\game system data\fruit\fighter\fighter_enums.fruit under "EnumSetupMove", it won't work. 
So make sure that the Core you want use is listed and if not add it to fighter_enums.fruit.


- "my[...]Available"

Is a boolean, that can control whether or not the set has a Primary/Secondary Weapon/Technique.


- "my[Primary/Secondary]WeaponId"

Controls which primary/secondary the set has. 

Specifically it refers to the ListWeaponSettings List Object. Refer to it with "WeaponX", where X is the Xth element in the List (1 is the first element)
You can make a new entry in moria\assets\weaponsettings\pvp_dm_... with a WeaponSettings Object.

For more details about WeaponSettings see [How to make custom Weapons](https://github.com/gggga00/Mario-Rabbids-Community-Versus-Sets/wiki/How-to-make-custom-Weapons)


**mySkillTreeSetup**
-------
Here you can control the Skills.

- "mySkillBonusID" 

Refers to a Skill from "moria/game system data/juice/skilltree/pvp_skilltree_...", that is Listed inside the "SkillTree" List Object
You can either refer to an existing one or make a new one, by creating a new Skill Object in the skilltree file Object and mention it in the "Skill Tree Object"

- "mySkillLevel" 

Determines the level of that Skill.
The pvp skilltree files set the variable "myUseCumulativeSkillBonus" to false. That means a higher skill level does not inherit the properties of lower level. Instead it only has the propreties of the current level (e.g. level 1 dash damage is 10, level 2 is 20. Then level 2 is 20 dash damage instead of 30.) 
I suggest we keep it at false, to not mess up all the other Skills for the normal sets.

You can make a new Skill Level inside the Skill Object. You do so by adding a new "Step" object inside the List Object "mySteps". "mySkillLevel" X is the X-1st element in the List.
Inside the Step Object you can make the Skill do whatever you want.


That is how you can make a new versus set.
