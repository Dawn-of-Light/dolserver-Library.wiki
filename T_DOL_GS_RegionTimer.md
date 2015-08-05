# RegionTimer Class
 

\[Missing <summary> documentation for "T:DOL.GS.RegionTimer"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_GameTimer">DOL.GS.GameTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.RegionTimer<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public sealed class RegionTimer : GameTimer
```

**VB**<br />
``` VB
Public NotInheritable Class RegionTimer
	Inherits GameTimer
```

**C++**<br />
``` C++
public ref class RegionTimer sealed : public GameTimer
```

**F#**<br />
``` F#
[<SealedAttribute>]
type RegionTimer =  
    class
        inherit GameTimer
    end
```

The RegionTimer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimer__ctor">RegionTimer(GameObject)</a></td><td>
Initializes a new instance of the RegionTimer class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimer__ctor_3">RegionTimer(GameTimer.TimeManager)</a></td><td>
Initializes a new instance of the RegionTimer class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimer__ctor_1">RegionTimer(GameObject, RegionTimerCallback)</a></td><td>
Initializes a new instance of the RegionTimer class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimer__ctor_2">RegionTimer(GameObject, RegionTimerCallback, Int32)</a></td><td>
Initializes a new instance of the RegionTimer class</td></tr></table>&nbsp;
<a href="#regiontimer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RegionTimer_Callback">Callback</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_Interval">Interval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_IsAlive">IsAlive</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_MaxInterval">MaxInterval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RegionTimer_Owner">Owner</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RegionTimer_Properties">Properties</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeUntilElapsed">TimeUntilElapsed</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr></table>&nbsp;
<a href="#regiontimer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_RegionTimer_OnTick">OnTick</a></td><td> (Overrides <a href="M_DOL_GS_GameTimer_OnTick">GameTimer.OnTick()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Start">Start</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimer_ToString">ToString</a></td><td> (Overrides <a href="M_DOL_GS_GameTimer_ToString">GameTimer.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#regiontimer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />