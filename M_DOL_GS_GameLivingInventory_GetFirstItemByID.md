# GameLivingInventory.GetFirstItemByID Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameLivingInventory.GetFirstItemByID(System.String,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public InventoryItem GetFirstItemByID(
	string uniqueID,
	eInventorySlot minSlot,
	eInventorySlot maxSlot
)
```

**VB**<br />
``` VB
Public Function GetFirstItemByID ( 
	uniqueID As String,
	minSlot As eInventorySlot,
	maxSlot As eInventorySlot
) As InventoryItem
```

**C++**<br />
``` C++
public:
virtual InventoryItem^ GetFirstItemByID(
	String^ uniqueID, 
	eInventorySlot minSlot, 
	eInventorySlot maxSlot
) sealed
```

**F#**<br />
``` F#
abstract GetFirstItemByID : 
        uniqueID : string * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> InventoryItem 
override GetFirstItemByID : 
        uniqueID : string * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> InventoryItem 
```


#### Parameters
&nbsp;<dl><dt>uniqueID</dt><dd>Type: System.String<br />\[Missing <param name="uniqueID"/> documentation for "M:DOL.GS.GameLivingInventory.GetFirstItemByID(System.String,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>minSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="minSlot"/> documentation for "M:DOL.GS.GameLivingInventory.GetFirstItemByID(System.String,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>maxSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="maxSlot"/> documentation for "M:DOL.GS.GameLivingInventory.GetFirstItemByID(System.String,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_Database_InventoryItem">InventoryItem</a><br />\[Missing <returns> documentation for "M:DOL.GS.GameLivingInventory.GetFirstItemByID(System.String,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

#### Implements
<a href="M_DOL_GS_IGameInventory_GetFirstItemByID">IGameInventory.GetFirstItemByID(String, eInventorySlot, eInventorySlot)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameLivingInventory">GameLivingInventory Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />