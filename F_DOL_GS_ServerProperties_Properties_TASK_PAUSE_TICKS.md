# Properties.TASK_PAUSE_TICKS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.TASK_PAUSE_TICKS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "task_pause_ticks", "Time player must wait after failed task check to get new chance for a task, in milliseconds", 
	300000)]
public static int TASK_PAUSE_TICKS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "task_pause_ticks", "Time player must wait after failed task check to get new chance for a task, in milliseconds", 
	300000)>
Public Shared TASK_PAUSE_TICKS As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"task_pause_ticks", L"Time player must wait after failed task check to get new chance for a task, in milliseconds", 
	300000)]
static int TASK_PAUSE_TICKS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "task_pause_ticks", "Time player must wait after failed task check to get new chance for a task, in milliseconds", 
	300000)>]
static val mutable TASK_PAUSE_TICKS: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />