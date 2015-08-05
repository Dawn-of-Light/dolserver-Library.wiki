# GameNPCEvent Class
 

\[Missing <summary> documentation for "T:DOL.Events.GameNPCEvent"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Events_DOLEvent">DOL.Events.DOLEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameObjectEvent">DOL.Events.GameObjectEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameLivingEvent">DOL.Events.GameLivingEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.Events.GameNPCEvent<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameTrainerEvent">DOL.Events.GameTrainerEvent</a><br />
**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameNPCEvent : GameLivingEvent
```

**VB**<br />
``` VB
Public Class GameNPCEvent
	Inherits GameLivingEvent
```

**C++**<br />
``` C++
public ref class GameNPCEvent : public GameLivingEvent
```

**F#**<br />
``` F#
type GameNPCEvent =  
    class
        inherit GameLivingEvent
    end
```

The GameNPCEvent type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Events_GameNPCEvent__cctor">GameNPCEvent</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Events_GameNPCEvent__ctor">GameNPCEvent</a></td><td>
Initializes a new instance of the GameNPCEvent class</td></tr></table>&nbsp;
<a href="#gamenpcevent-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Events_DOLEvent_Name">Name</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gamenpcevent-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_GameNPCEvent_IsValidFor">IsValidFor</a></td><td> (Overrides <a href="M_DOL_Events_GameLivingEvent_IsValidFor">GameLivingEvent.IsValidFor(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_DOLEvent_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gamenpcevent-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_ArriveAtSpawnPoint">ArriveAtSpawnPoint</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_ArriveAtTarget">ArriveAtTarget</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_CloseToTarget">CloseToTarget</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_FollowLostTarget">FollowLostTarget</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Events_DOLEvent_m_EventName">m_EventName</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_OnAICallback">OnAICallback</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_OutOfTetherRange">OutOfTetherRange</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_PathMoveEnds">PathMoveEnds</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_PathMoveStarts">PathMoveStarts</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_PetLost">PetLost</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_PetSpell">PetSpell</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_RiderDismount">RiderDismount</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_RiderMount">RiderMount</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_SwitchedTarget">SwitchedTarget</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_TurnTo">TurnTo</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_TurnToHeading">TurnToHeading</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_Walk">Walk</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameNPCEvent_WalkTo">WalkTo</a></td><td /></tr></table>&nbsp;
<a href="#gamenpcevent-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Events">DOL.Events Namespace</a><br />