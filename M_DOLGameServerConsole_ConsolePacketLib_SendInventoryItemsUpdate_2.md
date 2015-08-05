# ConsolePacketLib.SendInventoryItemsUpdate Method (IDictionary(Int32, InventoryItem), eInventoryWindowType)
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendInventoryItemsUpdate(
	IDictionary<int, InventoryItem> updateItems,
	eInventoryWindowType windowType
)
```

**VB**<br />
``` VB
Public Sub SendInventoryItemsUpdate ( 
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
) sealed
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
&nbsp;<dl><dt>updateItems</dt><dd>Type: System.Collections.Generic.IDictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <param name="updateItems"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd><dt>windowType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eInventoryWindowType">DOL.GS.PacketHandler.eInventoryWindowType</a><br />\[Missing <param name="windowType"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(System.Collections.Generic.IDictionary{System.Int32,DOL.Database.InventoryItem},DOL.GS.PacketHandler.eInventoryWindowType)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendInventoryItemsUpdate_2">IPacketLib.SendInventoryItemsUpdate(IDictionary(Int32, InventoryItem), eInventoryWindowType)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="Overload_DOLGameServerConsole_ConsolePacketLib_SendInventoryItemsUpdate">SendInventoryItemsUpdate Overload</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />