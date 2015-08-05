# WorldUpdateThread.StartPlayerUpdateTask Method 
 

\[Missing <summary> documentation for "M:DOL.GS.WorldUpdateThread.StartPlayerUpdateTask(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}},System.Int64)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static bool StartPlayerUpdateTask(
	GameClient client,
	IDictionary<GameClient, Tuple<long, Task, Region>> clientsUpdateTasks,
	long begin
)
```

**VB**<br />
``` VB
Private Shared Function StartPlayerUpdateTask ( 
	client As GameClient,
	clientsUpdateTasks As IDictionary(Of GameClient, Tuple(Of Long, Task, Region)),
	begin As Long
) As Boolean
```

**C++**<br />
``` C++
private:
static bool StartPlayerUpdateTask(
	GameClient^ client, 
	IDictionary<GameClient^, Tuple<long long, Task^, Region^>^>^ clientsUpdateTasks, 
	long long begin
)
```

**F#**<br />
``` F#
private static member StartPlayerUpdateTask : 
        client : GameClient * 
        clientsUpdateTasks : IDictionary<GameClient, Tuple<int64, Task, Region>> * 
        begin : int64 -> bool 

```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.WorldUpdateThread.StartPlayerUpdateTask(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}},System.Int64)"\]</dd><dt>clientsUpdateTasks</dt><dd>Type: System.Collections.Generic.IDictionary(<a href="T_DOL_GS_GameClient">GameClient</a>, Tuple(Int64, Task, <a href="T_DOL_GS_Region">Region</a>))<br />\[Missing <param name="clientsUpdateTasks"/> documentation for "M:DOL.GS.WorldUpdateThread.StartPlayerUpdateTask(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}},System.Int64)"\]</dd><dt>begin</dt><dd>Type: System.Int64<br />\[Missing <param name="begin"/> documentation for "M:DOL.GS.WorldUpdateThread.StartPlayerUpdateTask(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}},System.Int64)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.WorldUpdateThread.StartPlayerUpdateTask(DOL.GS.GameClient,System.Collections.Generic.IDictionary{DOL.GS.GameClient,System.Tuple{System.Int64,System.Threading.Tasks.Task,DOL.GS.Region}},System.Int64)"\]

## See Also


#### Reference
<a href="T_DOL_GS_WorldUpdateThread">WorldUpdateThread Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />