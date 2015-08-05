# GamePlayer.MountSteedHandler Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.GamePlayer.MountSteedHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate bool MountSteedHandler(
	GamePlayer rider,
	GameNPC steed,
	bool forced
)
```

**VB**<br />
``` VB
Public Delegate Function MountSteedHandler ( 
	rider As GamePlayer,
	steed As GameNPC,
	forced As Boolean
) As Boolean
```

**C++**<br />
``` C++
public delegate bool MountSteedHandler(
	GamePlayer^ rider, 
	GameNPC^ steed, 
	bool forced
)
```

**F#**<br />
``` F#
type MountSteedHandler = 
    delegate of 
        rider : GamePlayer * 
        steed : GameNPC * 
        forced : bool -> bool
```


#### Parameters
&nbsp;<dl><dt>rider</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>steed</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br /></dd><dt>forced</dt><dd>Type: System.Boolean<br /></dd></dl>

#### Return Value
Type: Boolean

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />