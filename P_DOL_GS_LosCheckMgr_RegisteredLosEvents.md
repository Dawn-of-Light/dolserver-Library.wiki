# LosCheckMgr.RegisteredLosEvents Property 
 

\[Missing <summary> documentation for "P:DOL.GS.LosCheckMgr.RegisteredLosEvents"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private Dictionary<Tuple<GameObject, GameObject>, List<IDOLEventHandler>> RegisteredLosEvents { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property RegisteredLosEvents As Dictionary(Of Tuple(Of GameObject, GameObject), List(Of IDOLEventHandler))
	Get
```

**C++**<br />
``` C++
private:
property Dictionary<Tuple<GameObject^, GameObject^>^, List<IDOLEventHandler^>^>^ RegisteredLosEvents {
	Dictionary<Tuple<GameObject^, GameObject^>^, List<IDOLEventHandler^>^>^ get ();
}
```

**F#**<br />
``` F#
private member RegisteredLosEvents : Dictionary<Tuple<GameObject, GameObject>, List<IDOLEventHandler>> with get

```


#### Property Value
Type: Dictionary(Tuple(<a href="T_DOL_GS_GameObject">GameObject</a>, <a href="T_DOL_GS_GameObject">GameObject</a>), List(<a href="T_DOL_Events_IDOLEventHandler">IDOLEventHandler</a>))

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />