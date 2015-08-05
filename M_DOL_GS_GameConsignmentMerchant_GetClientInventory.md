# GameConsignmentMerchant.GetClientInventory Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameConsignmentMerchant.GetClientInventory(DOL.GS.GamePlayer)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual Dictionary<int, InventoryItem> GetClientInventory(
	GamePlayer player
)
```

**VB**<br />
``` VB
Public Overridable Function GetClientInventory ( 
	player As GamePlayer
) As Dictionary(Of Integer, InventoryItem)
```

**C++**<br />
``` C++
public:
virtual Dictionary<int, InventoryItem^>^ GetClientInventory(
	GamePlayer^ player
)
```

**F#**<br />
``` F#
abstract GetClientInventory : 
        player : GamePlayer -> Dictionary<int, InventoryItem> 
override GetClientInventory : 
        player : GamePlayer -> Dictionary<int, InventoryItem> 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameConsignmentMerchant.GetClientInventory(DOL.GS.GamePlayer)"\]</dd></dl>

#### Return Value
Type: Dictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.GameConsignmentMerchant.GetClientInventory(DOL.GS.GamePlayer)"\]

#### Implements
<a href="M_DOL_GS_IGameInventoryObject_GetClientInventory">IGameInventoryObject.GetClientInventory(GamePlayer)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameConsignmentMerchant">GameConsignmentMerchant Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />