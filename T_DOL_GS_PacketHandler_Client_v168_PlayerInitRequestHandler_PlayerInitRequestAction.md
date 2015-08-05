# PlayerInitRequestHandler.PlayerInitRequestAction Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.PlayerInitRequestHandler.PlayerInitRequestAction"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_GameTimer">DOL.GS.GameTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_RegionAction">DOL.GS.RegionAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.PlayerInitRequestHandler.PlayerInitRequestAction<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected class PlayerInitRequestAction : RegionAction
```

**VB**<br />
``` VB
Protected Class PlayerInitRequestAction
	Inherits RegionAction
```

**C++**<br />
``` C++
protected ref class PlayerInitRequestAction : public RegionAction
```

**F#**<br />
``` F#
type PlayerInitRequestAction =  
    class
        inherit RegionAction
    end
```

The PlayerInitRequestHandler.PlayerInitRequestAction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction__ctor">PlayerInitRequestHandler.PlayerInitRequestAction</a></td><td>
Initializes a new instance of the PlayerInitRequestHandler.PlayerInitRequestAction class</td></tr></table>&nbsp;
<a href="#playerinitrequesthandler.playerinitrequestaction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_Interval">Interval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_IsAlive">IsAlive</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_MaxInterval">MaxInterval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeUntilElapsed">TimeUntilElapsed</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr></table>&nbsp;
<a href="#playerinitrequesthandler.playerinitrequestaction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_CheckBGLevelCapForPlayerAndMoveIfNecessary">CheckBGLevelCapForPlayerAndMoveIfNecessary</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_CheckIfPlayerLogsNearEnemyKeepAndMoveIfNecessary">CheckIfPlayerLogsNearEnemyKeepAndMoveIfNecessary</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_NotifyFriendsOfLoginIfNotAnonymous">NotifyFriendsOfLoginIfNotAnonymous</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_OnTick">OnTick</a></td><td> (Overrides <a href="M_DOL_GS_GameTimer_OnTick">GameTimer.OnTick()</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_SendGuildMessagesToPlayer">SendGuildMessagesToPlayer</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_SendHouseRentRemindersToPlayer">SendHouseRentRemindersToPlayer</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_SendMessageAndMoveToSafeLocation">SendMessageAndMoveToSafeLocation</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerInitRequestHandler_PlayerInitRequestAction_SendMobsAndMobEquipmentToPlayer">SendMobsAndMobEquipmentToPlayer</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Start">Start</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionAction_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_RegionAction">RegionAction</a>.)</td></tr></table>&nbsp;
<a href="#playerinitrequesthandler.playerinitrequestaction-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_RegionAction_m_actionSource">m_actionSource</a></td><td> (Inherited from <a href="T_DOL_GS_RegionAction">RegionAction</a>.)</td></tr></table>&nbsp;
<a href="#playerinitrequesthandler.playerinitrequestaction-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />