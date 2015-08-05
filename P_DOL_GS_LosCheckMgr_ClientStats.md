# LosCheckMgr.ClientStats Property 
 

\[Missing <summary> documentation for "P:DOL.GS.LosCheckMgr.ClientStats"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private Dictionary<GamePlayer, Tuple<int, int, int>> ClientStats { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property ClientStats As Dictionary(Of GamePlayer, Tuple(Of Integer, Integer, Integer))
	Get
```

**C++**<br />
``` C++
private:
property Dictionary<GamePlayer^, Tuple<int, int, int>^>^ ClientStats {
	Dictionary<GamePlayer^, Tuple<int, int, int>^>^ get ();
}
```

**F#**<br />
``` F#
private member ClientStats : Dictionary<GamePlayer, Tuple<int, int, int>> with get

```


#### Property Value
Type: Dictionary(<a href="T_DOL_GS_GamePlayer">GamePlayer</a>, Tuple(Int32, Int32, Int32))

## See Also


#### Reference
<a href="T_DOL_GS_LosCheckMgr">LosCheckMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />