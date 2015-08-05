# WorldUpdateThread.IsTaskCompleted Method 
 

\[Missing <summary> documentation for "M:DOL.GS.WorldUpdateThread.IsTaskCompleted(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static bool IsTaskCompleted(
	GameClient client,
	IDictionary<GameClient, Tuple<long, Task, Region>> clientsUpdateTasks
)
```

**VB**<br />
``` VB
Private Shared Function IsTaskCompleted ( 
	client As GameClient,
	clientsUpdateTasks As IDictionary(Of GameClient, Tuple(Of Long, Task, Region))
) As Boolean
```

**C++**<br />
``` C++
private:
static bool IsTaskCompleted(
	GameClient^ client, 
	IDictionary<GameClient^, Tuple<long long, Task^, Region^>^>^ clientsUpdateTasks
)
```

**F#**<br />
``` F#
private static member IsTaskCompleted : 
        client : GameClient * 
        clientsUpdateTasks : IDictionary<GameClient, Tuple<int64, Task, Region>> -> bool 

```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.WorldUpdateThread.IsTaskCompleted(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}})"\]</dd><dt>clientsUpdateTasks</dt><dd>Type: System.Collections.Generic.IDictionary(<a href="T_DOL_GS_GameClient">GameClient</a>, Tuple(Int64, Task, <a href="T_DOL_GS_Region">Region</a>))<br />\[Missing <param name="clientsUpdateTasks"/> documentation for "M:DOL.GS.WorldUpdateThread.IsTaskCompleted(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}})"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.WorldUpdateThread.IsTaskCompleted(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}})"\]

## See Also


#### Reference
<a href="T_DOL_GS_WorldUpdateThread">WorldUpdateThread Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />