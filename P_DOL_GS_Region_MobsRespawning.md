# Region.MobsRespawning Property 
 

\[Missing <summary> documentation for "P:DOL.GS.Region.MobsRespawning"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual ConcurrentDictionary<GameNPC, int> MobsRespawning { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property MobsRespawning As ConcurrentDictionary(Of GameNPC, Integer)
	Get
```

**C++**<br />
``` C++
public:
virtual property ConcurrentDictionary<GameNPC^, int>^ MobsRespawning {
	ConcurrentDictionary<GameNPC^, int>^ get ();
}
```

**F#**<br />
``` F#
abstract MobsRespawning : ConcurrentDictionary<GameNPC, int> with get
override MobsRespawning : ConcurrentDictionary<GameNPC, int> with get
```


#### Property Value
Type: ConcurrentDictionary(<a href="T_DOL_GS_GameNPC">GameNPC</a>, Int32)

## See Also


#### Reference
<a href="T_DOL_GS_Region">Region Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />