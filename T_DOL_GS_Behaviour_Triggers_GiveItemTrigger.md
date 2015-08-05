# GiveItemTrigger Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.Triggers.GiveItemTrigger"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractTrigger_2">DOL.GS.Behaviour.AbstractTrigger</a>(<a href="T_DOL_GS_GameNPC">GameNPC</a>, <a href="T_DOL_Database_ItemTemplate">ItemTemplate</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Behaviour.Triggers.GiveItemTrigger<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour_Triggers">DOL.GS.Behaviour.Triggers</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[TriggerAttribute(Global = true, TriggerType = eTriggerType.GiveItem, 
	DefaultValueK = eDefaultValueConstants.NPC)]
public class GiveItemTrigger : AbstractTrigger<GameNPC, ItemTemplate>
```

**VB**<br />
``` VB
<TriggerAttribute(Global := true, TriggerType := eTriggerType.GiveItem, 
	DefaultValueK := eDefaultValueConstants.NPC)>
Public Class GiveItemTrigger
	Inherits AbstractTrigger(Of GameNPC, ItemTemplate)
```

**C++**<br />
``` C++
[TriggerAttribute(Global = true, TriggerType = eTriggerType::GiveItem, 
	DefaultValueK = eDefaultValueConstants::NPC)]
public ref class GiveItemTrigger : public AbstractTrigger<GameNPC^, ItemTemplate^>
```

**F#**<br />
``` F#
[<TriggerAttribute(Global = true, TriggerType = eTriggerType.GiveItem, 
	DefaultValueK = eDefaultValueConstants.NPC)>]
type GiveItemTrigger =  
    class
        inherit AbstractTrigger<GameNPC, ItemTemplate>
    end
```

The GiveItemTrigger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger__cctor">GiveItemTrigger</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger__ctor">GiveItemTrigger(GameNPC, DOLEventHandler, GameNPC, ItemTemplate)</a></td><td>
Initializes a new instance of the GiveItemTrigger class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger__ctor_1">GiveItemTrigger(GameNPC, DOLEventHandler, Object, Object)</a></td><td>
Initializes a new instance of the GiveItemTrigger class</td></tr></table>&nbsp;
<a href="#giveitemtrigger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_I">I</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_K">K</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NotifyHandler">NotifyHandler</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_TriggerType">TriggerType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr></table>&nbsp;
<a href="#giveitemtrigger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger_Check">Check</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Check">AbstractTrigger(TypeK, TypeI).Check(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger_Register">Register</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Register">AbstractTrigger(TypeK, TypeI).Register()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_GiveItemTrigger_Unregister">Unregister</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Unregister">AbstractTrigger(TypeK, TypeI).Unregister()</a>.)</td></tr></table>&nbsp;
<a href="#giveitemtrigger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour_Triggers">DOL.GS.Behaviour.Triggers Namespace</a><br />