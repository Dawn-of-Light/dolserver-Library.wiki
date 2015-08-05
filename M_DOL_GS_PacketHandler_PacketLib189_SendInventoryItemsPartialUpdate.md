# PacketLib189.SendInventoryItemsPartialUpdate Method (IDictionary(Int32, InventoryItem), eInventoryWindowType)
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsPartialUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected override void SendInventoryItemsPartialUpdate(
	IDictionary<int, InventoryItem> items,
	eInventoryWindowType windowType
)
```

**VB**<br />
``` VB
Protected Overrides Sub SendInventoryItemsPartialUpdate ( 
	items As IDictionary(Of Integer, InventoryItem),
	windowType As eInventoryWindowType
)
```

**C++**<br />
``` C++
protected:
virtual void SendInventoryItemsPartialUpdate(
	IDictionary<int, InventoryItem^>^ items, 
	eInventoryWindowType windowType
) override
```

**F#**<br />
``` F#
abstract SendInventoryItemsPartialUpdate : 
        items : IDictionary<int, InventoryItem> * 
        windowType : eInventoryWindowType -> unit 
override SendInventoryItemsPartialUpdate : 
        items : IDictionary<int, InventoryItem> * 
        windowType : eInventoryWindowType -> unit 
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: System.Collections.Generic.IDictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <param name="items"/> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsPartialUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd><dt>windowType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eInventoryWindowType">DOL.GS.PacketHandler.eInventoryWindowType</a><br />\[Missing <param name="windowType"/> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsPartialUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib189">PacketLib189 Class</a><br /><a href="Overload_DOL_GS_PacketHandler_PacketLib189_SendInventoryItemsPartialUpdate">SendInventoryItemsPartialUpdate Overload</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />