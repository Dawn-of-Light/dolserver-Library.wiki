# GameConsignmentMerchant.NotifyObservers Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameConsignmentMerchant.NotifyObservers(DOL.GS.GamePlayer,System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual void NotifyObservers(
	GamePlayer player,
	IDictionary<int, InventoryItem> updateItems
)
```

**VB**<br />
``` VB
Protected Overridable Sub NotifyObservers ( 
	player As GamePlayer,
	updateItems As IDictionary(Of Integer, InventoryItem)
)
```

**C++**<br />
``` C++
protected:
virtual void NotifyObservers(
	GamePlayer^ player, 
	IDictionary<int, InventoryItem^>^ updateItems
)
```

**F#**<br />
``` F#
abstract NotifyObservers : 
        player : GamePlayer * 
        updateItems : IDictionary<int, InventoryItem> -> unit 
override NotifyObservers : 
        player : GamePlayer * 
        updateItems : IDictionary<int, InventoryItem> -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameConsignmentMerchant.NotifyObservers(DOL.GS.GamePlayer,System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem})"\]</dd><dt>updateItems</dt><dd>Type: System.Collections.Generic.IDictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <param name="updateItems"/> documentation for "M:DOL.GS.GameConsignmentMerchant.NotifyObservers(DOL.GS.GamePlayer,System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem})"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_GameConsignmentMerchant">GameConsignmentMerchant Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />