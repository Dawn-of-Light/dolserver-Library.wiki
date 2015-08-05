# LosMgrResponse Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.LosMgrResponse"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate void LosMgrResponse(
	GamePlayer checker,
	GameObject source,
	GameObject target,
	bool losOK,
	EventArgs args,
	PropertyCollection tempProperties
)
```

**VB**<br />
``` VB
Public Delegate Sub LosMgrResponse ( 
	checker As GamePlayer,
	source As GameObject,
	target As GameObject,
	losOK As Boolean,
	args As EventArgs,
	tempProperties As PropertyCollection
)
```

**C++**<br />
``` C++
public delegate void LosMgrResponse(
	GamePlayer^ checker, 
	GameObject^ source, 
	GameObject^ target, 
	bool losOK, 
	EventArgs^ args, 
	PropertyCollection^ tempProperties
)
```

**F#**<br />
``` F#
type LosMgrResponse = 
    delegate of 
        checker : GamePlayer * 
        source : GameObject * 
        target : GameObject * 
        losOK : bool * 
        args : EventArgs * 
        tempProperties : PropertyCollection -> unit
```


#### Parameters
&nbsp;<dl><dt>checker</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br /></dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br /></dd><dt>losOK</dt><dd>Type: System.Boolean<br /></dd><dt>args</dt><dd>Type: System.EventArgs<br /></dd><dt>tempProperties</dt><dd>Type: <a href="T_DOL_GS_PropertyCollection">DOL.GS.PropertyCollection</a><br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />