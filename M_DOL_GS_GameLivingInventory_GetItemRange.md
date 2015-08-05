# GameLivingInventory.GetItemRange Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameLivingInventory.GetItemRange(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual ICollection<InventoryItem> GetItemRange(
	eInventorySlot minSlot,
	eInventorySlot maxSlot
)
```

**VB**<br />
``` VB
Public Overridable Function GetItemRange ( 
	minSlot As eInventorySlot,
	maxSlot As eInventorySlot
) As ICollection(Of InventoryItem)
```

**C++**<br />
``` C++
public:
virtual ICollection<InventoryItem^>^ GetItemRange(
	eInventorySlot minSlot, 
	eInventorySlot maxSlot
)
```

**F#**<br />
``` F#
abstract GetItemRange : 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> ICollection<InventoryItem> 
override GetItemRange : 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> ICollection<InventoryItem> 
```


#### Parameters
&nbsp;<dl><dt>minSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="minSlot"/> documentation for "M:DOL.GS.GameLivingInventory.GetItemRange(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>maxSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="maxSlot"/> documentation for "M:DOL.GS.GameLivingInventory.GetItemRange(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd></dl>

#### Return Value
Type: ICollection(<a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.GameLivingInventory.GetItemRange(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

#### Implements
<a href="M_DOL_GS_IGameInventory_GetItemRange">IGameInventory.GetItemRange(eInventorySlot, eInventorySlot)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameLivingInventory">GameLivingInventory Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />