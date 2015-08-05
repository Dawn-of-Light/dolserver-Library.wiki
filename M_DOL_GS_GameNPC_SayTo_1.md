# GameNPC.SayTo Method (GamePlayer, String, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.GameNPC.SayTo(DOL.GS.GamePlayer,System.String,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SayTo(
	GamePlayer target,
	string message,
	bool announce = true
)
```

**VB**<br />
``` VB
Public Overridable Sub SayTo ( 
	target As GamePlayer,
	message As String,
	Optional announce As Boolean = true
)
```

**C++**<br />
``` C++
public:
virtual void SayTo(
	GamePlayer^ target, 
	String^ message, 
	bool announce = true
)
```

**F#**<br />
``` F#
abstract SayTo : 
        target : GamePlayer * 
        message : string * 
        ?announce : bool 
(* Defaults:
        let _announce = defaultArg announce true
*)
-> unit 
override SayTo : 
        target : GamePlayer * 
        message : string * 
        ?announce : bool 
(* Defaults:
        let _announce = defaultArg announce true
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.GameNPC.SayTo(DOL.GS.GamePlayer,System.String,System.Boolean)"\]</dd><dt>message</dt><dd>Type: System.String<br />\[Missing <param name="message"/> documentation for "M:DOL.GS.GameNPC.SayTo(DOL.GS.GamePlayer,System.String,System.Boolean)"\]</dd><dt>announce (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="announce"/> documentation for "M:DOL.GS.GameNPC.SayTo(DOL.GS.GamePlayer,System.String,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_GameNPC">GameNPC Class</a><br /><a href="Overload_DOL_GS_GameNPC_SayTo">SayTo Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />