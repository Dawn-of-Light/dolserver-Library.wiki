# SpellLinePassiveAbility Class
 

\[Missing <summary> documentation for "T:DOL.GS.SpellLinePassiveAbility"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Skill">DOL.GS.Skill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_NamedSkill">DOL.GS.NamedSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Ability">DOL.GS.Ability</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SpellLineAbstractAbility">DOL.GS.SpellLineAbstractAbility</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.SpellLinePassiveAbility<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class SpellLinePassiveAbility : SpellLineAbstractAbility
```

**VB**<br />
``` VB
Public Class SpellLinePassiveAbility
	Inherits SpellLineAbstractAbility
```

**C++**<br />
``` C++
public ref class SpellLinePassiveAbility : public SpellLineAbstractAbility
```

**F#**<br />
``` F#
type SpellLinePassiveAbility =  
    class
        inherit SpellLineAbstractAbility
    end
```

The SpellLinePassiveAbility type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SpellLinePassiveAbility__ctor">SpellLinePassiveAbility</a></td><td>
Initializes a new instance of the SpellLinePassiveAbility class</td></tr></table>&nbsp;
<a href="#spelllinepassiveability-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SpellLineAbstractAbility_Ability">Ability</a></td><td> (Inherited from <a href="T_DOL_GS_SpellLineAbstractAbility">SpellLineAbstractAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_DelveInfo">DelveInfo</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_ID">ID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_InternalID">InternalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_NamedSkill_KeyName">KeyName</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_Level">Level</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_SkillType">SkillType</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_Spec">Spec</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Ability_SpecLevelRequirement">SpecLevelRequirement</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SpellLineAbstractAbility_Spell">Spell</a></td><td> (Inherited from <a href="T_DOL_GS_SpellLineAbstractAbility">SpellLineAbstractAbility</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SpellLineAbstractAbility_SpellLine">SpellLine</a></td><td> (Inherited from <a href="T_DOL_GS_SpellLineAbstractAbility">SpellLineAbstractAbility</a>.)</td></tr></table>&nbsp;
<a href="#spelllinepassiveability-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SpellLinePassiveAbility_Activate">Activate</a></td><td> (Overrides <a href="M_DOL_GS_Ability_Activate">Ability.Activate(GameLiving, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Skill_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SpellLinePassiveAbility_Deactivate">Deactivate</a></td><td> (Overrides <a href="M_DOL_GS_Ability_Deactivate">Ability.Deactivate(GameLiving, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Ability_Execute">Execute</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Ability_getRomanLevel">getRomanLevel</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SpellLineAbstractAbility_GetSpellForLevel">GetSpellForLevel</a></td><td> (Inherited from <a href="T_DOL_GS_SpellLineAbstractAbility">SpellLineAbstractAbility</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SpellLinePassiveAbility_OnLevelChange">OnLevelChange</a></td><td> (Overrides <a href="M_DOL_GS_Ability_OnLevelChange">Ability.OnLevelChange(Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_NamedSkill_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Ability_UpdateCurrentName">UpdateCurrentName</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr></table>&nbsp;
<a href="#spelllinepassiveability-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_activeLiving">m_activeLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_description">m_description</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_icon">m_icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_id">m_id</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_internalID">m_internalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_level">m_level</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_name">m_name</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_serializedNames">m_serializedNames</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_spec">m_spec</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Ability_m_speclevel">m_speclevel</a></td><td> (Inherited from <a href="T_DOL_GS_Ability">Ability</a>.)</td></tr></table>&nbsp;
<a href="#spelllinepassiveability-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />