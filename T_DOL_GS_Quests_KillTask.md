# KillTask Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.KillTask"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Quests_AbstractTask">DOL.GS.Quests.AbstractTask</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Quests.KillTask<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class KillTask : AbstractTask
```

**VB**<br />
``` VB
Public Class KillTask
	Inherits AbstractTask
```

**C++**<br />
``` C++
public ref class KillTask : public AbstractTask
```

**F#**<br />
``` F#
type KillTask =  
    class
        inherit AbstractTask
    end
```

The KillTask type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask__cctor">KillTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_KillTask__ctor">KillTask(GamePlayer)</a></td><td>
Initializes a new instance of the KillTask class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_KillTask__ctor_1">KillTask(GamePlayer, DBTask)</a></td><td>
Initializes a new instance of the KillTask class</td></tr></table>&nbsp;
<a href="#killtask-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_Description">Description</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_Description">AbstractTask.Description</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_ItemIndex">ItemIndex</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_ItemName">ItemName</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_ItemName">AbstractTask.ItemName</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_MobName">MobName</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_Name">Name</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_Name">AbstractTask.Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RecieverName">RecieverName</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_RewardItems">RewardItems</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_RewardItems">AbstractTask.RewardItems</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_KillTask_RewardMoney">RewardMoney</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_RewardMoney">AbstractTask.RewardMoney</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RewardXP">RewardXP</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TaskActive">TaskActive</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TasksDone">TasksDone</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TimeOut">TimeOut</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr></table>&nbsp;
<a href="#killtask-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask_BuildTask">BuildTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask_CheckAvailability">CheckAvailability</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask_CheckNamedGuard">CheckNamedGuard</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_CheckTaskExpired">CheckTaskExpired</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_DeleteFromDatabase">DeleteFromDatabase</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ExpireTask">ExpireTask</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_KillTask_FinishTask">FinishTask</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractTask_FinishTask">AbstractTask.FinishTask()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_GetCustomProperty">GetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask_GetDirectionFromHeading">GetDirectionFromHeading</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_KillTask_GetRandomMob">GetRandomMob</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_KillTask_Notify">Notify</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractTask_Notify">AbstractTask.Notify(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ParseCustomProperties">ParseCustomProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_RemoveCustomProperty">RemoveCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveCustomProperties">SaveCustomProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveIntoDatabase">SaveIntoDatabase</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SetCustomProperty">SetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#killtask-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_KillTask_CHANCE">CHANCE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_KillTask_ITEM_INDEX">ITEM_INDEX</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_customProperties">m_customProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_taskPlayer">m_taskPlayer</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_KillTask_MOB_NAME">MOB_NAME</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_KillTask_MobKilled">MobKilled</a></td><td /></tr></table>&nbsp;
<a href="#killtask-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />