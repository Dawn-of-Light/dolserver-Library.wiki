# ItemUsedTrigger Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.Triggers.ItemUsedTrigger"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_AbstractTrigger_2">DOL.GS.Behaviour.AbstractTrigger</a>(<a href="T_DOL_GS_Behaviour_Unused">Unused</a>, <a href="T_DOL_Database_ItemTemplate">ItemTemplate</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Behaviour.Triggers.ItemUsedTrigger<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour_Triggers">DOL.GS.Behaviour.Triggers</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[TriggerAttribute(TriggerType = eTriggerType.ItemUsed, DefaultValueI = eDefaultValueConstants.NPC)]
public class ItemUsedTrigger : AbstractTrigger<Unused, ItemTemplate>
```

**VB**<br />
``` VB
<TriggerAttribute(TriggerType := eTriggerType.ItemUsed, DefaultValueI := eDefaultValueConstants.NPC)>
Public Class ItemUsedTrigger
	Inherits AbstractTrigger(Of Unused, ItemTemplate)
```

**C++**<br />
``` C++
[TriggerAttribute(TriggerType = eTriggerType::ItemUsed, DefaultValueI = eDefaultValueConstants::NPC)]
public ref class ItemUsedTrigger : public AbstractTrigger<Unused^, ItemTemplate^>
```

**F#**<br />
``` F#
[<TriggerAttribute(TriggerType = eTriggerType.ItemUsed, DefaultValueI = eDefaultValueConstants.NPC)>]
type ItemUsedTrigger =  
    class
        inherit AbstractTrigger<Unused, ItemTemplate>
    end
```

The ItemUsedTrigger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger__cctor">ItemUsedTrigger</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger__ctor">ItemUsedTrigger(GameNPC, DOLEventHandler, ItemTemplate)</a></td><td>
Initializes a new instance of the ItemUsedTrigger class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger__ctor_1">ItemUsedTrigger(GameNPC, DOLEventHandler, Object, Object)</a></td><td>
Initializes a new instance of the ItemUsedTrigger class</td></tr></table>&nbsp;
<a href="#itemusedtrigger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_I">I</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_K">K</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NotifyHandler">NotifyHandler</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NPC">NPC</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_TriggerType">TriggerType</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr></table>&nbsp;
<a href="#itemusedtrigger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger_Check">Check</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Check">AbstractTrigger(TypeK, TypeI).Check(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_CheckParameter">CheckParameter</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_GetDefaultValue">GetDefaultValue</a></td><td> (Inherited from <a href="T_DOL_GS_Behaviour_AbstractTrigger_2">AbstractTrigger(TypeK, TypeI)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger_Register">Register</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Register">AbstractTrigger(TypeK, TypeI).Register()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_Triggers_ItemUsedTrigger_Unregister">Unregister</a></td><td> (Overrides <a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Unregister">AbstractTrigger(TypeK, TypeI).Unregister()</a>.)</td></tr></table>&nbsp;
<a href="#itemusedtrigger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour_Triggers">DOL.GS.Behaviour.Triggers Namespace</a><br />