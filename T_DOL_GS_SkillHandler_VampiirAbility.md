# VampiirAbility Class
 

\[Missing <summary> documentation for "T:DOL.GS.SkillHandler.VampiirAbility"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Skill">DOL.GS.Skill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_NamedSkill">DOL.GS.NamedSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Ability">DOL.GS.Ability</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">DOL.GS.SkillHandler.PropertyChangingAbility</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_StatChangingAbility">DOL.GS.SkillHandler.StatChangingAbility</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_LevelBasedStatChangingAbility">DOL.GS.SkillHandler.LevelBasedStatChangingAbility</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.SkillHandler.VampiirAbility<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_VampiirConstitution">DOL.GS.SkillHandler.VampiirConstitution</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_VampiirDexterity">DOL.GS.SkillHandler.VampiirDexterity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_VampiirQuickness">DOL.GS.SkillHandler.VampiirQuickness</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_VampiirStrength">DOL.GS.SkillHandler.VampiirStrength</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class VampiirAbility : LevelBasedStatChangingAbility
```

**VB**<br />
``` VB
Public MustInherit Class VampiirAbility
	Inherits LevelBasedStatChangingAbility
```

**C++**<br />
``` C++
public ref class VampiirAbility abstract : public LevelBasedStatChangingAbility
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type VampiirAbility =  
    class
        inherit LevelBasedStatChangingAbility
    end
```

The VampiirAbility type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_SkillHandler_VampiirAbility__ctor">VampiirAbility</a></td><td>
Initializes a new instance of the VampiirAbility class</td></tr></table>&nbsp;
<a href="#vampiirability-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_PropertyChangingAbility_Amount">Amount</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_DelveInfo">DelveInfo</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_ID">ID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_InternalID">InternalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_NamedSkill_KeyName">KeyName</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_LevelBasedStatChangingAbility_Level">Level</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_LevelBasedStatChangingAbility">LevelBasedStatChangingAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_LevelBasedStatChangingAbility_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_LevelBasedStatChangingAbility">LevelBasedStatChangingAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_PropertyChangingAbility_Properties">Properties</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_VampiirAbility_RatioByLevel">RatioByLevel</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_SkillType">SkillType</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_Spec">Spec</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_SpecLevelRequirement">SpecLevelRequirement</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_GS_SkillHandler_PropertyChangingAbility_ValueUnit">ValueUnit</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr></table>&nbsp;
<a href="#vampiirability-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_LevelBasedStatChangingAbility_Activate">Activate</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_LevelBasedStatChangingAbility">LevelBasedStatChangingAbility</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Skill_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_PropertyChangingAbility_Deactivate">Deactivate</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Ability_Execute">Execute</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_VampiirAbility_GetAmountForLevel">GetAmountForLevel</a></td><td> (Overrides <a href="M_DOL_GS_SkillHandler_PropertyChangingAbility_GetAmountForLevel">PropertyChangingAbility.GetAmountForLevel(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Ability_getRomanLevel">getRomanLevel</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_PropertyChangingAbility_OnLevelChange">OnLevelChange</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_StatChangingAbility_SendUpdates">SendUpdates</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_StatChangingAbility">StatChangingAbility</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_NamedSkill_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Ability_UpdateCurrentName">UpdateCurrentName</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr></table>&nbsp;
<a href="#vampiirability-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_activeLiving">m_activeLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_description">m_description</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_icon">m_icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_id">m_id</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_internalID">m_internalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_level">m_level</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_name">m_name</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_PropertyChangingAbility_m_property">m_property</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_PropertyChangingAbility">PropertyChangingAbility</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_serializedNames">m_serializedNames</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_spec">m_spec</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_speclevel">m_speclevel</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr></table>&nbsp;
<a href="#vampiirability-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler Namespace</a><br />