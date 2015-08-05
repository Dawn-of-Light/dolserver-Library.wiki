# LiveMasterLevelsSpecialization Class
 

\[Missing <summary> documentation for "T:DOL.GS.LiveMasterLevelsSpecialization"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Skill">DOL.GS.Skill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_NamedSkill">DOL.GS.NamedSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Specialization">DOL.GS.Specialization</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_UntrainableSpecialization">DOL.GS.UntrainableSpecialization</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_CareerSpecialization">DOL.GS.CareerSpecialization</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.LiveMasterLevelsSpecialization<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class LiveMasterLevelsSpecialization : CareerSpecialization, 
	IMasterLevelsSpecialization
```

**VB**<br />
``` VB
Public Class LiveMasterLevelsSpecialization
	Inherits CareerSpecialization
	Implements IMasterLevelsSpecialization
```

**C++**<br />
``` C++
public ref class LiveMasterLevelsSpecialization : public CareerSpecialization, 
	IMasterLevelsSpecialization
```

**F#**<br />
``` F#
type LiveMasterLevelsSpecialization =  
    class
        inherit CareerSpecialization
        interface IMasterLevelsSpecialization
    end
```

The LiveMasterLevelsSpecialization type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization__ctor">LiveMasterLevelsSpecialization</a></td><td>
Initializes a new instance of the LiveMasterLevelsSpecialization class</td></tr></table>&nbsp;
<a href="#livemasterlevelsspecialization-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_CareerSpecialization_AllowSave">AllowSave</a></td><td> (Inherited from <a href="T_DOL_GS_CareerSpecialization">CareerSpecialization</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Specialization_HybridSpellList">HybridSpellList</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_ID">ID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_InternalID">InternalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_NamedSkill_KeyName">KeyName</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_LiveMasterLevelsSpecialization_Level">Level</a></td><td> (Overrides <a href="P_DOL_GS_Skill_Level">Skill.Level</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Specialization_LevelRequired">LevelRequired</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Skill_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Specialization_SkillType">SkillType</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_UntrainableSpecialization_Trainable">Trainable</a></td><td> (Inherited from <a href="T_DOL_GS_UntrainableSpecialization">UntrainableSpecialization</a>.)</td></tr></table>&nbsp;
<a href="#livemasterlevelsspecialization-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Skill_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_GetAbilitiesForLiving">GetAbilitiesForLiving(GameLiving)</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetAbilitiesForLiving">GetAbilitiesForLiving(GameLiving, Int32)</a></td><td> (Overrides <a href="M_DOL_GS_Specialization_GetAbilitiesForLiving_1">Specialization.GetAbilitiesForLiving(GameLiving, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetLinesSpellsForLiving">GetLinesSpellsForLiving(GameLiving)</a></td><td> (Overrides <a href="M_DOL_GS_Specialization_GetLinesSpellsForLiving">Specialization.GetLinesSpellsForLiving(GameLiving)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetLinesSpellsForLiving_1">GetLinesSpellsForLiving(GameLiving, Int32)</a></td><td> (Overrides <a href="M_DOL_GS_Specialization_GetLinesSpellsForLiving_1">Specialization.GetLinesSpellsForLiving(GameLiving, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetSpecLevelForLiving">GetSpecLevelForLiving</a></td><td> (Overrides <a href="M_DOL_GS_CareerSpecialization_GetSpecLevelForLiving">CareerSpecialization.GetSpecLevelForLiving(GameLiving)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetSpellLinesForLiving">GetSpellLinesForLiving(GameLiving)</a></td><td> (Overrides <a href="M_DOL_GS_Specialization_GetSpellLinesForLiving">Specialization.GetSpellLinesForLiving(GameLiving)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Specialization_GetSpellLinesForLiving_1">GetSpellLinesForLiving(GameLiving, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_GetStylesForLiving">GetStylesForLiving(GameLiving)</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_LiveMasterLevelsSpecialization_GetStylesForLiving">GetStylesForLiving(GameLiving, Int32)</a></td><td> (Overrides <a href="M_DOL_GS_Specialization_GetStylesForLiving_1">Specialization.GetStylesForLiving(GameLiving, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_PretendAbilitiesForLiving">PretendAbilitiesForLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_PretendLinesSpellsForLiving">PretendLinesSpellsForLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_PretendSpellLinesForLiving">PretendSpellLinesForLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Specialization_PretendStylesForLiving">PretendStylesForLiving</a></td><td> (Inherited from <a href="T_DOL_GS_Specialization">Specialization</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_NamedSkill_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_NamedSkill">NamedSkill</a>.)</td></tr></table>&nbsp;
<a href="#livemasterlevelsspecialization-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_icon">m_icon</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_id">m_id</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_internalID">m_internalID</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_level">m_level</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Skill_m_name">m_name</a></td><td> (Inherited from <a href="T_DOL_GS_Skill">Skill</a>.)</td></tr></table>&nbsp;
<a href="#livemasterlevelsspecialization-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />