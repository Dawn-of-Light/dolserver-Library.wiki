# PacketLib189.SendInventoryItemsUpdate Method (IDictionary(Int32, InventoryItem), eInventoryWindowType)
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void SendInventoryItemsUpdate(
	IDictionary<int, InventoryItem> updateItems,
	eInventoryWindowType windowType
)
```

**VB**<br />
``` VB
Public Overrides Sub SendInventoryItemsUpdate ( 
	updateItems As IDictionary(Of Integer, InventoryItem),
	windowType As eInventoryWindowType
)
```

**C++**<br />
``` C++
public:
virtual void SendInventoryItemsUpdate(
	IDictionary<int, InventoryItem^>^ updateItems, 
	eInventoryWindowType windowType
) override
```

**F#**<br />
``` F#
abstract SendInventoryItemsUpdate : 
        updateItems : IDictionary<int, InventoryItem> * 
        windowType : eInventoryWindowType -> unit 
override SendInventoryItemsUpdate : 
        updateItems : IDictionary<int, InventoryItem> * 
        windowType : eInventoryWindowType -> unit 
```


#### Parameters
&nbsp;<dl><dt>updateItems</dt><dd>Type: System.Collections.Generic.IDictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <param name="updateItems"/> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd><dt>windowType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eInventoryWindowType">DOL.GS.PacketHandler.eInventoryWindowType</a><br />\[Missing <param name="windowType"/> documentation for "M:DOL.GS.PacketHandler.PacketLib189.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendInventoryItemsUpdate_2">IPacketLib.SendInventoryItemsUpdate(IDictionary(Int32, InventoryItem), eInventoryWindowType)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib189">PacketLib189 Class</a><br /><a href="Overload_DOL_GS_PacketHandler_PacketLib189_SendInventoryItemsUpdate">SendInventoryItemsUpdate Overload</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />