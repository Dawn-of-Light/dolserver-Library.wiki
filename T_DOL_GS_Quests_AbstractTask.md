# AbstractTask Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.AbstractTask"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Quests.AbstractTask<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_CraftTask">DOL.GS.Quests.CraftTask</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_KillTask">DOL.GS.Quests.KillTask</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_MoneyTask">DOL.GS.Quests.MoneyTask</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class AbstractTask
```

**VB**<br />
``` VB
Public Class AbstractTask
```

**C++**<br />
``` C++
public ref class AbstractTask
```

**F#**<br />
``` F#
type AbstractTask =  class end
```

The AbstractTask type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask__cctor">AbstractTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask__ctor">AbstractTask(GamePlayer)</a></td><td>
Initializes a new instance of the AbstractTask class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask__ctor_1">AbstractTask(GamePlayer, DBTask)</a></td><td>
Initializes a new instance of the AbstractTask class</td></tr></table>&nbsp;
<a href="#abstracttask-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_Description">Description</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_ItemName">ItemName</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RecieverName">RecieverName</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RewardItems">RewardItems</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RewardMoney">RewardMoney</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_RewardXP">RewardXP</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TaskActive">TaskActive</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TasksDone">TasksDone</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractTask_TimeOut">TimeOut</a></td><td /></tr></table>&nbsp;
<a href="#abstracttask-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask_CheckAvailability">CheckAvailability(GamePlayer, GameLiving)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask_CheckAvailability_1">CheckAvailability(GamePlayer, GameLiving, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_CheckTaskExpired">CheckTaskExpired</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_DeleteFromDatabase">DeleteFromDatabase</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ExpireTask">ExpireTask</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_FinishTask">FinishTask</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask_GenerateItem">GenerateItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_GetCustomProperty">GetCustomProperty</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask_LoadFromDatabase">LoadFromDatabase</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Quests_AbstractTask_MaxTasksDone">MaxTasksDone</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_Notify">Notify</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_ParseCustomProperties">ParseCustomProperties</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_RemoveCustomProperty">RemoveCustomProperty</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveCustomProperties">SaveCustomProperties</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SaveIntoDatabase">SaveIntoDatabase</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractTask_SetCustomProperty">SetCustomProperty</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#abstracttask-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_AbstractTask_CHANCE">CHANCE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_AbstractTask_CHECK_TASK_DELAY">CHECK_TASK_DELAY</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_AbstractTask_CHECK_TASK_TICK">CHECK_TASK_TICK</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_AbstractTask_ITEM_NAME">ITEM_NAME</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_customProperties">m_customProperties</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractTask_m_taskPlayer">m_taskPlayer</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Quests_AbstractTask_RECIEVER_NAME">RECIEVER_NAME</a></td><td /></tr></table>&nbsp;
<a href="#abstracttask-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />