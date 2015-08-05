# GameTimer.TimeManager Class
 

\[Missing <summary> documentation for "T:DOL.GS.GameTimer.TimeManager"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.GameTimer.TimeManager<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public sealed class TimeManager
```

**VB**<br />
``` VB
Public NotInheritable Class TimeManager
```

**C++**<br />
``` C++
public ref class TimeManager sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type TimeManager =  class end
```

The GameTimer.TimeManager type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameTimer_TimeManager__cctor">GameTimer.TimeManager</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager__ctor">GameTimer.TimeManager</a></td><td>
Initializes a new instance of the GameTimer.TimeManager class</td></tr></table>&nbsp;
<a href="#gametimer.timemanager-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_ActiveTimers">ActiveTimers</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_CurrentTick">CurrentTick</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_CurrentTime">CurrentTime</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_InvokedCount">InvokedCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_MaxInterval">MaxInterval</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeManager_Running">Running</a></td><td /></tr></table>&nbsp;
<a href="#gametimer.timemanager-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_CheckChain">CheckChain</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_CountTimers">CountTimers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_GetStacktrace">GetStacktrace</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_InsertTimer">InsertTimer</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_RemoveTimer">RemoveTimer</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_RemoveTimerUnsafe">RemoveTimerUnsafe</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_Start">Start</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_Stop">Stop</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_TimeThread">TimeThread</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_TimeManager_ToString">ToString</a></td><td> (Overrides Object.ToString().)</td></tr></table>&nbsp;
<a href="#gametimer.timemanager-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_BUCKET_BITS">BUCKET_BITS</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_BUCKET_MASK">BUCKET_MASK</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_CACHE_BITS">CACHE_BITS</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_CACHE_MASK">CACHE_MASK</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_LONGTERM_BITS">LONGTERM_BITS</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_LONGTERM_MASK">LONGTERM_MASK</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_TABLE_BITS">TABLE_BITS</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_TABLE_MASK">TABLE_MASK</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TimeManager_TICK_MASK">TICK_MASK</a></td><td /></tr></table>&nbsp;
<a href="#gametimer.timemanager-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />