# BaseBehaviour Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.BaseBehaviour"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.BaseBehaviour<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_QuestBehaviour">DOL.GS.Quests.QuestBehaviour</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class BaseBehaviour
```

**VB**<br />
``` VB
Public Class BaseBehaviour
```

**C++**<br />
``` C++
public ref class BaseBehaviour
```

**F#**<br />
``` F#
type BaseBehaviour =  class end
```

The BaseBehaviour type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour__cctor">BaseBehaviour</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour__ctor">BaseBehaviour</a></td><td>
Initializes a new instance of the BaseBehaviour class</td></tr></table>&nbsp;
<a href="#basebehaviour-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_Actions">Actions</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_ID">ID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_NotifyHandler">NotifyHandler</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_NPC">NPC</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_Requirements">Requirements</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_BaseBehaviour_Triggers">Triggers</a></td><td /></tr></table>&nbsp;
<a href="#basebehaviour-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddAction_2">AddAction(IBehaviourAction)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddAction">AddAction(eActionType, Object)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddAction_1">AddAction(eActionType, Object, Object)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddRequirement_4">AddRequirement(IBehaviourRequirement)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddRequirement">AddRequirement(eRequirementType, Object)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddRequirement_1">AddRequirement(eRequirementType, Object, eComparator)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddRequirement_2">AddRequirement(eRequirementType, Object, Object)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddRequirement_3">AddRequirement(eRequirementType, Object, Object, eComparator)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddTrigger">AddTrigger(eTriggerType)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddTrigger_3">AddTrigger(IBehaviourTrigger)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddTrigger_1">AddTrigger(eTriggerType, Object)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_AddTrigger_2">AddTrigger(eTriggerType, Object, Object)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_CheckRequirements">CheckRequirements</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_CheckTriggers">CheckTriggers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_BaseBehaviour_Notify">Notify</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#basebehaviour-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour Namespace</a><br />