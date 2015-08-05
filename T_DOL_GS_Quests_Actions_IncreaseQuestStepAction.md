# IncreaseQuestStepAction Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.Actions.IncreaseQuestStepAction"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractAction_2">DOL.GS.Behaviour.AbstractAction</a>(Type, <a href="T_DOL_GS_Behaviour_Unused">Unused</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Quests.Actions.IncreaseQuestStepAction<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests_Actions">DOL.GS.Quests.Actions</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ActionAttribute(ActionType = eActionType.IncQuestStep)]
public class IncreaseQuestStepAction : AbstractAction<Type, Unused>
```

**VB**<br />
``` VB
<ActionAttribute(ActionType := eActionType.IncQuestStep)>
Public Class IncreaseQuestStepAction
	Inherits AbstractAction(Of Type, Unused)
```

**C++**<br />
``` C++
[ActionAttribute(ActionType = eActionType::IncQuestStep)]
public ref class IncreaseQuestStepAction : public AbstractAction<Type^, Unused^>
```

**F#**<br />
``` F#
[<ActionAttribute(ActionType = eActionType.IncQuestStep)>]
type IncreaseQuestStepAction =  
    class
        inherit AbstractAction<Type, Unused>
    end
```

The IncreaseQuestStepAction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Actions_IncreaseQuestStepAction__ctor_1">IncreaseQuestStepAction(GameNPC, Type)</a></td><td>
Initializes a new instance of the IncreaseQuestStepAction class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Actions_IncreaseQuestStepAction__ctor">IncreaseQuestStepAction(GameNPC, Object, Object)</a></td><td>
Initializes a new instance of the IncreaseQuestStepAction class</td></tr></table>&nbsp;
<a href="#increasequeststepaction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_ActionType">ActionType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_P">P</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_Q">Q</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr></table>&nbsp;
<a href="#increasequeststepaction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_Actions_IncreaseQuestStepAction_Perform">Perform</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractAction_2_Perform">AbstractAction(TypeP, TypeQ).Perform(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#increasequeststepaction-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests_Actions">DOL.GS.Quests.Actions Namespace</a><br />