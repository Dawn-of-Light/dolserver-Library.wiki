# LosCheckMgr.ResponsesCache Property 
 

\[Missing <summary> documentation for "P:DOL.GS.LosCheckMgr.ResponsesCache"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private Dictionary<Tuple<GameObject, GameObject>, Tuple<long, bool>> ResponsesCache { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property ResponsesCache As Dictionary(Of Tuple(Of GameObject, GameObject), Tuple(Of Long, Boolean))
	Get
```

**C++**<br />
``` C++
private:
property Dictionary<Tuple<GameObject^, GameObject^>^, Tuple<long long, bool>^>^ ResponsesCache {
	Dictionary<Tuple<GameObject^, GameObject^>^, Tuple<long long, bool>^>^ get ();
}
```

**F#**<br />
``` F#
private member ResponsesCache : Dictionary<Tuple<GameObject, GameObject>, Tuple<int64, bool>> with get

```


#### Property Value
Type: Dictionary(Tuple(<a href="T_DOL_GS_GameObject">GameObject</a>, <a href="T_DOL_GS_GameObject">GameObject</a>), Tuple(Int64, Boolean))

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />