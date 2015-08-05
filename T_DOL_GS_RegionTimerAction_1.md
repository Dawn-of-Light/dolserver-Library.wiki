# RegionTimerAction(*T*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.RegionTimerAction`1"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_GameTimer">DOL.GS.GameTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.RegionTimerAction(T)<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class RegionTimerAction<T> : GameTimer
where T : GameObject

```

**VB**<br />
``` VB
Public Class RegionTimerAction(Of T As GameObject)
	Inherits GameTimer
```

**C++**<br />
``` C++
generic<typename T>
where T : GameObject
public ref class RegionTimerAction : public GameTimer
```

**F#**<br />
``` F#
type RegionTimerAction<'T when 'T : GameObject> =  
    class
        inherit GameTimer
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:DOL.GS.RegionTimerAction`1"\]</dd></dl>&nbsp;
The RegionTimerAction(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1__ctor">RegionTimerAction(T)(T)</a></td><td>
Initializes a new instance of the RegionTimerAction(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1__ctor_1">RegionTimerAction(T)(T, Action(T))</a></td><td>
Initializes a new instance of the RegionTimerAction(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1__ctor_2">RegionTimerAction(T)(T, Func(T, Int32))</a></td><td>
Initializes a new instance of the RegionTimerAction(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1__ctor_3">RegionTimerAction(T)(T, Int32, Action(T))</a></td><td>
Initializes a new instance of the RegionTimerAction(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1__ctor_4">RegionTimerAction(T)(T, Int32, Func(T, Int32))</a></td><td>
Initializes a new instance of the RegionTimerAction(T) class</td></tr></table>&nbsp;
<a href="#regiontimeraction(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_Interval">Interval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_IsAlive">IsAlive</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_MaxInterval">MaxInterval</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RegionTimerAction_1_OnTickEvent">OnTickEvent</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeUntilElapsed">TimeUntilElapsed</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr></table>&nbsp;
<a href="#regiontimeraction(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_RegionTimerAction_1_OnTick">OnTick</a></td><td> (Overrides <a href="M_DOL_GS_GameTimer_OnTick">GameTimer.OnTick()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RegionTimerAction_1_Start">Start</a></td><td> (Overrides <a href="M_DOL_GS_GameTimer_Start">GameTimer.Start(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_GameTimer">GameTimer</a>.)</td></tr></table>&nbsp;
<a href="#regiontimeraction(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />