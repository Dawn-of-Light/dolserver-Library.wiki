# LosCheckMgr.NotifyObjects Method 
 

\[Missing <summary> documentation for "M:DOL.GS.LosCheckMgr.NotifyObjects(System.Collections.Generic.IList{DOL.Events.IDOLEventHandler},DOL.GS.GamePlayer,DOL.GS.LosCheckData)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static void NotifyObjects(
	IList<IDOLEventHandler> notifiers,
	GamePlayer player,
	LosCheckData data
)
```

**VB**<br />
``` VB
Private Shared Sub NotifyObjects ( 
	notifiers As IList(Of IDOLEventHandler),
	player As GamePlayer,
	data As LosCheckData
)
```

**C++**<br />
``` C++
private:
static void NotifyObjects(
	IList<IDOLEventHandler^>^ notifiers, 
	GamePlayer^ player, 
	LosCheckData^ data
)
```

**F#**<br />
``` F#
private static member NotifyObjects : 
        notifiers : IList<IDOLEventHandler> * 
        player : GamePlayer * 
        data : LosCheckData -> unit 

```


#### Parameters
&nbsp;<dl><dt>notifiers</dt><dd>Type: System.Collections.Generic.IList(<a href="T_DOL_Events_IDOLEventHandler">IDOLEventHandler</a>)<br />\[Missing <param name="notifiers"/> documentation for "M:DOL.GS.LosCheckMgr.NotifyObjects(System.Collections.Generic.IList{DOL.Events.IDOLEventHandler},DOL.GS.GamePlayer,DOL.GS.LosCheckData)"\]</dd><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.LosCheckMgr.NotifyObjects(System.Collections.Generic.IList{DOL.Events.IDOLEventHandler},DOL.GS.GamePlayer,DOL.GS.LosCheckData)"\]</dd><dt>data</dt><dd>Type: <a href="T_DOL_GS_LosCheckData">DOL.GS.LosCheckData</a><br />\[Missing <param name="data"/> documentation for "M:DOL.GS.LosCheckMgr.NotifyObjects(System.Collections.Generic.IList{DOL.Events.IDOLEventHandler},DOL.GS.GamePlayer,DOL.GS.LosCheckData)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />