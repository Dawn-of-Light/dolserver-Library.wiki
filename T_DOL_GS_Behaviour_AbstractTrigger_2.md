# AbstractTrigger(*TypeK*, *TypeI*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.AbstractTrigger`2"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractTrigger(TypeK, TypeI)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class AbstractTrigger<TypeK, TypeI> : IBehaviourTrigger

```

**VB**<br />
``` VB
Public MustInherit Class AbstractTrigger(Of TypeK, TypeI)
	Implements IBehaviourTrigger
```

**C++**<br />
``` C++
generic<typename TypeK, typename TypeI>
public ref class AbstractTrigger abstract : IBehaviourTrigger
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type AbstractTrigger<'TypeK, 'TypeI> =  
    class
        interface IBehaviourTrigger
    end
```


#### Type Parameters
&nbsp;<dl><dt>TypeK</dt><dd>\[Missing <typeparam name="TypeK"/> documentation for "T:DOL.GS.Behaviour.AbstractTrigger`2"\]</dd><dt>TypeI</dt><dd>\[Missing <typeparam name="TypeI"/> documentation for "T:DOL.GS.Behaviour.AbstractTrigger`2"\]</dd></dl>&nbsp;
The AbstractTrigger(TypeK, TypeI) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2__cctor">AbstractTrigger(TypeK, TypeI)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2__ctor">AbstractTrigger(TypeK, TypeI)(GameLiving, DOLEventHandler, eTriggerType)</a></td><td>
Initializes a new instance of the AbstractTrigger(TypeK, TypeI) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2__ctor_1">AbstractTrigger(TypeK, TypeI)(GameLiving, DOLEventHandler, eTriggerType, Object, Object)</a></td><td>
Initializes a new instance of the AbstractTrigger(TypeK, TypeI) class</td></tr></table>&nbsp;
<a href="#abstracttrigger(*typek*,-*typei*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_I">I</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_K">K</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NotifyHandler">NotifyHandler</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_NPC">NPC</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractTrigger_2_TriggerType">TriggerType</a></td><td /></tr></table>&nbsp;
<a href="#abstracttrigger(*typek*,-*typei*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Check">Check</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_CheckParameter">CheckParameter</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_GetDefaultValue">GetDefaultValue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Register">Register</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractTrigger_2_Unregister">Unregister</a></td><td /></tr></table>&nbsp;
<a href="#abstracttrigger(*typek*,-*typei*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractTrigger(TypeK, TypeI)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_EnemyDyingTrigger">DOL.GS.Behaviour.Triggers.EnemyDyingTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_EnemyKilledTrigger">DOL.GS.Behaviour.Triggers.EnemyKilledTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_EnterAreaTrigger">DOL.GS.Behaviour.Triggers.EnterAreaTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_GiveItemTrigger">DOL.GS.Behaviour.Triggers.GiveItemTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_InteractTrigger">DOL.GS.Behaviour.Triggers.InteractTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_ItemUsedTrigger">DOL.GS.Behaviour.Triggers.ItemUsedTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_LeaveAreaTrigger">DOL.GS.Behaviour.Triggers.LeaveAreaTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_PlayerKilledTrigger">DOL.GS.Behaviour.Triggers.PlayerKilledTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_TimerTrigger">DOL.GS.Behaviour.Triggers.TimerTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Triggers_WhisperTrigger">DOL.GS.Behaviour.Triggers.WhisperTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Triggers_AbortQuestTrigger">DOL.GS.Quests.Triggers.AbortQuestTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Triggers_AcceptQuestTrigger">DOL.GS.Quests.Triggers.AcceptQuestTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Triggers_ContinueQuestTrigger">DOL.GS.Quests.Triggers.ContinueQuestTrigger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Triggers_DeclineQuestTrigger">DOL.GS.Quests.Triggers.DeclineQuestTrigger</a><br />