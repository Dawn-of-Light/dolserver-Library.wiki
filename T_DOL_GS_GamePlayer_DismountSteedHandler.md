# GamePlayer.DismountSteedHandler Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.GamePlayer.DismountSteedHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate bool DismountSteedHandler(
	GamePlayer rider,
	GameLiving steed,
	bool forced
)
```

**VB**<br />
``` VB
Public Delegate Function DismountSteedHandler ( 
	rider As GamePlayer,
	steed As GameLiving,
	forced As Boolean
) As Boolean
```

**C++**<br />
``` C++
public delegate bool DismountSteedHandler(
	GamePlayer^ rider, 
	GameLiving^ steed, 
	bool forced
)
```

**F#**<br />
``` F#
type DismountSteedHandler = 
    delegate of 
        rider : GamePlayer * 
        steed : GameLiving * 
        forced : bool -> bool
```


#### Parameters
&nbsp;<dl><dt>rider</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>steed</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br /></dd><dt>forced</dt><dd>Type: System.Boolean<br /></dd></dl>

#### Return Value
Type: Boolean

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />