# LosCheckMgr.LosCheckVincinity Method (GameObject, GameObject, IDOLEventHandler, Boolean, Int32)
 

\[Missing <summary> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public void LosCheckVincinity(
	GameObject source,
	GameObject target,
	IDOLEventHandler notifier,
	bool cached = true,
	int timeout = 0
)
```

**VB**<br />
``` VB
Public Sub LosCheckVincinity ( 
	source As GameObject,
	target As GameObject,
	notifier As IDOLEventHandler,
	Optional cached As Boolean = true,
	Optional timeout As Integer = 0
)
```

**C++**<br />
``` C++
public:
void LosCheckVincinity(
	GameObject^ source, 
	GameObject^ target, 
	IDOLEventHandler^ notifier, 
	bool cached = true, 
	int timeout = 0
)
```

**F#**<br />
``` F#
member LosCheckVincinity : 
        source : GameObject * 
        target : GameObject * 
        notifier : IDOLEventHandler * 
        ?cached : bool * 
        ?timeout : int 
(* Defaults:
        let _cached = defaultArg cached true
        let _timeout = defaultArg timeout 0
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]</dd><dt>notifier</dt><dd>Type: <a href="T_DOL_Events_IDOLEventHandler">DOL.Events.IDOLEventHandler</a><br />\[Missing <param name="notifier"/> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]</dd><dt>cached (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="cached"/> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]</dd><dt>timeout (Optional)</dt><dd>Type: System.Int32<br />\[Missing <param name="timeout"/> documentation for "M:DOL.GS.LosCheckMgr.LosCheckVincinity(DOL.GS.GameObject,DOL.GS.GameObject,DOL.Events.IDOLEventHandler,System.Boolean,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="Overload_DOL_GS_LosCheckMgr_LosCheckVincinity">LosCheckVincinity Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />