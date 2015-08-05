# GameRelicDoor.Close Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Keeps.GameRelicDoor.Close(DOL.GS.GameLiving)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public void Close(
	GameLiving closer = null
)
```

**VB**<br />
``` VB
Public Sub Close ( 
	Optional closer As GameLiving = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void Close(
	GameLiving^ closer = nullptr
) sealed
```

**F#**<br />
``` F#
abstract Close : 
        ?closer : GameLiving 
(* Defaults:
        let _closer = defaultArg closer null
*)
-> unit 
override Close : 
        ?closer : GameLiving 
(* Defaults:
        let _closer = defaultArg closer null
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>closer (Optional)</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="closer"/> documentation for "M:DOL.GS.Keeps.GameRelicDoor.Close(DOL.GS.GameLiving)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_IDoor_Close">IDoor.Close(GameLiving)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_GameRelicDoor">GameRelicDoor Class</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />