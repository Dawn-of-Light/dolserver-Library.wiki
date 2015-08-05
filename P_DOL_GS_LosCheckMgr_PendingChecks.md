# LosCheckMgr.PendingChecks Property 
 

\[Missing <summary> documentation for "P:DOL.GS.LosCheckMgr.PendingChecks"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private Dictionary<Tuple<GamePlayer, ushort, ushort>, long> PendingChecks { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property PendingChecks As Dictionary(Of Tuple(Of GamePlayer, UShort, UShort), Long)
	Get
```

**C++**<br />
``` C++
private:
property Dictionary<Tuple<GamePlayer^, unsigned short, unsigned short>^, long long>^ PendingChecks {
	Dictionary<Tuple<GamePlayer^, unsigned short, unsigned short>^, long long>^ get ();
}
```

**F#**<br />
``` F#
private member PendingChecks : Dictionary<Tuple<GamePlayer, uint16, uint16>, int64> with get

```


#### Property Value
Type: Dictionary(Tuple(<a href="T_DOL_GS_GamePlayer">GamePlayer</a>, UInt16, UInt16), Int64)

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />