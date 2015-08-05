# GameHouseVault.GetOwner Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameHouseVault.GetOwner(DOL.GS.GamePlayer)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override string GetOwner(
	GamePlayer player = null
)
```

**VB**<br />
``` VB
Public Overrides Function GetOwner ( 
	Optional player As GamePlayer = Nothing
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetOwner(
	GamePlayer^ player = nullptr
) override
```

**F#**<br />
``` F#
abstract GetOwner : 
        ?player : GamePlayer 
(* Defaults:
        let _player = defaultArg player null
*)
-> string 
override GetOwner : 
        ?player : GamePlayer 
(* Defaults:
        let _player = defaultArg player null
*)
-> string 
```


#### Parameters
&nbsp;<dl><dt>player (Optional)</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameHouseVault.GetOwner(DOL.GS.GamePlayer)"\]</dd></dl>

#### Return Value
Type: String<br />\[Missing <returns> documentation for "M:DOL.GS.GameHouseVault.GetOwner(DOL.GS.GamePlayer)"\]

#### Implements
<a href="M_DOL_GS_IGameInventoryObject_GetOwner">IGameInventoryObject.GetOwner(GamePlayer)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameHouseVault">GameHouseVault Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />