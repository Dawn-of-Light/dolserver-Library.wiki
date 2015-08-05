# RegionTimersResynch.RegionTimerHandler Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.GameEvents.RegionTimersResynch.RegionTimerHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate void RegionTimerHandler(
	GameTimer.TimeManager RestartedTimer,
	long SyncTime
)
```

**VB**<br />
``` VB
Public Delegate Sub RegionTimerHandler ( 
	RestartedTimer As GameTimer.TimeManager,
	SyncTime As Long
)
```

**C++**<br />
``` C++
public delegate void RegionTimerHandler(
	GameTimer.TimeManager^ RestartedTimer, 
	long long SyncTime
)
```

**F#**<br />
``` F#
type RegionTimerHandler = 
    delegate of 
        RestartedTimer : GameTimer.TimeManager * 
        SyncTime : int64 -> unit
```


#### Parameters
&nbsp;<dl><dt>RestartedTimer</dt><dd>Type: <a href="T_DOL_GS_GameTimer_TimeManager">DOL.GS.GameTimer.TimeManager</a><br /></dd><dt>SyncTime</dt><dd>Type: System.Int64<br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents Namespace</a><br />