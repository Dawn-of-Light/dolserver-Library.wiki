# SetMonsterPathAction Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.Actions.SetMonsterPathAction"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractAction_2">DOL.GS.Behaviour.AbstractAction</a>(<a href="T_DOL_GS_Movement_PathPoint">PathPoint</a>, <a href="T_DOL_GS_GameNPC">GameNPC</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Behaviour.Actions.SetMonsterPathAction<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour_Actions">DOL.GS.Behaviour.Actions</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ActionAttribute(ActionType = eActionType.SetMonsterPath, DefaultValueP = eDefaultValueConstants.NPC)]
public class SetMonsterPathAction : AbstractAction<PathPoint, GameNPC>
```

**VB**<br />
``` VB
<ActionAttribute(ActionType := eActionType.SetMonsterPath, DefaultValueP := eDefaultValueConstants.NPC)>
Public Class SetMonsterPathAction
	Inherits AbstractAction(Of PathPoint, GameNPC)
```

**C++**<br />
``` C++
[ActionAttribute(ActionType = eActionType::SetMonsterPath, DefaultValueP = eDefaultValueConstants::NPC)]
public ref class SetMonsterPathAction : public AbstractAction<PathPoint^, GameNPC^>
```

**F#**<br />
``` F#
[<ActionAttribute(ActionType = eActionType.SetMonsterPath, DefaultValueP = eDefaultValueConstants.NPC)>]
type SetMonsterPathAction =  
    class
        inherit AbstractAction<PathPoint, GameNPC>
    end
```

The SetMonsterPathAction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_Actions_SetMonsterPathAction__cctor">SetMonsterPathAction</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_SetMonsterPathAction__ctor">SetMonsterPathAction(GameNPC, PathPoint, GameNPC)</a></td><td>
Initializes a new instance of the SetMonsterPathAction class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_SetMonsterPathAction__ctor_1">SetMonsterPathAction(GameNPC, Object, Object)</a></td><td>
Initializes a new instance of the SetMonsterPathAction class</td></tr></table>&nbsp;
<a href="#setmonsterpathaction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_ActionType">ActionType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_P">P</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_Q">Q</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr></table>&nbsp;
<a href="#setmonsterpathaction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_SetMonsterPathAction_Perform">Perform</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractAction_2_Perform">AbstractAction(TypeP, TypeQ).Perform(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#setmonsterpathaction-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour_Actions">DOL.GS.Behaviour.Actions Namespace</a><br />