# GameLivingInventory.AddTemplate Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool AddTemplate(
	InventoryItem sourceItem,
	int count,
	eInventorySlot minSlot,
	eInventorySlot maxSlot
)
```

**VB**<br />
``` VB
Public Overridable Function AddTemplate ( 
	sourceItem As InventoryItem,
	count As Integer,
	minSlot As eInventorySlot,
	maxSlot As eInventorySlot
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool AddTemplate(
	InventoryItem^ sourceItem, 
	int count, 
	eInventorySlot minSlot, 
	eInventorySlot maxSlot
)
```

**F#**<br />
``` F#
abstract AddTemplate : 
        sourceItem : InventoryItem * 
        count : int * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> bool 
override AddTemplate : 
        sourceItem : InventoryItem * 
        count : int * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> bool 
```


#### Parameters
&nbsp;<dl><dt>sourceItem</dt><dd>Type: <a href="T_DOL_Database_InventoryItem">DOL.Database.InventoryItem</a><br />\[Missing <param name="sourceItem"/> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>count</dt><dd>Type: System.Int32<br />\[Missing <param name="count"/> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>minSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="minSlot"/> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>maxSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="maxSlot"/> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameLivingInventory.AddTemplate(DOL.Database.InventoryItem,System.Int32,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

#### Implements
<a href="M_DOL_GS_IGameInventory_AddTemplate">IGameInventory.AddTemplate(InventoryItem, Int32, eInventorySlot, eInventorySlot)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameLivingInventory">GameLivingInventory Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />