# GameLivingEvent Class
 

\[Missing <summary> documentation for "T:DOL.Events.GameLivingEvent"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Events_DOLEvent">DOL.Events.DOLEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameObjectEvent">DOL.Events.GameObjectEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.Events.GameLivingEvent<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GameNPCEvent">DOL.Events.GameNPCEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Events_GamePlayerEvent">DOL.Events.GamePlayerEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_PermanentDjinn_EmoteEvent">DOL.GS.PermanentDjinn.EmoteEvent</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SummonedDjinn_DjinnEvent">DOL.GS.SummonedDjinn.DjinnEvent</a><br />
**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameLivingEvent : GameObjectEvent
```

**VB**<br />
``` VB
Public Class GameLivingEvent
	Inherits GameObjectEvent
```

**C++**<br />
``` C++
public ref class GameLivingEvent : public GameObjectEvent
```

**F#**<br />
``` F#
type GameLivingEvent =  
    class
        inherit GameObjectEvent
    end
```

The GameLivingEvent type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Events_GameLivingEvent__cctor">GameLivingEvent</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Events_GameLivingEvent__ctor">GameLivingEvent</a></td><td>
Initializes a new instance of the GameLivingEvent class</td></tr></table>&nbsp;
<a href="#gamelivingevent-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Events_DOLEvent_Name">Name</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gamelivingevent-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_GameLivingEvent_IsValidFor">IsValidFor</a></td><td> (Overrides <a href="M_DOL_Events_GameObjectEvent_IsValidFor">GameObjectEvent.IsValidFor(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Events_DOLEvent_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr></table>&nbsp;
<a href="#gamelivingevent-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_AttackedByEnemy">AttackedByEnemy</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_AttackFinished">AttackFinished</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CastFailed">CastFailed</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CastFinished">CastFinished</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CastStarting">CastStarting</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CastSucceeded">CastSucceeded</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CrowdControlExpired">CrowdControlExpired</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_CrowdControlled">CrowdControlled</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Dying">Dying</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_EnemyHealed">EnemyHealed</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_EnemyKilled">EnemyKilled</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_GainedBountyPoints">GainedBountyPoints</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_GainedExperience">GainedExperience</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_GainedRealmPoints">GainedRealmPoints</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_HealthChanged">HealthChanged</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Interrupted">Interrupted</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_InterruptExpired">InterruptExpired</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_LowHealth">LowHealth</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Events_DOLEvent_m_EventName">m_EventName</a></td><td> (Inherited from <a href="T_DOL_Events_DOLEvent">DOLEvent</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Moving">Moving</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_PetReleased">PetReleased</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_RegionChanging">RegionChanging</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Say">Say</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_SayReceive">SayReceive</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Timer">Timer</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Whisper">Whisper</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_WhisperReceive">WhisperReceive</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_Yell">Yell</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Events_GameLivingEvent_YellReceive">YellReceive</a></td><td /></tr></table>&nbsp;
<a href="#gamelivingevent-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Events">DOL.Events Namespace</a><br />