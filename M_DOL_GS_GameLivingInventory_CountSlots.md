# GameLivingInventory.CountSlots Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameLivingInventory.CountSlots(System.Boolean,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public int CountSlots(
	bool countUsed,
	eInventorySlot minSlot,
	eInventorySlot maxSlot
)
```

**VB**<br />
``` VB
Public Function CountSlots ( 
	countUsed As Boolean,
	minSlot As eInventorySlot,
	maxSlot As eInventorySlot
) As Integer
```

**C++**<br />
``` C++
public:
virtual int CountSlots(
	bool countUsed, 
	eInventorySlot minSlot, 
	eInventorySlot maxSlot
) sealed
```

**F#**<br />
``` F#
abstract CountSlots : 
        countUsed : bool * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> int 
override CountSlots : 
        countUsed : bool * 
        minSlot : eInventorySlot * 
        maxSlot : eInventorySlot -> int 
```


#### Parameters
&nbsp;<dl><dt>countUsed</dt><dd>Type: System.Boolean<br />\[Missing <param name="countUsed"/> documentation for "M:DOL.GS.GameLivingInventory.CountSlots(System.Boolean,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>minSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="minSlot"/> documentation for "M:DOL.GS.GameLivingInventory.CountSlots(System.Boolean,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>maxSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="maxSlot"/> documentation for "M:DOL.GS.GameLivingInventory.CountSlots(System.Boolean,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.GS.GameLivingInventory.CountSlots(System.Boolean,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

#### Implements
<a href="M_DOL_GS_IGameInventory_CountSlots">IGameInventory.CountSlots(Boolean, eInventorySlot, eInventorySlot)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameLivingInventory">GameLivingInventory Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />