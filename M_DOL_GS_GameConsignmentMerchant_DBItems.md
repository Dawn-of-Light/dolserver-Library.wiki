# GameConsignmentMerchant.DBItems Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameConsignmentMerchant.DBItems(DOL.GS.GamePlayer)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual IList<InventoryItem> DBItems(
	GamePlayer player = null
)
```

**VB**<br />
``` VB
Public Overridable Function DBItems ( 
	Optional player As GamePlayer = Nothing
) As IList(Of InventoryItem)
```

**C++**<br />
``` C++
public:
virtual IList<InventoryItem^>^ DBItems(
	GamePlayer^ player = nullptr
)
```

**F#**<br />
``` F#
abstract DBItems : 
        ?player : GamePlayer 
(* Defaults:
        let _player = defaultArg player null
*)
-> IList<InventoryItem> 
override DBItems : 
        ?player : GamePlayer 
(* Defaults:
        let _player = defaultArg player null
*)
-> IList<InventoryItem> 
```


#### Parameters
&nbsp;<dl><dt>player (Optional)</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameConsignmentMerchant.DBItems(DOL.GS.GamePlayer)"\]</dd></dl>

#### Return Value
Type: IList(<a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.GameConsignmentMerchant.DBItems(DOL.GS.GamePlayer)"\]

#### Implements
<a href="M_DOL_GS_IGameInventoryObject_DBItems">IGameInventoryObject.DBItems(GamePlayer)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameConsignmentMerchant">GameConsignmentMerchant Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />