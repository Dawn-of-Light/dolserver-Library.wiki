# CraftTask Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.CraftTask"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Quests_AbstractTask">DOL.GS.Quests.AbstractTask</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Quests.CraftTask<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class CraftTask : AbstractTask
```

**VB**<br />
``` VB
Public Class CraftTask
	Inherits AbstractTask
```

**C++**<br />
``` C++
public ref class CraftTask : public AbstractTask
```

**F#**<br />
``` F#
type CraftTask =  
    class
        inherit AbstractTask
    end
```

The CraftTask type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_CraftTask__cctor">CraftTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CraftTask__ctor">CraftTask(GamePlayer)</a></td><td>
Initializes a new instance of the CraftTask class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CraftTask__ctor_1">CraftTask(GamePlayer, DBTask)</a></td><td>
Initializes a new instance of the CraftTask class</td></tr></table>&nbsp;
<a href="#crafttask-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CraftTask_Description">Description</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_Description">AbstractTask.Description</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_ItemName">ItemName</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CraftTask_Name">Name</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_Name">AbstractTask.Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RecieverName">RecieverName</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CraftTask_RecieverZone">RecieverZone</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CraftTask_RewardItems">RewardItems</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_RewardItems">AbstractTask.RewardItems</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CraftTask_RewardMoney">RewardMoney</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractTask_RewardMoney">AbstractTask.RewardMoney</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RewardXP">RewardXP</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TaskActive">TaskActive</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TasksDone">TasksDone</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TimeOut">TimeOut</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr></table>&nbsp;
<a href="#crafttask-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_CraftTask_BuildTask">BuildTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_CraftTask_CheckAvailability">CheckAvailability</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_CheckTaskExpired">CheckTaskExpired</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_DeleteFromDatabase">DeleteFromDatabase</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ExpireTask">ExpireTask</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CraftTask_FinishTask">FinishTask</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractTask_FinishTask">AbstractTask.FinishTask()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_CraftTask_GenerateNPCItem">GenerateNPCItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_GetCustomProperty">GetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_CraftTask_GetRandomNPC">GetRandomNPC</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CraftTask_Notify">Notify</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractTask_Notify">AbstractTask.Notify(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ParseCustomProperties">ParseCustomProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_RemoveCustomProperty">RemoveCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveCustomProperties">SaveCustomProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveIntoDatabase">SaveIntoDatabase</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SetCustomProperty">SetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CraftTask_SetRewardMoney">SetRewardMoney</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#crafttask-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_CraftTask_log">log</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_customProperties">m_customProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_taskPlayer">m_taskPlayer</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractTask">AbstractTask</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_CraftTask_RECIEVER_ZONE">RECIEVER_ZONE</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_CraftTask_RewardMoneyRatio">RewardMoneyRatio</a></td><td /></tr></table>&nbsp;
<a href="#crafttask-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />