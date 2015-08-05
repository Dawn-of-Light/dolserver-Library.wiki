# AbstractAction(*TypeP*, *TypeQ*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.AbstractAction`2"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractAction(TypeP, TypeQ)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class AbstractAction<TypeP, TypeQ> : IBehaviourAction

```

**VB**<br />
``` VB
Public MustInherit Class AbstractAction(Of TypeP, TypeQ)
	Implements IBehaviourAction
```

**C++**<br />
``` C++
generic<typename TypeP, typename TypeQ>
public ref class AbstractAction abstract : IBehaviourAction
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type AbstractAction<'TypeP, 'TypeQ> =  
    class
        interface IBehaviourAction
    end
```


#### Type Parameters
&nbsp;<dl><dt>TypeP</dt><dd>\[Missing <typeparam name="TypeP"/> documentation for "T:DOL.GS.Behaviour.AbstractAction`2"\]</dd><dt>TypeQ</dt><dd>\[Missing <typeparam name="TypeQ"/> documentation for "T:DOL.GS.Behaviour.AbstractAction`2"\]</dd></dl>&nbsp;
The AbstractAction(TypeP, TypeQ) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2__cctor">AbstractAction(TypeP, TypeQ)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2__ctor">AbstractAction(TypeP, TypeQ)(GameNPC, eActionType)</a></td><td>
Initializes a new instance of the AbstractAction(TypeP, TypeQ) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2__ctor_1">AbstractAction(TypeP, TypeQ)(GameNPC, eActionType, Object, Object)</a></td><td>
Initializes a new instance of the AbstractAction(TypeP, TypeQ) class</td></tr></table>&nbsp;
<a href="#abstractaction(*typep*,-*typeq*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_ActionType">ActionType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_NPC">NPC</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_P">P</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractAction_2_Q">Q</a></td><td /></tr></table>&nbsp;
<a href="#abstractaction(*typep*,-*typeq*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_CheckParameter">CheckParameter</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_GetDefaultValue">GetDefaultValue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractAction_2_Perform">Perform</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#abstractaction(*typep*,-*typeq*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractAction(TypeP, TypeQ)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_AnimationAction">DOL.GS.Behaviour.Actions.AnimationAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_AttackAction">DOL.GS.Behaviour.Actions.AttackAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_CustomDialogAction">DOL.GS.Behaviour.Actions.CustomDialogAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_CustomTimerAction">DOL.GS.Behaviour.Actions.CustomTimerAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_DestroyItemAction">DOL.GS.Behaviour.Actions.DestroyItemAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_DropItemAction">DOL.GS.Behaviour.Actions.DropItemAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_GiveGoldAction">DOL.GS.Behaviour.Actions.GiveGoldAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_GiveItemAction">DOL.GS.Behaviour.Actions.GiveItemAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_GiveXPAction">DOL.GS.Behaviour.Actions.GiveXPAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_MessageAction">DOL.GS.Behaviour.Actions.MessageAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_MonsterSpawnAction">DOL.GS.Behaviour.Actions.MonsterSpawnAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_MonsterUnspawnAction">DOL.GS.Behaviour.Actions.MonsterUnspawnAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_MoveToAction">DOL.GS.Behaviour.Actions.MoveToAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_PlaySoundAction">DOL.GS.Behaviour.Actions.PlaySoundAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_ReplaceItemAction">DOL.GS.Behaviour.Actions.ReplaceItemAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_SetGuildNameAction">DOL.GS.Behaviour.Actions.SetGuildNameAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_SetMonsterPathAction">DOL.GS.Behaviour.Actions.SetMonsterPathAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TakeGoldAction">DOL.GS.Behaviour.Actions.TakeGoldAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TakeItemAction">DOL.GS.Behaviour.Actions.TakeItemAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TalkAction">DOL.GS.Behaviour.Actions.TalkAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TeleportAction">DOL.GS.Behaviour.Actions.TeleportAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TimerAction">DOL.GS.Behaviour.Actions.TimerAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_TrainerWindowAction">DOL.GS.Behaviour.Actions.TrainerWindowAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_WalkToAction">DOL.GS.Behaviour.Actions.WalkToAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_WalkToSpawnAction">DOL.GS.Behaviour.Actions.WalkToSpawnAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Actions_WhisperAction">DOL.GS.Behaviour.Actions.WhisperAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_AbortQuestAction">DOL.GS.Quests.Actions.AbortQuestAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_FinishQuestAction">DOL.GS.Quests.Actions.FinishQuestAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_GiveQuestAction">DOL.GS.Quests.Actions.GiveQuestAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_IncreaseQuestStepAction">DOL.GS.Quests.Actions.IncreaseQuestStepAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_OfferQuestAbortAction">DOL.GS.Quests.Actions.OfferQuestAbortAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_OfferQuestAction">DOL.GS.Quests.Actions.OfferQuestAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Actions_SetQuestStepAction">DOL.GS.Quests.Actions.SetQuestStepAction</a><br />