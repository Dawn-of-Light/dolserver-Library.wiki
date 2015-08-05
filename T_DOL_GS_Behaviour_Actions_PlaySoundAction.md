# PlaySoundAction Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.Actions.PlaySoundAction"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractAction_2">DOL.GS.Behaviour.AbstractAction</a>(UInt16, <a href="T_DOL_GS_PacketHandler_eSoundType">eSoundType</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Behaviour.Actions.PlaySoundAction<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour_Actions">DOL.GS.Behaviour.Actions</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ActionAttribute(ActionType = eActionType.PlaySound, IsNullableQ = true)]
public class PlaySoundAction : AbstractAction<ushort, eSoundType>
```

**VB**<br />
``` VB
<ActionAttribute(ActionType := eActionType.PlaySound, IsNullableQ := true)>
Public Class PlaySoundAction
	Inherits AbstractAction(Of UShort, eSoundType)
```

**C++**<br />
``` C++
[ActionAttribute(ActionType = eActionType::PlaySound, IsNullableQ = true)]
public ref class PlaySoundAction : public AbstractAction<unsigned short, eSoundType>
```

**F#**<br />
``` F#
[<ActionAttribute(ActionType = eActionType.PlaySound, IsNullableQ = true)>]
type PlaySoundAction =  
    class
        inherit AbstractAction<uint16, eSoundType>
    end
```

The PlaySoundAction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_PlaySoundAction__ctor_1">PlaySoundAction(GameNPC, UInt16)</a></td><td>
Initializes a new instance of the PlaySoundAction class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_PlaySoundAction__ctor">PlaySoundAction(GameNPC, Object, Object)</a></td><td>
Initializes a new instance of the PlaySoundAction class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_PlaySoundAction__ctor_2">PlaySoundAction(GameNPC, UInt16, eSoundType)</a></td><td>
Initializes a new instance of the PlaySoundAction class</td></tr></table>&nbsp;
<a href="#playsoundaction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_ActionType">ActionType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_P">P</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_Q">Q</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr></table>&nbsp;
<a href="#playsoundaction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractAction_2">AbstractAction(TypeP, TypeQ)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Actions_PlaySoundAction_Perform">Perform</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractAction_2_Perform">AbstractAction(TypeP, TypeQ).Perform(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#playsoundaction-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour_Actions">DOL.GS.Behaviour.Actions Namespace</a><br />