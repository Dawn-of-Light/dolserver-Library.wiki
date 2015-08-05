# ExecuteCommandEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_ExecuteCommandEventArgs">ExecuteCommandEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public ExecuteCommandEventArgs(
	GamePlayer source,
	ScriptMgr.GameCommand command,
	string[] pars
)
```

**VB**<br />
``` VB
Public Sub New ( 
	source As GamePlayer,
	command As ScriptMgr.GameCommand,
	pars As String()
)
```

**C++**<br />
``` C++
public:
ExecuteCommandEventArgs(
	GamePlayer^ source, 
	ScriptMgr.GameCommand^ command, 
	array<String^>^ pars
)
```

**F#**<br />
``` F#
new : 
        source : GamePlayer * 
        command : ScriptMgr.GameCommand * 
        pars : string[] -> ExecuteCommandEventArgs
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="source"/> documentation for "M:DOL.Events.ExecuteCommandEventArgs.#ctor(DOL.GS.GamePlayer,DOL.GS.ScriptMgr.GameCommand,System.String[])"\]</dd><dt>command</dt><dd>Type: <a href="T_DOL_GS_ScriptMgr_GameCommand">DOL.GS.ScriptMgr.GameCommand</a><br />\[Missing <param name="command"/> documentation for "M:DOL.Events.ExecuteCommandEventArgs.#ctor(DOL.GS.GamePlayer,DOL.GS.ScriptMgr.GameCommand,System.String[])"\]</dd><dt>pars</dt><dd>Type: System.String[]<br />\[Missing <param name="pars"/> documentation for "M:DOL.Events.ExecuteCommandEventArgs.#ctor(DOL.GS.GamePlayer,DOL.GS.ScriptMgr.GameCommand,System.String[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_ExecuteCommandEventArgs">ExecuteCommandEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />