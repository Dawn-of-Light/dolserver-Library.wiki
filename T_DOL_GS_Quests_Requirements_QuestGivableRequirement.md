# QuestGivableRequirement Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.Requirements.QuestGivableRequirement"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractRequirement_2">DOL.GS.Behaviour.AbstractRequirement</a>(Type, <a href="T_DOL_GS_GameNPC">GameNPC</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Quests.Requirements.QuestGivableRequirement<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests_Requirements">DOL.GS.Quests.Requirements</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[RequirementAttribute(RequirementType = eRequirementType.QuestGivable, DefaultValueV = eDefaultValueConstants.NPC)]
public class QuestGivableRequirement : AbstractRequirement<Type, GameNPC>
```

**VB**<br />
``` VB
<RequirementAttribute(RequirementType := eRequirementType.QuestGivable, DefaultValueV := eDefaultValueConstants.NPC)>
Public Class QuestGivableRequirement
	Inherits AbstractRequirement(Of Type, GameNPC)
```

**C++**<br />
``` C++
[RequirementAttribute(RequirementType = eRequirementType::QuestGivable, DefaultValueV = eDefaultValueConstants::NPC)]
public ref class QuestGivableRequirement : public AbstractRequirement<Type^, GameNPC^>
```

**F#**<br />
``` F#
[<RequirementAttribute(RequirementType = eRequirementType.QuestGivable, DefaultValueV = eDefaultValueConstants.NPC)>]
type QuestGivableRequirement =  
    class
        inherit AbstractRequirement<Type, GameNPC>
    end
```

The QuestGivableRequirement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_Requirements_QuestGivableRequirement__cctor">QuestGivableRequirement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Requirements_QuestGivableRequirement__ctor">QuestGivableRequirement(GameNPC, Object, Object, eComparator)</a></td><td>
Initializes a new instance of the QuestGivableRequirement class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Requirements_QuestGivableRequirement__ctor_1">QuestGivableRequirement(GameNPC, Type, GameNPC, eComparator)</a></td><td>
Initializes a new instance of the QuestGivableRequirement class</td></tr></table>&nbsp;
<a href="#questgivablerequirement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_Comparator">Comparator</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_N">N</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_RequirementType">RequirementType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_V">V</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr></table>&nbsp;
<a href="#questgivablerequirement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Requirements_QuestGivableRequirement_Check">Check</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractRequirement_2_Check">AbstractRequirement(TypeN, TypeV).Check(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#questgivablerequirement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests_Requirements">DOL.GS.Quests.Requirements Namespace</a><br />