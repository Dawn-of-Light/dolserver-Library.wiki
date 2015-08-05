# DistanceRequirement Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.Requirements.DistanceRequirement"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractRequirement_2">DOL.GS.Behaviour.AbstractRequirement</a>(<a href="T_DOL_GS_GameLiving">GameLiving</a>, Int32)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Behaviour.Requirements.DistanceRequirement<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour_Requirements">DOL.GS.Behaviour.Requirements</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[RequirementAttribute(RequirementType = eRequirementType.Distance, DefaultValueN = eDefaultValueConstants.NPC)]
public class DistanceRequirement : AbstractRequirement<GameLiving, int>
```

**VB**<br />
``` VB
<RequirementAttribute(RequirementType := eRequirementType.Distance, DefaultValueN := eDefaultValueConstants.NPC)>
Public Class DistanceRequirement
	Inherits AbstractRequirement(Of GameLiving, Integer)
```

**C++**<br />
``` C++
[RequirementAttribute(RequirementType = eRequirementType::Distance, DefaultValueN = eDefaultValueConstants::NPC)]
public ref class DistanceRequirement : public AbstractRequirement<GameLiving^, int>
```

**F#**<br />
``` F#
[<RequirementAttribute(RequirementType = eRequirementType.Distance, DefaultValueN = eDefaultValueConstants.NPC)>]
type DistanceRequirement =  
    class
        inherit AbstractRequirement<GameLiving, int>
    end
```

The DistanceRequirement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_Requirements_DistanceRequirement__cctor">DistanceRequirement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Requirements_DistanceRequirement__ctor">DistanceRequirement(GameNPC, GameLiving, Int32, eComparator)</a></td><td>
Initializes a new instance of the DistanceRequirement class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Requirements_DistanceRequirement__ctor_1">DistanceRequirement(GameNPC, Object, Object, eComparator)</a></td><td>
Initializes a new instance of the DistanceRequirement class</td></tr></table>&nbsp;
<a href="#distancerequirement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_Comparator">Comparator</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_N">N</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_RequirementType">RequirementType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_V">V</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr></table>&nbsp;
<a href="#distancerequirement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Requirements_DistanceRequirement_Check">Check</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractRequirement_2_Check">AbstractRequirement(TypeN, TypeV).Check(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractRequirement_2">AbstractRequirement(TypeN, TypeV)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#distancerequirement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour_Requirements">DOL.GS.Behaviour.Requirements Namespace</a><br />