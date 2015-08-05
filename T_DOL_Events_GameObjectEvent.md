# GameObjectEvent Class
 

\[Missing <summary> documentation for "T:DOL.Events.GameObjectEvent"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Events_DOLEvent">DOL.Events.DOLEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Events.GameObjectEvent<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameLivingEvent">DOL.Events.GameLivingEvent</a><br />
**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameObjectEvent : DOLEvent
```

**VB**<br />
``` VB
Public Class GameObjectEvent
	Inherits DOLEvent
```

**C++**<br />
``` C++
public ref class GameObjectEvent : public DOLEvent
```

**F#**<br />
``` F#
type GameObjectEvent =  
    class
        inherit DOLEvent
    end
```

The GameObjectEvent type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Events_GameObjectEvent__cctor">GameObjectEvent</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Events_GameObjectEvent__ctor">GameObjectEvent</a></td><td>
Initializes a new instance of the GameObjectEvent class</td></tr></table>&nbsp;
<a href="#gameobjectevent-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Events_DOLEvent_Name">Name</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gameobjectevent-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_GameObjectEvent_IsValidFor">IsValidFor</a></td><td> (Overrides <a href="M_DOL_Events_DOLEvent_IsValidFor">DOLEvent.IsValidFor(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_DOLEvent_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gameobjectevent-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_AddToWorld">AddToWorld</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_Delete">Delete</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_FinishedLosCheck">FinishedLosCheck</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_Interact">Interact</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_InteractFailed">InteractFailed</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_InteractWith">InteractWith</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Events_DOLEvent_m_EventName">m_EventName</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_MoveTo">MoveTo</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_ReceiveItem">ReceiveItem</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_ReceiveMoney">ReceiveMoney</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_RemoveFromWorld">RemoveFromWorld</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameObjectEvent_TakeDamage">TakeDamage</a></td><td /></tr></table>&nbsp;
<a href="#gameobjectevent-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Events">DOL.Events Namespace</a><br />