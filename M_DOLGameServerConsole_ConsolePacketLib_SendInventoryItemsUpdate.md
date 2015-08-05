# ConsolePacketLib.SendInventoryItemsUpdate Method (eInventoryWindowType, ICollection(InventoryItem))
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(DOL.GS.PacketHandler.eInventoryWindowType,System.Collections.Generic.ICollection{DOL.Database.InventoryItem})"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendInventoryItemsUpdate(
	eInventoryWindowType windowType,
	ICollection<InventoryItem> itemsToUpdate
)
```

**VB**<br />
``` VB
Public Sub SendInventoryItemsUpdate ( 
	windowType As eInventoryWindowType,
	itemsToUpdate As ICollection(Of InventoryItem)
)
```

**C++**<br />
``` C++
public:
virtual void SendInventoryItemsUpdate(
	eInventoryWindowType windowType, 
	ICollection<InventoryItem^>^ itemsToUpdate
) sealed
```

**F#**<br />
``` F#
abstract SendInventoryItemsUpdate : 
        windowType : eInventoryWindowType * 
        itemsToUpdate : ICollection<InventoryItem> -> unit 
override SendInventoryItemsUpdate : 
        windowType : eInventoryWindowType * 
        itemsToUpdate : ICollection<InventoryItem> -> unit 
```


#### Parameters
&nbsp;<dl><dt>windowType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eInventoryWindowType">DOL.GS.PacketHandler.eInventoryWindowType</a><br />\[Missing <param name="windowType"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(DOL.GS.PacketHandler.eInventoryWindowType,System.Collections.Generic.ICollection{DOL.Database.InventoryItem})"\]</dd><dt>itemsToUpdate</dt><dd>Type: System.Collections.Generic.ICollection(<a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <param name="itemsToUpdate"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendInventoryItemsUpdate(DOL.GS.PacketHandler.eInventoryWindowType,System.Collections.Generic.ICollection{DOL.Database.InventoryItem})"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendInventoryItemsUpdate">IPacketLib.SendInventoryItemsUpdate(eInventoryWindowType, ICollection(InventoryItem))</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="Overload_DOLGameServerConsole_ConsolePacketLib_SendInventoryItemsUpdate">SendInventoryItemsUpdate Overload</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />